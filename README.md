GitHub Repo URL: https://github.com/it24022-droid/OPEN_BOOK_Long_CT1

# Spring Boot Cognitive Skills Assessment

**Name:** Shayla Akter | **ID:** IT24022 | **Dept:** ICT, MBSTU

---

## Q1. Framework Basics (Main Class)

**Errors**
1. The class is missing `@SpringBootApplication` (which combines `@Configuration`, `@EnableAutoConfiguration`, `@ComponentScan`).
2. `SpringApplication` (and the annotation) are not imported, so the code does not compile.

**Why it fails:** Without `@SpringBootApplication`, Spring Boot does no auto-configuration and no component scanning, so no beans are created and the app is not a Spring Boot application (the context cannot be set up properly; the class is not recognized as a configuration/primary source).

**Fix**
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```
Also make sure `spring-boot-starter` (or `spring-boot-starter-web`) is in `pom.xml`.

---

## Q2. Annotation: Stereotypes

**Misuse**
1. `OrderService` is annotated with `@Repository`; it is business logic, so it should be `@Service`.
2. `OrderRepository` has **no stereotype annotation** (`@Repository`/`@Component`), so it is not registered as a bean.

**Why it cannot be injected:** Component scanning only registers classes with a stereotype annotation. `OrderRepository` is a plain class, so `@Autowired` fails with `NoSuchBeanDefinitionException` / `UnsatisfiedDependencyException`.

**Fix**
```java
@Service
public class OrderService {
    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() { return orderRepository.findAll(); }
}

@Repository
public class OrderRepository {
    public List<Order> findAll() { return new ArrayList<>(); }
}
```
Both classes must be inside the package of the `@SpringBootApplication` class (or its sub-packages).

---

## Q3. Dependency Injection

**Runtime error:** `NullPointerException` (wrapped in `BeanCreationException` at startup).

**Why:** Spring creates the object by calling the constructor first, and only afterwards injects `@Autowired` fields. Inside the constructor, `gateway` is still `null`, so `gateway.init()` throws NPE.

**Fix 1: Constructor injection**
```java
@Service
public class PaymentService {
    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

**Fix 2: Lifecycle callback (`@PostConstruct`)**
```java
@Service
public class PaymentService {
    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void init() {
        gateway.init();   // runs after injection is complete
    }
}
```

---

## Q4. Dependency Injection: Ambiguity

**Exception:** `NoUniqueBeanDefinitionException` (at startup, wrapped in `UnsatisfiedDependencyException`): *expected single matching bean but found 2: emailNotifier, smsNotifier*.

**Cause:** Two beans (`EmailNotifier`, `SmsNotifier`) implement `Notifier`, so Spring cannot decide which one to inject into `AlertService`.

**Fix 1: `@Primary`**
```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```

**Fix 2: `@Qualifier`**
```java
@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```
(Another option: name the parameter exactly like the bean, e.g. `Notifier emailNotifier`, or inject `List<Notifier>`.)

---

## Q5. IoC: Bean Configuration

**Violation:** `ReportService` creates `new AppConfig()` and calls `dataSource()` manually. This takes object creation away from the Spring container, which is the opposite of Inversion of Control.

**Why it creates multiple instances / bypasses the container**
- `new AppConfig()` is a plain object, not the Spring-managed CGLIB proxy, so the `@Bean` method is not intercepted. Each call creates a **new** `HikariDataSource` instead of the singleton bean.
- Many connection pools get created (resource leak), and they are not managed, configured, injected or closed by the container (no lifecycle/destroy callbacks).

**Fix: let Spring inject the bean**
```java
@Configuration
public class AppConfig {
    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}

@Service
public class ReportService {
    private final DataSource ds;

    public ReportService(DataSource ds) {   // injected singleton
        this.ds = ds;
    }

    public void run() {
        // use ds
    }
}
```

---

## Q6. JPA: Entity Mapping

**Errors**
1. **Missing semicolon** after `private String email` (syntax error).
2. **No `@Id`** on `id`: JPA requires a primary key (`AnnotationException: No identifier specified for entity`). Should also have `@GeneratedValue`.
3. **Missing imports** for the JPA annotations (`jakarta.persistence.*`, or `javax.persistence.*` in older Spring Boot).
4. No getters/setters, so the fields cannot be accessed/serialized properly (should be added). The no-arg constructor is fine (JPA requires it).
5. (Optional) Add `@Table(name = "student")` and `@Column` constraints for clarity.

**Fix**
```java
import jakarta.persistence.*;

@Entity
@Table(name = "student")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {}

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

---

## Q7. JPA: Repository

**Errors**
1. `StudentRepository` is declared as a **class**; Spring Data repositories must be **interfaces**. A class cannot `extends` an interface (should be `interface ... extends`).
2. **Generics incomplete:** `JpaRepository<Student>` needs two type parameters: entity type and ID type: `JpaRepository<Student, Long>`.
3. **Derived query mismatch:** `findByNameAndAge` needs **two** parameters (`name`, `age`) but only `name` is given. (The entity also needs an `age` field.)
4. `@Repository` is not required on a Spring Data interface (harmless, but unnecessary).
5. A derived-query method in an interface must not have a body, and `findByNameAndAge(...)` was declared with a missing return/params mismatch.

**Fix**
```java
public interface StudentRepository extends JpaRepository<Student, Long> {
    List<Student> findByNameAndAge(String name, int age);
}
```
```java
// Student entity must contain:
private int age;
```

---

## Q8. JDBC

**Two major problems**
1. **Security: SQL Injection.** The query is built by concatenating `city` into the SQL string. Input like `' OR '1'='1` returns all rows or can run malicious SQL.
2. **Resource management:** `Connection`, `Statement` and `ResultSet` are never closed, causing connection/resource leaks (especially if an exception occurs).

**Fix 1: PreparedStatement + try-with-resources**
```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, city);
        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```

**Fix 2: Spring `JdbcTemplate`**
```java
@Autowired
private JdbcTemplate jdbcTemplate;

public List<String> getNames(String city) {
    return jdbcTemplate.queryForList(
        "SELECT name FROM users WHERE city = ?", String.class, city);
}
```
`JdbcTemplate` handles parameter binding and opens/closes the connection, statement and result set automatically.

---

## Q9. REST API: Controller

**Errors**
1. `@Controller` is used instead of `@RestController` (or `@ResponseBody` is missing). Spring treats the returned `User` as a **view name** and tries to resolve a template, so the response is not JSON (error like *Circular view path* / `404` / `500`).
2. `@GetMapping("/{id}")`: the method parameter `Long id` has **no `@PathVariable`**, so `5` is not bound from the URL (it is treated as a request parameter and `id` is `null`).
3. `@PostMapping` `create(User user)` has **no `@RequestBody`**, so the JSON body is not deserialized into `User`. Spring tries form/query binding, and the object ends up empty.
4. (Design) `POST` should return `201 Created`, not just the object with `200`.

**Fix**
```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

---

## Q10. REST API: HTTP Semantics and Error Handling

**Three problems**
1. **Optional handling:** `repo.findById(id).get()` throws `NoSuchElementException` when the product does not exist, giving a `500 Internal Server Error` instead of `404 Not Found`.
2. **HTTP method / URI convention:** delete is done with `@PostMapping("/delete/{id}")`. It should use `@DeleteMapping("/{id}")`; the verb must not be in the URI (resource-oriented URLs).
3. **Response codes:** `delete` returns the plain string `"deleted"` with `200`; it should return `204 No Content` (or `404` if the product does not exist). `deleteById` also throws if the id does not exist.
4. (Minor) Prefer constructor injection over field `@Autowired`.

**Fix**
```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
                   .map(ResponseEntity::ok)                        // 200 OK
                   .orElse(ResponseEntity.notFound().build());     // 404
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();              // 404
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();                 // 204
    }
}
```
(Alternative: `repo.findById(id).orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Product not found"))`.)
