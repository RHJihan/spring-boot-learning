# Spring Boot — Beginner's Reference Guide

A structured, practical reference for learning Spring Boot fundamentals. Topics are organized progressively from core concepts to advanced features.

---

## Table of Contents

1. [What is Spring Framework?](#1-what-is-spring-framework)
2. [What is Spring Boot?](#2-what-is-spring-boot)
3. [Core Concepts: IoC & Dependency Injection](#3-core-concepts-ioc--dependency-injection)
4. [Beans & Stereotypes](#4-beans--stereotypes)
5. [Autowiring & Qualifiers](#5-autowiring--qualifiers)
6. [Bean Scopes & Lifecycle](#6-bean-scopes--lifecycle)
7. [Maven & Project Structure](#7-maven--project-structure)
8. [Spring Boot Essentials](#8-spring-boot-essentials)
9. [Spring Boot Developer Tools](#9-spring-boot-developer-tools)
10. [Spring Boot Actuator](#10-spring-boot-actuator)
11. [Configuration & Application Properties](#11-configuration--application-properties)
12. [REST APIs with Spring Boot](#12-rest-apis-with-spring-boot)
13. [Hibernate & JPA (Database)](#13-hibernate--jpa-database)
14. [Spring Data JPA & Repositories](#14-spring-data-jpa--repositories)
15. [Service Layer Pattern](#15-service-layer-pattern)
16. [Spring MVC (Web UI)](#16-spring-mvc-web-ui)
17. [Spring Security](#17-spring-security)
18. [Aspect-Oriented Programming (AOP)](#18-aspect-oriented-programming-aop)
19. [Quick Reference Cheat Sheet](#20-quick-reference-cheat-sheet)

---

## 1. What is Spring Framework?

Spring is an open-source Java framework known for making enterprise application development simpler and more testable. It is often called a **"framework of frameworks"** because it integrates well with many other tools (Hibernate, Struts, Tapestry, etc.).

### Key Features

| Feature | Description |
|---|---|
| **Dependency Injection (DI)** | Objects receive their dependencies from an external container |
| **Inversion of Control (IoC)** | The framework controls object creation, not your code |
| **Aspect-Oriented Programming** | Separate cross-cutting concerns (logging, security) from business logic |
| **Transaction Management** | Declarative database transaction handling |
| **Spring MVC** | Model-View-Controller web framework |
| **Spring Security** | Authentication and authorization |
| **Spring Data** | Simplified data access for databases |
| **Spring Batch** | Batch processing support |

---

## 2. What is Spring Boot?

Spring Boot is an **open-source Java framework** built on top of Spring that makes it fast and easy to create **standalone, production-ready** applications and **microservices**.

> **Key idea:** Convention over configuration — Spring Boot makes smart default decisions so you write less code.

### Spring Boot vs. Traditional Spring

| Traditional Spring | Spring Boot |
|---|---|
| Heavy XML configuration required | Minimal/no XML — uses annotations and auto-configuration |
| External server required (Tomcat, etc.) | **Embedded server** (Tomcat) included |
| Manual dependency version management | Starter dependencies with pre-tested versions |
| Complex setup | Start coding in minutes via [start.spring.io](https://start.spring.io) |

### Getting Started: Spring Initializr

Go to [start.spring.io](https://start.spring.io) to generate a new project:

1. Choose **Maven** as the build tool
2. Choose **Java** as the language
3. Select your Spring Boot version
4. Add dependencies (e.g., **Spring Web**, **Spring Data JPA**, **DevTools**)
5. Click **Generate** — download and open in IntelliJ (Community Edition recommended)

---

## 3. Core Concepts: IoC & Dependency Injection

### Inversion of Control (IoC)

A design principle where **control of object creation and dependency management is shifted from your code to the Spring container (framework)**.

> **Analogy:** "You don't call the framework — the framework calls you."

Without IoC (you manage everything):
```java
// Old way: you create the object yourself
Coach myCoach = new CricketCoach();
```

With IoC (Spring manages it):
```java
// Spring way: Spring creates and injects it for you
@Autowired
private Coach myCoach;
```

### Dependency Injection (DI)

DI is the **implementation of IoC**. Objects receive their dependencies from an external source (the Spring container) instead of creating them.

#### Types of Injection

**1. Constructor Injection** Recommended — use for required dependencies

```java
@RestController
public class DemoController {

    private final Coach myCoach;

    @Autowired  // optional if only one constructor
    public DemoController(Coach myCoach) {
        this.myCoach = myCoach;
    }
}
```

**2. Setter Injection** — use for optional dependencies

```java
@RestController
public class DemoController {

    private Coach myCoach;

    @Autowired
    public void setMyCoach(Coach myCoach) {
        this.myCoach = myCoach;
    }
}
```

**3. Field Injection** Discouraged — makes testing harder, but common in legacy code

```java
@RestController
public class DemoController {

    @Autowired  // directly on the field
    private Coach myCoach;
}
```

---

## 4. Beans & Stereotypes

### What is a Bean?

A **Bean** is any Java object that is managed by the Spring IoC container. Instead of using `new` to create objects, Spring creates and manages them for you.

```java
// Not a bean — you manage it
Coach c = new CricketCoach();

// A bean — Spring manages it
// (Spring creates CricketCoach automatically)
```

### Stereotype Annotations

Use these annotations to tell Spring which classes to manage as beans:

| Annotation | Purpose |
|---|---|
| `@Component` | Generic stereotype — any Spring-managed class |
| `@Service` | Service/business logic layer |
| `@Repository` | Data access layer (DAO classes) |
| `@Controller` | Web MVC controller |
| `@RestController` | REST API controller (`@Controller` + `@ResponseBody`) |

```java
// Business logic
@Service
public class EmployeeServiceImpl implements EmployeeService { ... }

// Database access
@Repository
public class EmployeeDAOImpl implements EmployeeDAO { ... }

// Generic component
@Component
public class UtilityHelper { ... }
```

### Component Scanning

Spring Boot automatically scans for beans in the **main package and all sub-packages**:

```
com.example.myapp/
├── MyAppApplication.java      ← Spring Boot starts here
├── controller/
│   └── DemoController.java    ← Auto-detected
├── service/
│   └── CoachService.java      ← Auto-detected
└── dao/
    └── StudentDAO.java        ← Auto-detected
```

To scan packages outside the main package:
```java
@SpringBootApplication(scanBasePackages = {"com.example.myapp", "com.example.util"})
```

### Java Config Beans (`@Bean`)

Use `@Bean` for third-party classes you can't annotate directly:

```java
@Configuration
public class SportConfig {

    @Bean
    public Coach swimCoach() {
        return new SwimCoach();  // third-party class
    }
}
```

---

## 5. Autowiring & Qualifiers

### `@Autowired`

Spring's way of automatically injecting bean dependencies. Spring finds a matching bean and injects it.

**Matching modes (in order):**
1. **By Type** (default) — finds a bean that matches the type
2. **By Name** — if multiple beans of the same type exist, match by field/parameter name
3. **`@Qualifier`** — explicitly specify which bean to inject

### Handling Multiple Implementations

If multiple beans implement the same interface, Spring can't choose — you must help it.

```java
public interface Coach {
    String getDailyWorkout();
}

@Component public class CricketCoach implements Coach { ... }
@Component public class BaseballCoach implements Coach { ... }
@Component public class TennisCoach  implements Coach { ... }
```

**Solution 1: `@Qualifier`** — recommended, most precise

```java
@RestController
public class DemoController {

    private final Coach myCoach;

    @Autowired
    public DemoController(@Qualifier("cricketCoach") Coach myCoach) {
        this.myCoach = myCoach;
    }
}
```

**Solution 2: `@Primary`** — marks one bean as the default (only one allowed)

```java
@Component
@Primary  // This bean is chosen when no qualifier is specified
public class TennisCoach implements Coach { ... }
```

> Prefer `@Qualifier` over `@Primary` — it's more explicit and easier to understand.

---

## 6. Bean Scopes & Lifecycle

### Bean Scopes

Scope controls **how many instances** of a bean Spring creates.

| Scope | Description | When to Use |
|---|---|---|
| `singleton` | **Default.** One shared instance for the entire app | Stateless services |
| `prototype` | New instance every time it is requested | Stateful, per-request objects |
| `request` | One instance per HTTP request (web apps) | Web request data |
| `session` | One instance per HTTP session (web apps) | Shopping cart, user session |
| `application` | One instance per ServletContext | App-wide shared state |
| `websocket` | One instance per WebSocket session | Real-time apps |

```java
@Component
@Scope("singleton")   // default — same instance every time
public class CricketCoach implements Coach { ... }

@Component
@Scope("prototype")   // new instance every time
public class CricketCoach implements Coach { ... }
```

**Demonstrating singleton vs prototype:**
```java
// Singleton: both references point to the SAME object
Coach a = context.getBean("cricketCoach", Coach.class);
Coach b = context.getBean("cricketCoach", Coach.class);
System.out.println(a == b);  // true

// Prototype: different objects
System.out.println(a == b);  // false
```

### Lazy Initialization

By default, Spring creates **all singleton beans at startup**. Lazy initialization defers creation until the bean is first needed.

```java
@Component
@Lazy  // Only created when first requested
public class TrackCoach implements Coach { ... }
```

Enable globally in `application.properties`:
```properties
spring.main.lazy-initialization=true
```

> Lazy beans can hide configuration errors until runtime. Use with care.

### Bean Lifecycle Methods

You can hook into the Spring bean lifecycle with these annotations:

```java
@Component
public class CricketCoach implements Coach {

    @PostConstruct   // Called AFTER Spring creates and wires the bean
    public void doMyStartupStuff() {
        System.out.println("CricketCoach: starting up...");
    }

    @PreDestroy      // Called BEFORE Spring removes the bean
    public void doMyCleanupStuff() {
        System.out.println("CricketCoach: shutting down...");
    }
}
```

> `@PreDestroy` is **not called** for `prototype`-scoped beans — you must manage cleanup manually.

---

## 7. Maven & Project Structure

### What is Maven?

Maven is a **build and dependency management tool**. It automatically downloads required libraries (JARs) from Maven Central Repository, so you never manage JARs manually.

### `pom.xml` — The Maven Configuration File

```xml
<project>
    <!-- Project identity (coordinates) -->
    <groupId>com.example</groupId>
    <artifactId>my-spring-app</artifactId>
    <version>1.0.0</version>

    <!-- Inherit Spring Boot defaults -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
    </parent>

    <!-- Dependencies (Spring Boot Starters) -->
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>
</project>
```

### Spring Boot Starters

Starters are **curated dependency bundles** — add one starter instead of 10 individual dependencies.

| Starter | What it Includes |
|---|---|
| `spring-boot-starter-web` | Spring MVC, Tomcat, Jackson (JSON) |
| `spring-boot-starter-data-jpa` | Hibernate, JPA, Spring Data |
| `spring-boot-starter-security` | Spring Security |
| `spring-boot-starter-test` | JUnit, Mockito, Spring Test |
| `spring-boot-starter-actuator` | Monitoring & management endpoints |

### Maven Directory Structure

```
my-spring-app/
├── pom.xml                          ← Maven config
├── mvnw / mvnw.cmd                  ← Maven wrapper (no install needed)
└── src/
    ├── main/
    │   ├── java/com/example/        ← Your Java source code
    │   └── resources/
    │       ├── application.properties  ← App configuration
    │       ├── static/              ← CSS, JS, images
    │       └── templates/           ← Thymeleaf HTML templates
    └── test/
        └── java/com/example/        ← Test classes
```

### Running from the Command Line

```bash
# Package and run the JAR
./mvnw package
java -jar target/myapp-1.0.0.jar

# Or run directly
./mvnw spring-boot:run
```

---

## 8. Spring Boot Essentials

### Main Application Class

```java
@SpringBootApplication  // enables auto-config, component scan, and config
public class MyAppApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyAppApplication.class, args);
    }
}
```

`@SpringBootApplication` is a shortcut for three annotations:
- `@EnableAutoConfiguration` — auto-configures Spring based on JARs on classpath
- `@ComponentScan` — scans for beans in this package and sub-packages
- `@Configuration` — marks this as a Spring configuration class

### Your First REST Controller

```java
@RestController
public class HelloController {

    @GetMapping("/")
    public String hello() {
        return "Hello, World!";
    }
}
```

Run the app, then visit `http://localhost:8080/` in your browser.

---

## 9. Spring Boot Developer Tools

DevTools enables **automatic application restart** whenever you change source files — no need to manually restart.

**Add to `pom.xml`:**
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
</dependency>
```

**IntelliJ setup:** Go to `Settings → Build, Execution, Deployment → Compiler` → enable **"Build project automatically"**.

---

## 10. Spring Boot Actuator

Actuator provides **ready-to-use monitoring endpoints** with no extra code needed.

**Add to `pom.xml`:**
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

### Common Endpoints

| Endpoint | Description |
|---|---|
| `/actuator/health` | App health status (always exposed by default) |
| `/actuator/info` | App info (configure in `application.properties`) |
| `/actuator/beans` | All beans registered in the context |
| `/actuator/mappings` | All URL route mappings |
| `/actuator/threaddump` | Active thread information |

**Expose endpoints in `application.properties`:**
```properties
# Expose specific endpoints
management.endpoints.web.exposure.include=health,info,beans,mappings

# Or expose all (not recommended in production)
management.endpoints.web.exposure.include=*

# Exclude specific endpoints
management.endpoints.web.exposure.exclude=health,info
```

### Securing Actuator Endpoints

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

```properties
# Custom credentials (override auto-generated password)
spring.security.user.name=admin
spring.security.user.password=mypassword
```

---

## 11. Configuration & Application Properties

The `src/main/resources/application.properties` file is the central place to configure your Spring Boot app.

### Common Properties

```properties
# Server
server.port=8080
server.servlet.context-path=/myapp

# Logging
logging.level.org.springframework=DEBUG
logging.level.com.example=INFO

# Datasource
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=secret

# JPA / Hibernate
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### Custom Properties with `@Value`

Define your own properties and inject them anywhere:

```properties
# application.properties
coach.name=Mickey Mouse
team.name=The Avengers
```

```java
@RestController
public class TeamController {

    @Value("${coach.name}")
    private String coachName;

    @Value("${team.name}")
    private String teamName;

    @GetMapping("/teaminfo")
    public String getTeamInfo() {
        return "Coach: " + coachName + ", Team: " + teamName;
    }
}
```

---

## 12. REST APIs with Spring Boot

### REST Fundamentals

| HTTP Method | Operation | Example |
|---|---|---|
| `GET` | Read / retrieve | `GET /api/employees` |
| `POST` | Create | `POST /api/employees` |
| `PUT` | Update (full) | `PUT /api/employees/{id}` |
| `PATCH` | Update (partial) | `PATCH /api/employees/{id}` |
| `DELETE` | Delete | `DELETE /api/employees/{id}` |

### REST Controller Annotations

```java
@RestController
@RequestMapping("/api/employees")
public class EmployeeRestController {

    // GET all
    @GetMapping
    public List<Employee> getAll() { ... }

    // GET by ID using path variable
    @GetMapping("/{id}")
    public Employee getById(@PathVariable int id) { ... }

    // POST - create new
    @PostMapping
    public Employee create(@RequestBody Employee employee) { ... }

    // PUT - full update
    @PutMapping
    public Employee update(@RequestBody Employee employee) { ... }

    // PATCH - partial update
    @PatchMapping("/{id}")
    public Employee patch(@PathVariable int id,
                          @RequestBody Map<String, Object> fields) { ... }

    // DELETE
    @DeleteMapping("/{id}")
    public String delete(@PathVariable int id) { ... }
}
```

### Jackson — Automatic JSON Conversion

Spring Boot uses **Jackson** to automatically convert Java objects (POJOs) to/from JSON. No configuration needed — just return your object from a controller method.

```java
// This Java object...
public class Student {
    private String firstName;
    private String lastName;
    // getters & setters
}

// ...becomes this JSON automatically:
// { "firstName": "John", "lastName": "Doe" }
```

> **Jackson 3** is the default JSON library in Spring Boot 4. Package renamed from `com.fasterxml.jackson` to `tools.jackson`.

### REST API Design Best Practices

- Use **nouns** for endpoints, not verbs: `/api/employees`, `/api/getEmployees` ❌
- Use **HTTP methods** to indicate the action (GET, POST, etc.)
- Use **plural nouns** for collections: `/api/employees`, not `/api/employee`
- Return appropriate **HTTP status codes** (200, 201, 404, 400, etc.)

### Exception Handling

**Custom exception:**
```java
public class StudentNotFoundException extends RuntimeException {
    public StudentNotFoundException(String message) {
        super(message);
    }
}
```

**Error response POJO:**
```java
public class StudentErrorResponse {
    private int status;
    private String message;
    private long timeStamp;
    // constructors, getters, setters
}
```

**Exception handler in controller:**
```java
@ExceptionHandler
public ResponseEntity<StudentErrorResponse> handleException(StudentNotFoundException e) {
    StudentErrorResponse error = new StudentErrorResponse(
        HttpStatus.NOT_FOUND.value(),
        e.getMessage(),
        System.currentTimeMillis()
    );
    return new ResponseEntity<>(error, HttpStatus.NOT_FOUND);
}
```

**Global exception handler with `@ControllerAdvice`** — handles exceptions across ALL controllers:

```java
@ControllerAdvice
public class StudentRestExceptionHandler {

    @ExceptionHandler
    public ResponseEntity<StudentErrorResponse> handleException(StudentNotFoundException e) {
        // ... same as above
    }

    @ExceptionHandler
    public ResponseEntity<StudentErrorResponse> handleException(Exception e) {
        // catch-all for any other exception
        StudentErrorResponse error = new StudentErrorResponse(
            HttpStatus.BAD_REQUEST.value(),
            e.getMessage(),
            System.currentTimeMillis()
        );
        return new ResponseEntity<>(error, HttpStatus.BAD_REQUEST);
    }
}
```

### API Versioning (Spring Boot 4)

Spring Boot 4 introduces **first-class API versioning** support:

```java
@RestController
@RequestMapping("/api")
public class HelloController {

    @GetMapping("/v1/hello")
    public String helloV1() { return "Hello from V1"; }

    @GetMapping("/v2/hello")
    public String helloV2() { return "Hello from V2 - improved!"; }
}
```

```properties
# application.properties
spring.mvc.api.version.use-path-segment=1
```

---

## 13. Hibernate & JPA (Database)

### Overview

| Technology | Role |
|---|---|
| **JDBC** | Low-level Java database API |
| **JPA** | Standard Java specification for ORM |
| **Hibernate** | Most popular JPA implementation |
| **Spring Data JPA** | Spring layer on top of JPA — even less code |

> Hibernate/JPA uses JDBC under the hood — it's an abstraction layer that lets you work with Java objects instead of SQL.

### Setup

**Dependencies (`pom.xml`):**
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
</dependency>
```

**Database connection (`application.properties`):**
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_tracker
spring.datasource.username=springstudent
spring.datasource.password=springstudent
```

### Entity Class (Mapping Java → Database)

```java
@Entity                       // This class is mapped to a DB table
@Table(name = "student")      // Map to the "student" table
public class Student {

    @Id                                                // Primary key
    @GeneratedValue(strategy = GenerationType.IDENTITY) // Auto-increment
    @Column(name = "id")
    private int id;

    @Column(name = "first_name")
    private String firstName;

    @Column(name = "last_name")
    private String lastName;

    @Column(name = "email")
    private String email;

    // No-arg constructor REQUIRED by JPA
    public Student() {}

    // All-args constructor, getters, setters, toString...
}
```

### DAO Pattern with EntityManager

```java
@Repository
public class StudentDAOImpl implements StudentDAO {

    private final EntityManager entityManager;

    @Autowired
    public StudentDAOImpl(EntityManager entityManager) {
        this.entityManager = entityManager;
    }

    @Override
    @Transactional
    public void save(Student student) {
        entityManager.persist(student);  // INSERT
    }

    @Override
    public Student findById(Integer id) {
        return entityManager.find(Student.class, id);  // SELECT by PK
    }

    @Override
    public List<Student> findAll() {
        TypedQuery<Student> query =
            entityManager.createQuery("FROM Student ORDER BY lastName", Student.class);
        return query.getResultList();
    }

    @Override
    @Transactional
    public Student update(Student student) {
        return entityManager.merge(student);  // UPDATE
    }

    @Override
    @Transactional
    public void delete(Integer id) {
        Student student = entityManager.find(Student.class, id);
        entityManager.remove(student);  // DELETE
    }
}
```

### JPQL (JPA Query Language)

JPQL is like SQL but uses **Java class/field names** instead of table/column names:

```java
// Get all students
"FROM Student"

// Filter
"FROM Student WHERE lastName = 'Doe'"

// Order
"FROM Student ORDER BY lastName ASC"

// Update
"UPDATE Student SET email = :email WHERE id = :id"

// Delete
"DELETE FROM Student WHERE id = :id"
```

---

## 14. Spring Data JPA & Repositories

Spring Data JPA eliminates most DAO boilerplate. Just extend `JpaRepository`:

```java
public interface EmployeeRepository extends JpaRepository<Employee, Integer> {
    // That's it! Spring generates all CRUD methods automatically
}
```

**Free methods you get automatically:**

| Method | SQL Equivalent |
|---|---|
| `findAll()` | `SELECT * FROM employee` |
| `findById(id)` | `SELECT * FROM employee WHERE id = ?` |
| `save(entity)` | `INSERT` or `UPDATE` |
| `deleteById(id)` | `DELETE FROM employee WHERE id = ?` |
| `count()` | `SELECT COUNT(*) FROM employee` |

**Use in service or controller:**
```java
@Service
public class EmployeeServiceImpl implements EmployeeService {

    private final EmployeeRepository employeeRepository;

    @Autowired
    public EmployeeServiceImpl(EmployeeRepository employeeRepository) {
        this.employeeRepository = employeeRepository;
    }

    @Override
    public List<Employee> findAll() {
        return employeeRepository.findAll();
    }

    @Override
    public void deleteById(int id) {
        employeeRepository.deleteById(id);
    }
}
```

---

## 15. Service Layer Pattern

The **Service Layer** sits between controllers and DAOs. It contains business logic and manages transactions.

```
Client → Controller → Service → DAO → Database
```

### Why Use a Service Layer?

- Keeps controllers thin (they only handle HTTP)
- Keeps DAOs focused on data access only
- Business logic lives in one place
- Transactions are managed at the service level

```java
// Service interface
public interface EmployeeService {
    List<Employee> findAll();
    Employee findById(int id);
    Employee save(Employee employee);
    void deleteById(int id);
}

// Service implementation
@Service
public class EmployeeServiceImpl implements EmployeeService {

    private final EmployeeDAO employeeDAO;

    @Autowired
    public EmployeeServiceImpl(EmployeeDAO employeeDAO) {
        this.employeeDAO = employeeDAO;
    }

    @Override
    @Transactional  // Manage transaction here, not in DAO
    public Employee save(Employee employee) {
        return employeeDAO.save(employee);
    }

    // ... other methods delegate to DAO
}
```

---

## 16. Spring MVC (Web UI)

Spring MVC is used to build **traditional web applications** with HTML pages (as opposed to REST APIs that return JSON).

### Key Annotations

| Annotation | Description |
|---|---|
| `@Controller` | Web MVC controller (returns view names) |
| `@GetMapping` | Handle GET requests |
| `@PostMapping` | Handle POST requests |
| `@RequestParam` | Bind form input to method parameter |
| `@ModelAttribute` | Bind form to a Java object |

### Example MVC Controller

```java
@Controller
@RequestMapping("/employees")
public class EmployeeController {

    @Autowired
    private EmployeeService employeeService;

    // Show all employees
    @GetMapping("/list")
    public String listEmployees(Model model) {
        List<Employee> employees = employeeService.findAll();
        model.addAttribute("employees", employees);  // Pass to view
        return "employees/list";  // → templates/employees/list.html
    }

    // Show add form
    @GetMapping("/showFormForAdd")
    public String showFormForAdd(Model model) {
        model.addAttribute("employee", new Employee());
        return "employees/employee-form";
    }

    // Save employee from form
    @PostMapping("/save")
    public String saveEmployee(@ModelAttribute("employee") Employee employee) {
        employeeService.save(employee);
        return "redirect:/employees/list";  // Redirect after POST
    }
}
```

### Thymeleaf Template (HTML)

```html
<!-- templates/employees/list.html -->
<html xmlns:th="http://www.thymeleaf.org">
<body>
    <table>
        <tr th:each="emp : ${employees}">
            <td th:text="${emp.firstName}"></td>
            <td th:text="${emp.lastName}"></td>
            <td th:text="${emp.email}"></td>
        </tr>
    </table>
</body>
</html>
```

---

## 17. Spring Security

Spring Security provides **authentication** (who are you?) and **authorization** (what can you do?).

**Add dependency:**
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

Simply adding this dependency protects **all endpoints** with a login form automatically.

### Configuring Users and Roles

```java
@Configuration
public class SecurityConfig {

    @Bean
    public InMemoryUserDetailsManager userDetailsManager() {
        UserDetails john = User.builder()
            .username("john")
            .password("{noop}password123")  // {noop} = plain text (dev only)
            .roles("EMPLOYEE")
            .build();

        UserDetails mary = User.builder()
            .username("mary")
            .password("{noop}password123")
            .roles("EMPLOYEE", "MANAGER")
            .build();

        return new InMemoryUserDetailsManager(john, mary);
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(config ->
            config
                .requestMatchers("/").hasRole("EMPLOYEE")
                .requestMatchers("/leaders/**").hasRole("MANAGER")
                .anyRequest().authenticated()
        )
        .formLogin(form -> form.loginPage("/showMyLoginPage").permitAll())
        .logout(logout -> logout.permitAll());

        return http.build();
    }
}
```

---

## 18. Aspect-Oriented Programming (AOP)

AOP lets you add **cross-cutting concerns** (logging, security, performance) to multiple methods without modifying them.

> **Analogy:** AOP is like a security camera — it watches and records events without the subjects knowing or changing their behavior.

### Key Concepts

| Term | Meaning |
|---|---|
| **Aspect** | The class that contains cross-cutting logic |
| **Advice** | The actual code that runs (the action) |
| **Join Point** | A point in execution (method call, etc.) |
| **Pointcut** | An expression that matches which join points to intercept |

### Types of Advice

| Annotation | When it Runs |
|---|---|
| `@Before` | Before the method executes |
| `@AfterReturning` | After method returns successfully |
| `@AfterThrowing` | After method throws an exception |
| `@After` | After method, regardless of outcome (like `finally`) |
| `@Around` | Before AND after — most powerful, wraps the method |

### Example: Logging Aspect

```java
@Aspect
@Component
public class LoggingAspect {

    private Logger logger = Logger.getLogger(getClass().getName());

    // @Before — runs before any method in the DAO package
    @Before("execution(* com.example.dao.*.*(..))")
    public void logBeforeMethod(JoinPoint joinPoint) {
        String method = joinPoint.getSignature().toShortString();
        logger.info(">>> Calling method: " + method);
    }

    // @AfterReturning — access the return value
    @AfterReturning(
        pointcut = "execution(* com.example.dao.*.*(..))",
        returning = "result"
    )
    public void logAfterMethod(JoinPoint joinPoint, Object result) {
        logger.info(">>> Method returned: " + result);
    }

    // @Around — timing a method call
    @Around("execution(* com.example.service.*.*(..))")
    public Object logAroundMethod(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        Object result = joinPoint.proceed();  // Execute the actual method
        long duration = System.currentTimeMillis() - start;
        logger.info(">>> Duration: " + duration + " ms");
        return result;
    }
}
```

**Add the AOP starter:**
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

### Pointcut Expression Syntax

```
execution(returnType package.Class.method(params))

// Examples:
execution(* com.example.dao.*.*(..))   // any method in any DAO class
execution(public void com.example.dao.AccountDAO.addAccount(..))  // specific method
execution(* com.example.dao.AccountDAO.find*(..))  // methods starting with "find"
```

---

## 19. Quick Reference Cheat Sheet

### Essential Annotations

```java
// Application
@SpringBootApplication     // Main class

// Beans / Components
@Component                 // Generic bean
@Service                   // Service layer
@Repository                // DAO layer
@RestController            // REST controller
@Controller                // MVC controller
@Configuration             // Config class
@Bean                      // Method-level bean definition

// Dependency Injection
@Autowired                 // Inject dependency
@Qualifier("beanName")     // Specify which bean
@Primary                   // Default bean when multiple exist
@Lazy                      // Create bean only when needed
@Value("${prop.key}")      // Inject property value
@Scope("prototype")        // Set bean scope

// REST API
@RequestMapping("/path")   // Base path
@GetMapping("/path")       // HTTP GET
@PostMapping("/path")      // HTTP POST
@PutMapping("/path")       // HTTP PUT
@PatchMapping("/path")     // HTTP PATCH
@DeleteMapping("/path")    // HTTP DELETE
@PathVariable              // Bind URL segment
@RequestBody               // Bind request body to object
@RequestParam              // Bind query parameter
@ResponseBody              // Write return value to response
@ExceptionHandler          // Handle exceptions
@ControllerAdvice          // Global exception handler

// JPA / Hibernate
@Entity                    // Map class to DB table
@Table(name="table_name")  // Specify table name
@Id                        // Primary key
@GeneratedValue            // Auto-generate PK
@Column(name="col")        // Map field to column
@Transactional             // Manage DB transaction

// Lifecycle
@PostConstruct             // Run after bean is created
@PreDestroy                // Run before bean is destroyed

// AOP
@Aspect                    // Mark class as aspect
@Before                    // Run before method
@After                     // Run after method
@AfterReturning            // Run after successful return
@AfterThrowing             // Run after exception
@Around                    // Wrap method execution
```

### Learning Roadmap

```
1. Setup       → JDK 17+, IntelliJ, start.spring.io
2. Basics      → IoC, DI, Beans, @Component, @Autowired
3. Boot        → REST Controller, application.properties
4. Maven       → pom.xml, Starters, project structure
5. Tools       → DevTools, Actuator
6. Database    → JPA, Hibernate, EntityManager, Spring Data JPA
7. REST API    → CRUD endpoints, Jackson, Exception Handling
8. Web UI      → Spring MVC, Thymeleaf
9. Security    → Spring Security, roles, access control
10. AOP        → Logging, @Before, @Around
11. Advanced   → Spring Boot 4 features, API Versioning
```
