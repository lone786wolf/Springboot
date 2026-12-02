---
title: "Module 02: Spring Boot Web MVC, JPA, Validation, Exception Handling & Streams"
course: "Spring Boot & Backend Engineering"
module: 2
role_lens: "Senior SDE-2 & Technical Faculty"
date: 2026-12-03
tags: [spring-mvc, rest-api, jpa, hibernate, validation, exception-handling, response-advice, streams, lambdas, testing, backend]
---

# Module 02 — Spring Boot Web MVC, JPA, Validation, Exception Handling & Streams

> **Sources:** Coding Shuttle Week 2 Slide Deck (`Spring_Boot_Web_MVC_Full_Notes.pdf`) | Live Lecture Transcript (2.1–2.8 + Homework) | Tutorial Codebase (`springbootwebtutorial`) | Module 2 Interview Question Bank (`interview_questions_springboot_mvc.pdf`)

---

## 2.1 Spring Boot Web & MVC Architecture

### Client-Server, APIs & REST
- **API** *(Application Programming Interface)*: Contract/medium enabling communication between two systems (e.g., mobile client fetching Instagram reels from a backend server).
  - Common paradigms: **REST** *(stateless HTTP/JSON — dominant for microservices)*, **SOAP** *(strict XML)*, **WebSockets** *(full-duplex real-time)*.
- **REST** *(Representational State Transfer)* Standard Conventions:
  - `GET /users` -> Retrieve all users.
  - `GET /users/{id}` -> Retrieve a specific user by ID.
  - `POST /users` -> Create a new user.
  - `PUT /users/{id}` -> Full replacement update of an existing user.
  - `PATCH /users/{id}` -> Partial update of specific fields.
  - `DELETE /users/{id}` -> Remove (or soft-delete) a user.
- **What `spring-boot-starter-web` Bundles:** `spring-boot-starter`, `spring-core`, `spring-mvc`, **Jackson** *(JSON serialization/deserialization)*, and **`spring-boot-starter-tomcat`** *(embedded servlet container)*.

### Traditional MVC vs Modern Spring Boot REST Flow
- **MVC** *(Model-View-Controller)* gives **Separation of Concerns**, **Reusability**, **Testability**, and **Scalability**:
  - **Model:** Data / Entity layer.
  - **View:** Presentation format (HTML via JSP/Thymeleaf in legacy apps; **JSON/XML** via `HttpMessageConverter` in REST APIs).
  - **Controller:** Receives HTTP requests, delegates to Service, returns response.
- **Spring MVC vs Spring Boot Web MVC:** Plain Spring MVC requires manual `DispatcherServlet` registration (`web.xml` / Java initializer), view resolvers, and component scan wiring. Spring Boot Web MVC auto-configures all of it via `spring-boot-starter-web`.

### `DispatcherServlet` Request Lifecycle (Must-Know SDE-2 Interview Flow)
```mermaid
flowchart LR
    C["Client<br/>(Browser / Postman)"] --> T["Embedded Tomcat<br/>(Servlet Container)"]
    T --> DS["DispatcherServlet<br/>(Front Controller)"]
    DS --> HM["HandlerMapping<br/>(Finds Matching Controller)"]
    HM --> HA["HandlerAdapter<br/>(Invokes Controller Method)"]
    HA --> CTRL["Controller -> Service -> Repository"]
    CTRL --> MC["HttpMessageConverter<br/>(Jackson POJO <-> JSON)"]
    MC --> DS
    DS --> T --> C
```
- **Step-by-Step Internals:**
  1. Embedded **Tomcat** accepts HTTP connection and creates `HttpServletRequest` & `HttpServletResponse`.
  2. Forwards to **`DispatcherServlet`** *(Front Controller — single entry point backed by `WebApplicationContext`)*.
  3. `DispatcherServlet` consults **`HandlerMapping`** to match URL + HTTP verb to a controller method.
  4. Invokes the controller via **`HandlerAdapter`** *(running any registered `HandlerInterceptor.preHandle()` first)*.
  5. For **REST APIs**, `ViewResolver` is bypassed — **`HttpMessageConverter` (Jackson)** serializes the returned DTO into JSON (or XML if `jackson-dataformat-xml` is present and `Accept: application/xml` is sent — **Content Negotiation**).
  6. `DispatcherServlet` writes the response back through Tomcat to the client.

### 3-Layer Architecture (Strict Boundaries)
- **Presentation Layer (`controllers/` + `dto/`):** Handles HTTP routing, authentication entry, `@Valid` input validation, JSON translation, and `ResponseEntity` building. **Talks ONLY to Service using DTOs.**
- **Business / Service Layer (`services/`):** Owns business rules, orchestration across repositories/external APIs, authorization checks, `@Transactional` boundaries, and **Entity <-> DTO mapping**.
- **Persistence Layer (`repositories/` + `entities/`):** Storage logic only; **the ONLY layer allowed to talk to the database**.

> **SDE-2 Rule — Never Leak Entities to Controllers:**
> Entities mirror DB tables (internal IDs, passwords, audit fields, lazy Hibernate proxies). Always exchange **DTOs** at the API boundary to protect sensitive fields, prevent `LazyInitializationException`, and decouple DB schema changes from API contracts.

---

## 2.2 Presentation Layer (`controllers/` & `dto/`)

### `@Controller` vs `@RestController`
- **`@Controller`:** Returns logical **view names** (JSP/Thymeleaf) by default; requires `@ResponseBody` on every method that returns raw JSON.
- **`@RestController`:** Shorthand for **`@Controller` + `@ResponseBody`** at class level — every method serializes its return value directly to the HTTP response body via Jackson.

### Request Mappings & Input Extraction
- **Class-level base path:** `@RequestMapping("/employees")` avoids repeating `/employees` on every method.
- **Method shortcuts:** `@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping`.
- **Three Ways to Receive Client Data:**
  1. **`@PathVariable`:** Extracts **mandatory** resource identifiers embedded in the URL path — e.g., `GET /employees/{employeeId}`.
     - If Java variable name differs from placeholder, specify name: `@PathVariable(name = "employeeId") Long id`.
  2. **`@RequestParam`:** Extracts query parameters used for **filtering, sorting, pagination** — e.g., `GET /employees?inputAge=25&sortBy=name`.
     - **Gotcha:** Required by default! Mark optional params explicitly: `@RequestParam(required = false, name = "inputAge") Integer age`.
  3. **`@RequestBody`:** Deserializes complex JSON/XML HTTP body into a Java DTO via Jackson (used in `POST`, `PUT`, `PATCH`). Malformed JSON automatically returns `400 Bad Request`.

### Servlet Filter vs Spring `HandlerInterceptor`
- **Servlet `Filter`** *(Java Servlet API)*: Runs **outside** Spring MVC, *before* `DispatcherServlet` — best for low-level concerns (CORS, compression, security headers, raw request wrapping).
- **`HandlerInterceptor`** *(Spring MVC)*: Runs **inside** `DispatcherServlet` with access to the controller handler (`preHandle`, `postHandle`, `afterCompletion`) — best for request timing/logging, correlation IDs, or per-endpoint Spring metadata checks. Register globally via `WebMvcConfigurer.addInterceptors()`.

---

## 2.3 Persistence Layer & Spring Data JPA

### JPA Architecture Stack
```text
Your Service -> Spring Data JPA (JpaRepository) -> JPA Spec + Hibernate (ORM & JPQL->SQL) -> JDBC API -> DB Driver (H2/MySQL/Postgres) -> Database
```
- **JPA** *(Jakarta Persistence API, formerly Java Persistence API)*: Standard **specification** for **ORM** *(Object-Relational Mapping — Java classes <-> DB tables)*.
- **Hibernate:** Default **JPA Provider** (alternatives: EclipseLink, OpenJPA). Translates Java objects and **JPQL** *(Java Persistence Query Language)* into optimized SQL.
- **Spring Data JPA:** Sits on top of Hibernate and auto-generates concrete repository implementations (`SimpleJpaRepository`) at runtime.

### H2 Database (In-Memory vs Persistent File Mode)
- Dependency: `com.h2database:h2` (version managed by `spring-boot-starter-parent`).
- **In-Memory Mode (default):** Fast for learning/testing, wiped on app restart.
- **File-Based Mode + H2 Web Console (`application.properties`):**
  ```properties
  spring.h2.console.enabled=true
  spring.datasource.url=jdbc:h2:file:~/springbootwebtutorial/db
  spring.datasource.username=anujdb
  spring.datasource.password=anuj123
  spring.jpa.hibernate.ddl-auto=update   # Use 'create' once to generate tables/sequences, then 'update' (never 'create-drop' in prod!)
  ```
  - Access UI at `http://localhost:8080/h2-console`.

### `@Entity` & Lombok Best Practices
- `@Entity`: Marks a class as a persistent JPA entity mapped to a DB table.
- `@Table(name = "employees")`: Customizes table name, unique constraints, and indexes.
- `@Id` + `@GeneratedValue(strategy = GenerationType.AUTO)`: Primary key + auto-generation (`SEQUENCE` for Postgres/H2, `IDENTITY` for MySQL, `AUTO` lets Hibernate pick).
- **Lombok (`org.projectlombok:lombok`):** Use `@Getter`, `@Setter`, `@AllArgsConstructor`, `@NoArgsConstructor` to remove boilerplate.
  - **SDE-2 Production Trap:** Avoid Lombok's `@EqualsAndHashCode` / `@Data` on JPA `@Entity` classes — it breaks Hibernate proxies and causes infinite recursion (`StackOverflowError`) on bi-directional relationships!

### `JpaRepository` Hierarchy & Performance Essentials
- **Hierarchy:** `CrudRepository` *(basic CRUD)* -> `PagingAndSortingRepository` *(adds `Pageable` & `Sort`)* -> **`JpaRepository<EmployeeEntity, Long>`** *(adds `flush()`, `saveAll()`, batch deletes)*.
- **Derived Query Methods:** Spring parses method names like `findByAccountNumberAndTransactionDateBetween(...)` into JPQL automatically. Use `@Query` for complex JPQL/native SQL, or `JpaSpecificationExecutor` for dynamic multi-filter search.
- **`Optional<T>`:** Returned by `findById(id)` to force explicit null-absence handling (`.orElseThrow(...)`, `.map(...)`) and prevent `NullPointerException`.
- **Pagination (`Pageable` -> `Page<T>`):** Never call `findAll()` on tables with millions of rows (`OutOfMemoryError`). Always paginate with `Pageable` and enforce max page-size limits.
- **`FetchType.LAZY` vs `EAGER` & The N+1 SELECT Problem:**
  - `LAZY` loads child collections only on access (preferred default); `EAGER` loads immediately.
  - **N+1 Problem:** 1 query fetches `N` parents, then `N` separate queries fetch each parent's children. **Fix:** `JOIN FETCH` in `@Query`, `@EntityGraph`, or `hibernate.default_batch_fetch_size`.
  - **`LazyInitializationException`:** Happens if Jackson serializes an entity's lazy collection in a REST controller after the service's `@Transactional` Hibernate session closed. **Fix:** Map to a DTO inside the service transaction or use `JOIN FETCH`.

---

## 2.4 Service Layer, `ModelMapper` & Java 8 Streams

### Thin Controller, Fat Service
- Annotate with `@Service` (a `@Component` specialization) and inject dependencies via **constructor injection** (`private final`).
- **DRY Benefit:** If both `EmployeeController` and `DepartmentController` need employee data + logging + authorization, both call `EmployeeService` instead of duplicating repository/security logic.
- **Mapping Entity <-> DTO via `ModelMapper` Bean:**
  ```java
  @Configuration
  public class MapperConfig {
      @Bean
      public ModelMapper getModelMapper() {
          return new ModelMapper();
      }
  }
  ```
  - Single entity: `modelMapper.map(employeeEntity, EmployeeDTO.class)`
  - List via Java Streams:
    ```java
    return employeeRepository.findAll()
            .stream()
            .map(entity -> modelMapper.map(entity, EmployeeDTO.class))
            .collect(Collectors.toList());
    ```

### Java 8 Lambdas, Functional Interfaces & Streams (Interview Must-Knows)
- **Functional Interface:** Exactly **1 abstract method** (`@FunctionalInterface`). Built-ins: `Predicate<T>` (`T -> boolean`), `Function<T,R>` (`T -> R`), `Consumer<T>` (`T -> void`), `Supplier<T>` (`() -> T`).
- **Lazy Evaluation:** **Intermediate operations** (`filter`, `map`, `flatMap`, `sorted`, `distinct`, `limit`, `skip`, `peek`) do **nothing** until a **Terminal operation** (`collect`, `forEach`, `reduce`, `count`, `findFirst`) triggers single-pass execution.
- **`map` vs `flatMap`:**
  - `map`: 1-to-1 transformation (`Order -> List<OrderItem>` gives `Stream<List<OrderItem>>`).
  - `flatMap`: 1-to-many + flatten (`orders.stream().flatMap(o -> o.getItems().stream())` gives a single `Stream<OrderItem>`).
- **High-Yield Stream Recipes:**
  - **Group & Summarize:** `Collectors.groupingBy(Transaction::getType, Collectors.summarizingDouble(Transaction::getAmount))`
  - **Top 5 Recent Orders:** `orders.stream().filter(...).sorted(Comparator.comparing(Order::getTotalAmount).reversed()).limit(5).collect(Collectors.toList())`
  - **Sum via Reduce:** `amounts.stream().reduce(0, Integer::sum)`
  - **Method References:** `String::toUpperCase` instead of `s -> s.toUpperCase()`.

---

## 2.5 PUT, PATCH, DELETE & `ResponseEntity`

### PUT vs PATCH vs DELETE
- **`@PutMapping("/{employeeId}")` (Full Update):** Replaces the entire resource. Checks `isExistsByEmployeeId(id)` (throws `ResourceNotFoundException` or upserts depending on product spec), maps DTO -> Entity, sets ID, saves.
- **`@DeleteMapping("/{employeeId}")`:** Checks `existsById(id)`, calls `deleteById(id)`, returns `true` (or throws `ResourceNotFoundException`).
- **`@PatchMapping("/{employeeId}")` (Partial Update via Reflection):**
  - Accepting `EmployeeDTO` with `null` fields would overwrite existing columns with `null`!
  - Instead, accept `@RequestBody Map<String, Object> updates` and patch **only** the supplied fields using Spring's `ReflectionUtils`:
    ```java
    updates.forEach((field, value) -> {
        Field fieldToBeUpdated = ReflectionUtils.findRequiredField(EmployeeEntity.class, field);
        fieldToBeUpdated.setAccessible(true);
        ReflectionUtils.setField(fieldToBeUpdated, employeeEntity, value);
    });
    return modelMapper.map(employeeRepository.save(employeeEntity), EmployeeDTO.class);
    ```

### Jackson Boolean `isActive` Trap & `@JsonProperty`
- **Bug:** A Java `Boolean isActive` field with Lombok/IDE getters can cause Jackson to serialize/deserialize it as `active` instead of `isActive` (or emit duplicate fields `active` & `isActive`).
- **Fix:** Annotate with `@JsonProperty("isActive")` on the DTO (and use clean Lombok `@Getter`/`@Setter`) so the JSON key stays strictly `"isActive"`.
- Other key Jackson annotations: `@JsonIgnore` *(hide field)*, `@JsonFormat(pattern = "yyyy-MM-dd HH:mm", shape = JsonFormat.Shape.STRING)`, `@JsonInclude(JsonInclude.Include.NON_NULL)`.

### `ResponseEntity<T>` for Proper HTTP Status Codes
- Wraps body + HTTP status code + headers:
  - `GET` found -> `ResponseEntity.ok(dto)` (`200 OK`)
  - `GET` missing -> `ResponseEntity.notFound().build()` (`404 Not Found`) or throw `ResourceNotFoundException`
  - `POST` created -> `new ResponseEntity<>(savedDto, HttpStatus.CREATED)` (`201 Created`)
  - Validation failure -> `400 Bad Request`

---

## 2.6 Input Validation & Custom Annotations

### Setup & Triggering
- Dependency: `spring-boot-starter-validation` (Jakarta Bean Validation + Hibernate Validator).
- **Critical Trigger:** Putting constraints on `EmployeeDTO` alone does **nothing** until you annotate the controller parameter with **`@Valid`** (e.g., `@RequestBody @Valid EmployeeDTO inputEmployee`).
- **`@Valid` vs `@Validated`:**
  - `@Valid` (Jakarta standard): Validates request bodies & nested objects recursively.
  - `@Validated` (Spring extension): Supports **Validation Groups** (e.g., `RetailValidation.class` vs `CorporateValidation.class`) and class/method-level parameter validation.

### Built-In Bean Validation Annotations
- **Null / String:** `@Null`, `@NotNull`, `@NotEmpty` *(not null & length > 0; collections/arrays/strings)*, `@NotBlank` *(strings only: not null & trimmed length > 0 — preferred for strings!)*, `@Size(min, max)`, `@Length` *(Hibernate)*, `@Email`, `@Pattern(regexp = "^(ADMIN|USER)$")`, `@URL`, `@CreditCardNumber`.
- **Numbers:** `@Min`, `@Max`, `@Range` *(Hibernate)*, `@Positive`, `@PositiveOrZero`, `@Negative`, `@NegativeOrZero`, `@Digits(integer = 6, fraction = 2)`, `@DecimalMin("100.50")`, `@DecimalMax("100000.99")`.
- **Dates:** `@Past`, `@PastOrPresent`, `@Future`, `@FutureOrPresent`.
- **Booleans & Nesting:** `@AssertTrue`, `@AssertFalse`, `@Valid` *(recursive nested object validation)*.

### Creating a Custom Validation Annotation
1. **Retention Policies:** `SOURCE` *(discarded by compiler)*, `CLASS` *(in `.class`, discarded by JVM)*, **`RUNTIME`** *(retained by JVM for reflection — required for validation!)*.
2. **Define Annotation (`@interface`)** with `@Retention(RUNTIME)`, `@Target({FIELD, PARAMETER})`, `@Constraint(validatedBy = ...)`, plus mandatory `message()`, `groups()`, `payload()`:
   ```java
   @Retention(RetentionPolicy.RUNTIME)
   @Target({ElementType.FIELD, ElementType.PARAMETER})
   @Constraint(validatedBy = {EmployeeRoleValidator.class})
   public @interface EmployeeRoleValidation {
       String message() default "Role of Employee can either be USER or ADMIN";
       Class<?>[] groups() default {};
       Class<? extends Payload>[] payload() default {};
   }
   ```
3. **Implement `ConstraintValidator<Annotation, FieldType>`:**
   ```java
   public class EmployeeRoleValidator implements ConstraintValidator<EmployeeRoleValidation, String> {
       @Override
       public boolean isValid(String inputRole, ConstraintValidatorContext context) {
           if (inputRole == null) return false;
           return List.of("USER", "ADMIN").contains(inputRole);
       }
   }
   ```
   *(Gotcha: Always null-check `inputRole` inside `isValid` to avoid `NullPointerException`!)*

---

## 2.7 Global Exception Handling (`advices/` & `exceptions/`)

- **Why Handle Exceptions Globally?** Prevents app crashes, hides raw stack traces from clients, gives frontend teams a **uniform error contract**, and centralizes logging.
- **Custom Exception:** `public class ResourceNotFoundException extends RuntimeException { public ResourceNotFoundException(String message) { super(message); } }`
- **Structured Error Payload (`ApiError`):**
  ```java
  @Data
  @Builder
  public class ApiError {
      private HttpStatus status;
      private String message;
      private List<String> subErrors;
  }
  ```
- **Global Handler (`@RestControllerAdvice` = `@ControllerAdvice` + `@ResponseBody`):**
  - `@ExceptionHandler(ResourceNotFoundException.class)` -> returns `404 Not Found` with `exception.getMessage()`.
  - `@ExceptionHandler(MethodArgumentNotValidException.class)` -> extracts all field validation failures via:
    ```java
    List<String> errors = exception.getBindingResult()
            .getAllErrors()
            .stream()
            .map(DefaultMessageSourceResolvable::getDefaultMessage)
            .collect(Collectors.toList());
    ```
    Returns `400 Bad Request` with `message = "Input validation failed"` and `subErrors = errors`.
  - `@ExceptionHandler(Exception.class)` -> fallback catch-all returning `500 Internal Server Error` *(most specific handler always wins first)*.

---

## 2.8 Global API Response Transformation (`ResponseBodyAdvice`)

- **Problem:** Controllers return raw DTOs on success and `ApiError` on failure — frontend teams need **one uniform envelope** across every endpoint.
- **Generic Envelope (`ApiResponse<T>`):**
  ```java
  @Data
  public class ApiResponse<T> {
      @JsonFormat(pattern = "hh:mm:ss dd-MM-yyyy")
      private LocalDateTime timeStamp;
      private T data;
      private ApiError error;

      public ApiResponse() { this.timeStamp = LocalDateTime.now(); }
      public ApiResponse(T data) { this(); this.data = data; }
      public ApiResponse(ApiError error) { this(); this.error = error; }
  }
  ```
  - At any time, either `data` is populated (`error = null`) OR `error` is populated (`data = null`).
- **Interceptor (`GlobalResponseHandler`):**
  ```java
  @RestControllerAdvice
  public class GlobalResponseHandler implements ResponseBodyAdvice<Object> {
      @Override
      public boolean supports(MethodParameter returnType, Class<? extends HttpMessageConverter<?>> converterType) {
          return true; // Apply to all controller responses
      }

      @Override
      public Object beforeBodyWrite(Object body, MethodParameter returnType, MediaType selectedContentType,
                                    Class<? extends HttpMessageConverter<?>> selectedConverterType,
                                    ServerHttpRequest request, ServerHttpResponse response) {
          if (body instanceof ApiResponse<?>) return body; // Avoid double-wrapping errors!
          return new ApiResponse<>(body);
      }
  }
  ```
- **In `GlobalExceptionHandler`:** Wrap `ApiError` inside `ResponseEntity<ApiResponse<?>>` via a private helper `buildErrorResponseEntity(ApiError)` so errors and successes share the exact same outer JSON schema.

---

## 2.9 Unit Testing Spring MVC Controllers (`@WebMvcTest`)

- **`@WebMvcTest(EmployeeController.class)`:** Test slice that loads **only** the web layer for that controller (no DB, no full context -> ultra-fast).
- Inject **`MockMvc`** to simulate HTTP requests without booting Tomcat.
- Annotate service dependency with **`@MockBean`** (Mockito mock), stub with `when(service.method(...)).thenReturn(...)`, execute `mockMvc.perform(post("/employees").contentType(MediaType.APPLICATION_JSON).content(json))`, and assert status, JSON body, and `verify(service, times(1))`.

---

## 2.10 Week 2 Homework & Reference Solutions

### Summary of Homework Tasks
1. **Annotations Inventory:** All Spring Web, JPA, Validation, and Advice annotations *(see `quick-revision.md`)*.
2. **Department CRUD REST APIs:** Entity (`id`, `title`, `isActive`, `createdAt`) with `GET /departments`, `POST /departments`, `PUT /departments`, `DELETE /departments`, `GET /departments/{id}` + `DepartmentService` + `DepartmentRepository`.
3. **Exception Handling for Department:** Throw `ResourceNotFoundException` when department ID doesn't exist; handled automatically by `GlobalExceptionHandler`.
4. **Validation Showcase:** Add fields covering all 25 constraints (`@Null`, `@NotNull`, `@AssertTrue`, `@AssertFalse`, `@Min`, `@Max`, `@DecimalMin`, `@DecimalMax`, `@Negative`, `@NegativeOrZero`, `@Positive`, `@PositiveOrZero`, `@Size`, `@Digits`, `@Past`, `@PastOrPresent`, `@Future`, `@FutureOrPresent`, `@Pattern`, `@Email`, `@NotEmpty`, `@NotBlank`, `@Length`, `@Range`, `@CreditCardNumber`, `@URL`).

### Reference Custom Validator 1: Prime Number (`@PrimeNumberValidation`)
```java
public class PrimeNumberValidator implements ConstraintValidator<PrimeNumberValidation, Integer> {
    @Override
    public boolean isValid(Integer num, ConstraintValidatorContext context) {
        if (num == null || num < 2) return false;
        for (int i = 2; i * i <= num; i++) {
            if (num % i == 0) return false;
        }
        return true;
    }
}
```

### Reference Custom Validator 2: Strong Password (`@PasswordValidation`)
*Criteria: >= 10 chars, >= 1 uppercase, >= 1 lowercase, >= 1 special character.*
```java
public class PasswordValidator implements ConstraintValidator<PasswordValidation, String> {
    private static final String PASSWORD_REGEX = "^(?=.*[A-Z])(?=.*[a-z])(?=.*[^A-Za-z0-9]).{10,}$";

    @Override
    public boolean isValid(String password, ConstraintValidatorContext context) {
        return password != null && password.matches(PASSWORD_REGEX);
    }
}
```
