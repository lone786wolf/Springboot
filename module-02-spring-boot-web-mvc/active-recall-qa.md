---
title: "Module 02: Active Recall Q&A & Production Scenario Bank"
course: "Spring Boot & Backend Engineering"
module: 2
role_lens: "Senior SDE-2 & Technical Faculty"
date: 2026-12-03
tags: [active-recall, flashcards, interview-questions, scenarios, spring-mvc, jpa, validation, streams]
---

# Module 02 — Active Recall Q&A Bank (76 Flashcards)

> **How to Practice:** Read the question, speak or jot down your answer from memory **first**, then click **Reveal Answer** to verify. Track weak cards for your `R1` / `R2` / `R3` / `R4` spaced-repetition rounds.

---

## Part A: Core Conceptual Interview Questions (Q1–Q51)

### Section 1: Spring MVC & `DispatcherServlet` (Q1–Q10)

#### Q1. What is Spring MVC?
<details>
<summary><b>Reveal Answer</b></summary>

- A web framework inside Spring implementing the **Model-View-Controller** pattern for clean separation of concerns: Controller handles HTTP, Service owns logic, Model carries data, View renders UI (or JSON via message converters for REST APIs).
</details>

#### Q2. What is the role of `DispatcherServlet` in Spring MVC?
<details>
<summary><b>Reveal Answer</b></summary>

- Acts as the **Front Controller** (single entry point for every HTTP request).
- Delegates routing to `HandlerMapping`, invocation to `HandlerAdapter`, rendering/serialization to `ViewResolver` or `HttpMessageConverter`, applies `HandlerInterceptor`s, and centralizes exception handling.
</details>

#### Q3. Describe the lifecycle of a Spring MVC request.
<details>
<summary><b>Reveal Answer</b></summary>

1. Client sends HTTP request -> embedded **Tomcat** forwards to **`DispatcherServlet`**.
2. `DispatcherServlet` consults **`HandlerMapping`** to locate matching controller method.
3. Invokes method via **`HandlerAdapter`** (running `HandlerInterceptor`s before/after).
4. Controller delegates to Service/Repository and returns a `ModelAndView` or response body.
5. REST: **`HttpMessageConverter`** (Jackson) serializes object to JSON; Traditional MVC: **`ViewResolver`** resolves JSP/Thymeleaf view.
6. `DispatcherServlet` sends the response back via Tomcat.
</details>

#### Q4. What is the difference between Spring MVC and Spring Boot Web MVC?
<details>
<summary><b>Reveal Answer</b></summary>

- **Spring MVC:** Core web framework requiring manual configuration (`DispatcherServlet` registration in `web.xml`/initializer, view resolvers, component scan).
- **Spring Boot Web MVC:** Opinionated auto-configuration via `spring-boot-starter-web` — auto-registers `DispatcherServlet`, Jackson message converters, component scanning, and embedded Tomcat.
</details>

#### Q5. What is Tomcat's role in a Spring Boot application?
<details>
<summary><b>Reveal Answer</b></summary>

- Embedded **servlet container** bundled with `spring-boot-starter-web`. Listens for incoming HTTP connections, creates servlet request/response objects, and forwards them to `DispatcherServlet` automatically when the fat JAR launches.
</details>

#### Q6. What is the `WebApplicationContext`?
<details>
<summary><b>Reveal Answer</b></summary>

- A web-specialized Spring `ApplicationContext` holding web-layer beans (controllers, view resolvers, interceptors, message converters) used by `DispatcherServlet`.
</details>

#### Q7. What is a DTO, and why do you use it?
<details>
<summary><b>Reveal Answer</b></summary>

- **Data Transfer Object** — a plain Java object carrying data across layers or over the API contract.
- **Why:** Decouples DB schema from API contract, hides sensitive/internal fields (IDs, passwords, audit flags), prevents over-fetching & `LazyInitializationException`, reduces payload size, and simplifies API versioning.
</details>

#### Q8. What is the difference between an Entity and a DTO?
<details>
<summary><b>Reveal Answer</b></summary>

- **Entity:** Maps directly to a database table with JPA annotations (`@Entity`, `@Id`, audit columns).
- **DTO:** Plain API request/response contract containing only client-facing fields and validation annotations.
</details>

#### Q9. What is the role of a controller in Spring Web MVC?
<details>
<summary><b>Reveal Answer</b></summary>

- Receives HTTP requests, extracts inputs (`@PathVariable`, `@RequestParam`, `@RequestBody`), triggers validation (`@Valid`), delegates business processing to services, and returns a `ResponseEntity` or view name.
</details>

#### Q10. What is the difference between `@Controller` and `@RestController`?
<details>
<summary><b>Reveal Answer</b></summary>

- `@Controller` returns logical view names by default (requires `@ResponseBody` on each method to return JSON).
- `@RestController` combines `@Controller` + `@ResponseBody` at the class level so every method serializes its return value directly to the HTTP response body.
</details>

---

### Section 2: HTTP Mappings, Parameters & Service Layer (Q11–Q18)

#### Q11. What are `@RequestMapping`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, and `@DeleteMapping`?
<details>
<summary><b>Reveal Answer</b></summary>

- `@RequestMapping` is the generic URL/HTTP-method mapping annotation (often used at class level for base paths).
- Specialized HTTP verb shortcuts: `@GetMapping` (read), `@PostMapping` (create), `@PutMapping` (full update), `@PatchMapping` (partial update), `@DeleteMapping` (delete).
</details>

#### Q12. What is the difference between `@PathVariable` and `@RequestParam`?
<details>
<summary><b>Reveal Answer</b></summary>

- `@PathVariable`: Extracts mandatory values from the URL path itself (`/shipments/{id}`).
- `@RequestParam`: Extracts query parameters or form fields (`/shipments?status=DELIVERED`), ideal for optional filtering/sorting.
</details>

#### Q13. What is `@RequestBody` used for?
<details>
<summary><b>Reveal Answer</b></summary>

- Reads the HTTP request body and deserializes JSON/XML into a Java DTO via `HttpMessageConverter` (Jackson). Malformed JSON returns `400 Bad Request` before the controller executes.
</details>

#### Q14. What is `@ResponseBody` and how does it work?
<details>
<summary><b>Reveal Answer</b></summary>

- Instructs Spring to serialize the method's return value directly into the HTTP response body via `HttpMessageConverter` (JSON/XML) instead of resolving a view name. Inherited automatically by `@RestController`.
</details>

#### Q15. What are the PUT, PATCH, and DELETE HTTP methods used for?
<details>
<summary><b>Reveal Answer</b></summary>

- **PUT:** Full replacement of an existing resource (client sends full object).
- **PATCH:** Partial update of only changed fields.
- **DELETE:** Hard-deletes or soft-deactivates a resource.
</details>

#### Q16. When should you use PUT versus PATCH?
<details>
<summary><b>Reveal Answer</b></summary>

- Use **PUT** when the client sends the complete resource representation.
- Use **PATCH** when only a subset of fields changes (e.g., updating only `price` and `stock`) to reduce payload size and prevent accidental overwrites of unchanged fields.
</details>

#### Q17. What is the role of the service layer in a Spring application?
<details>
<summary><b>Reveal Answer</b></summary>

- Sits between controllers and repositories; owns business logic, domain validations, multi-repository/API orchestration, Entity<->DTO mapping, and `@Transactional` boundaries.
</details>

#### Q18. How do you keep controllers thin and services fat?
<details>
<summary><b>Reveal Answer</b></summary>

- Restrict controllers strictly to HTTP routing, `@Valid` input validation, and building `ResponseEntity`.
- Move all business rules, calculations, orchestration, and transactions into `@Service` classes for readability and isolated unit testing.
</details>

---

### Section 3: Spring Data JPA, Pagination & Performance (Q19–Q24)

#### Q19. What is a repository in Spring Data JPA?
<details>
<summary><b>Reveal Answer</b></summary>

- An interface (e.g., `extends JpaRepository<Transaction, Long>`) that Spring Data JPA implements automatically at runtime (`SimpleJpaRepository`), providing CRUD, query derivation, pagination, sorting, and custom queries.
</details>

#### Q20. What is the difference between `CrudRepository`, `PagingAndSortingRepository`, and `JpaRepository`?
<details>
<summary><b>Reveal Answer</b></summary>

- `CrudRepository`: Basic CRUD (`save`, `findById`, `deleteById`).
- `PagingAndSortingRepository`: Adds pagination (`Pageable`) and sorting (`Sort`).
- `JpaRepository`: Extends both + JPA-specific operations (`flush`, `saveAll`, batch deletes) — standard choice in Spring Boot.
</details>

#### Q21. How does Spring Data JPA create query methods automatically?
<details>
<summary><b>Reveal Answer</b></summary>

- Uses **query derivation**: parses method names (`findByAccountNumberAndTransactionDateBetween`, keywords `And`, `Or`, `GreaterThan`, `Like`, `OrderBy`, `IgnoreCase`) into JPQL. Use `@Query` for complex JPQL or native SQL.
</details>

#### Q22. What is the purpose of pagination in Spring Data JPA?
<details>
<summary><b>Reveal Answer</b></summary>

- Splits large result sets into smaller chunks (`Page<T>` via `Pageable` with page number, size, and sort) to save JVM memory and improve API latency.
</details>

#### Q23. What is the difference between `FetchType.EAGER` and `FetchType.LAZY`?
<details>
<summary><b>Reveal Answer</b></summary>

- `EAGER`: Loads associated child entities immediately with the parent.
- `LAZY`: Loads children only when accessed — preferred for performance to avoid pulling unnecessary data and triggering N+1 queries.
</details>

#### Q24. What is the N+1 SELECT problem, and how do you avoid it?
<details>
<summary><b>Reveal Answer</b></summary>

- **Problem:** 1 query fetches `N` parent rows, then `N` extra queries fire to lazily fetch children for each parent (e.g., 101 queries for 100 orders).
- **Fixes:** `JOIN FETCH` in `@Query`, `@EntityGraph`, or batch fetching via `hibernate.default_batch_fetch_size`.
</details>

---

### Section 4: Validation, Exception Handling & Response Shaping (Q25–Q33)

#### Q25. What is input validation in Spring Boot?
<details>
<summary><b>Reveal Answer</b></summary>

- Declarative Bean Validation (`spring-boot-starter-validation`) ensuring request DTOs satisfy rules (`@NotBlank`, `@Email`, `@Positive`, `@Size`, `@Pattern`) before reaching the service layer.
</details>

#### Q26. What is the difference between `@Valid` and `@Validated`?
<details>
<summary><b>Reveal Answer</b></summary>

- `@Valid` (Jakarta Bean Validation): Used on `@RequestBody` and nested objects for recursive validation.
- `@Validated` (Spring): Adds **validation groups** and supports class/method-level parameter validation.
</details>

#### Q27. How do you create a custom validation annotation in Spring Boot?
<details>
<summary><b>Reveal Answer</b></summary>

1. Create an `@interface` annotated with `@Retention(RUNTIME)`, `@Target(...)`, and `@Constraint(validatedBy = MyValidator.class)` (plus `message()`, `groups()`, `payload()`).
2. Implement `ConstraintValidator<MyAnnotation, FieldType>` and override `isValid(...)`.
3. Apply the annotation to DTO fields and trigger with `@Valid`.
</details>

#### Q28. What is `@ControllerAdvice` and `@RestControllerAdvice`?
<details>
<summary><b>Reveal Answer</b></summary>

- `@ControllerAdvice`: Marks a global advisor class across controllers (`@ExceptionHandler`, `@InitBinder`, `@ModelAttribute`).
- `@RestControllerAdvice`: Combines `@ControllerAdvice` + `@ResponseBody` so error/transformed payloads serialize directly as JSON.
</details>

#### Q29. What is `@ExceptionHandler`?
<details>
<summary><b>Reveal Answer</b></summary>

- Marks a method that catches a specific exception type (e.g., `@ExceptionHandler(ResourceNotFoundException.class)`) and returns a structured `ResponseEntity` with the proper HTTP status instead of bubbling up a raw 500 error.
</details>

#### Q30. How do you handle validation errors in Spring Boot?
<details>
<summary><b>Reveal Answer</b></summary>

- Catch `MethodArgumentNotValidException` in a `@RestControllerAdvice` `@ExceptionHandler`, read `ex.getBindingResult().getAllErrors()` (or field errors), and return `400 Bad Request` with a clean structured JSON error list.
</details>

#### Q31. How do you transform or customize API responses in Spring Web MVC?
<details>
<summary><b>Reveal Answer</b></summary>

- Use `ResponseEntity` (status/headers/body), dedicated DTOs, Jackson annotations (`@JsonProperty`, `@JsonIgnore`, `@JsonFormat`), message converters (JSON/XML), and global `ResponseBodyAdvice<Object>` (`GlobalResponseHandler`) to wrap every response in a uniform `ApiResponse<T>`.
</details>

#### Q32. What is `ResponseEntity`?
<details>
<summary><b>Reveal Answer</b></summary>

- Spring wrapper representing the full HTTP response — status code (`200`, `201`, `404`), headers (e.g., `Location`), and body — giving controllers complete control over what clients receive.
</details>

#### Q33. How do you use Jackson annotations to shape JSON responses?
<details>
<summary><b>Reveal Answer</b></summary>

- `@JsonProperty("customer_name")`: Rename JSON key (and fix boolean `isActive` naming).
- `@JsonIgnore`: Exclude field from JSON.
- `@JsonFormat(pattern = "yyyy-MM-dd", shape = JsonFormat.Shape.STRING)`: Format dates/timestamps.
- `@JsonInclude(JsonInclude.Include.NON_NULL)`: Omit null fields from payloads.
</details>

---

### Section 5: Java 8 Lambdas, Streams & `Optional` (Q34–Q45)

#### Q34. What is a lambda expression in Java 8?
<details>
<summary><b>Reveal Answer</b></summary>

- Concise syntax `(params) -> body` representing an anonymous function that implements a functional interface (replacing verbose anonymous inner classes).
</details>

#### Q35. What is a functional interface?
<details>
<summary><b>Reveal Answer</b></summary>

- An interface with **exactly one abstract method** (marked with `@FunctionalInterface`). Built-ins: `Predicate`, `Function`, `Consumer`, `Supplier`.
</details>

#### Q36. What are intermediate and terminal operations in the Stream API?
<details>
<summary><b>Reveal Answer</b></summary>

- **Intermediate (lazy):** Return another `Stream` without executing yet (`filter`, `map`, `flatMap`, `sorted`, `distinct`, `limit`).
- **Terminal (eager):** Trigger single-pass pipeline execution and produce a result (`collect`, `forEach`, `reduce`, `count`, `findFirst`).
</details>

#### Q37. What is the difference between `map` and `flatMap` in streams?
<details>
<summary><b>Reveal Answer</b></summary>

- `map`: 1-to-1 transform (`Order -> List<OrderItem>` produces `Stream<List<OrderItem>>`).
- `flatMap`: 1-to-many transform + flatten (`orders.stream().flatMap(o -> o.getItems().stream())` produces a flat `Stream<OrderItem>`).
</details>

#### Q38. How do you filter and collect data using streams?
<details>
<summary><b>Reveal Answer</b></summary>

- Chain `.filter(predicate)` followed by `.collect(Collectors.toList())` — e.g., `transactions.stream().filter(t -> t.getAmount() > 10000).collect(Collectors.toList())`.
</details>

#### Q39. What is the purpose of `reduce` in streams?
<details>
<summary><b>Reveal Answer</b></summary>

- Combines stream elements into a single aggregated value using an identity and accumulator — e.g., `amounts.stream().reduce(0, Integer::sum)`.
</details>

#### Q40. How do you group or partition data with streams?
<details>
<summary><b>Reveal Answer</b></summary>

- `Collectors.groupingBy(classifier)` groups elements into a `Map<K, List<T>>` by key; `Collectors.partitioningBy(predicate)` splits into two boolean buckets (`true` / `false`).
</details>

#### Q41. What is `Optional`, and why is it useful?
<details>
<summary><b>Reveal Answer</b></summary>

- Java 8 container representing a value that may or may not be present — forces callers to explicitly handle absence (`.orElseThrow(...)`, `.ifPresent(...)`, `.map(...)`) instead of risking `NullPointerException`.
</details>

#### Q42. What are method references, and when do you use them?
<details>
<summary><b>Reveal Answer</b></summary>

- Shorthand for lambdas that merely delegate to an existing method — e.g., `String::toUpperCase` instead of `s -> s.toUpperCase()`.
</details>

#### Q43. What is lazy evaluation in streams?
<details>
<summary><b>Reveal Answer</b></summary>

- Intermediate operations do not run until a terminal operation is invoked, allowing stream fusion and short-circuiting (e.g., filtering before mapping avoids wasted transformations).
</details>

#### Q44. What are `peek`, `limit`, and `skip` used for in streams?
<details>
<summary><b>Reveal Answer</b></summary>

- `peek`: Inspects elements mid-pipeline for debugging without mutating them.
- `limit(n)`: Truncates stream to at most `n` elements.
- `skip(n)`: Discards the first `n` elements (`skip(10).limit(20)` gives simple pagination).
</details>

#### Q45. How do you find duplicates in a list using streams?
<details>
<summary><b>Reveal Answer</b></summary>

- Efficient `O(n)` way: `Set<T> seen = new HashSet<>(); list.stream().filter(x -> !seen.add(x)).collect(Collectors.toSet())`, OR `Collectors.groupingBy(Function.identity(), Collectors.counting())` filtered by `count > 1`.
</details>

---

### Section 6: Interceptors, Static Resources, Content Negotiation & Testing (Q46–Q51)

#### Q46. What is a `HandlerInterceptor`, and when do you use it?
<details>
<summary><b>Reveal Answer</b></summary>

- Spring MVC hook with `preHandle` (runs before controller; returning `false` blocks request), `postHandle` (after controller, before view), and `afterCompletion` (cleanup/final logging). Registered via `WebMvcConfigurer.addInterceptors()` for request logging, correlation IDs, or header checks.
</details>

#### Q47. How do you serve static resources in Spring Boot Web MVC?
<details>
<summary><b>Reveal Answer</b></summary>

- Automatically served from `/static`, `/public`, `/resources`, or `/META-INF/resources` on the classpath, or customized via `WebMvcConfigurer.addResourceHandlers()`.
</details>

#### Q48. What is content negotiation in Spring MVC?
<details>
<summary><b>Reveal Answer</b></summary>

- Mechanism allowing the same controller endpoint to return different formats (JSON vs XML) based on the client's `Accept` header using `ContentNegotiatingViewResolver` and registered `HttpMessageConverter`s.
</details>

#### Q49. What is the difference between a filter and an interceptor?
<details>
<summary><b>Reveal Answer</b></summary>

- **Servlet Filter:** Servlet container level, runs *before* `DispatcherServlet` — ideal for CORS, compression, security headers.
- **HandlerInterceptor:** Spring MVC level, runs *after* `DispatcherServlet` with access to controller handler/model — ideal for Spring-aware auth checks, timing, and logging.
</details>

#### Q50. How do you write a unit test for a Spring MVC controller?
<details>
<summary><b>Reveal Answer</b></summary>

- Annotate with `@WebMvcTest(MyController.class)`, inject `MockMvc`, mock services with `@MockBean`, stub behavior via `when(...).thenReturn(...)`, call `mockMvc.perform(post(...).contentType(APPLICATION_JSON).content(...))`, and assert status, JSON body, and `verify(...)`.
</details>

#### Q51. What is `@WebMvcTest` used for?
<details>
<summary><b>Reveal Answer</b></summary>

- A Spring Boot test slice that loads **only** the Spring MVC web layer for a target controller without starting the full context or database — making controller unit tests fast and isolated.
</details>

---

## Part B: Senior SDE-2 Scenario-Based Production Questions (S1–S25)

#### S1. A banking portal receives `POST /accounts/{id}/transfer`. Walk through the Spring MVC flow.
<details>
<summary><b>Reveal Answer</b></summary>

- Tomcat accepts request -> forwards to `DispatcherServlet` -> `HandlerMapping` finds `AccountController.transferFunds` -> `HandlerAdapter` invokes it with `@PathVariable id` & `@RequestBody TransferRequestDto` -> calls `@Transactional TransferService` (validates balance, fraud check, debits/credits) -> returns `ResponseEntity` (`201 Created` + `Location` header) -> Jackson serializes DTO to JSON -> `DispatcherServlet` returns response.
</details>

#### S2. A supply-chain client wants to update only a shipment's delivery date. Which HTTP method and annotation do you use?
<details>
<summary><b>Reveal Answer</b></summary>

- **`PATCH`** with `@PatchMapping("/shipments/{shipmentId}")`, `@PathVariable shipmentId`, and a focused DTO containing only `deliveryDate` (and optional optimistic-locking version) -> loads existing shipment, updates field, saves, returns `200 OK`.
</details>

#### S3. A bank needs to expose account details while hiding internal DB ID and full address. How do you handle this?
<details>
<summary><b>Reveal Answer</b></summary>

- Create a dedicated `AccountDto` containing only permitted API fields (account number, type, balance, masked phone). Map `Account` entity -> `AccountDto` in the service layer (MapStruct/ModelMapper/manual) and return **only** the DTO from the controller.
</details>

#### S4. A supply-chain API accepts a huge CSV upload of orders. How do you validate each row before saving?
<details>
<summary><b>Reveal Answer</b></summary>

- Stream the CSV (avoid loading all into memory), map each row to `OrderImportDto`, run programmatic Bean Validation via an injected `Validator`, collect row-level errors (row number, field, message), batch-save valid rows with `saveAll`, and return a summary report (total, succeeded, failed, errors).
</details>

#### S5. A banking API returns `500 Internal Server Error` for every invalid request. How do you fix it?
<details>
<summary><b>Reveal Answer</b></summary>

- Add `@RestControllerAdvice` with targeted `@ExceptionHandler`s: `MethodArgumentNotValidException` -> `400`, `AccountNotFoundException` -> `404`, business rule violations -> `409`/`422`, unexpected `Exception` -> `500` (log stack trace internally, return generic reference ID) — all using one consistent error schema.
</details>

#### S6. A search endpoint returns 100,000 shipment records and freezes the UI. How do you fix it?
<details>
<summary><b>Reveal Answer</b></summary>

- Add `Pageable` to the repository method, return `Page<ShipmentDto>` with default page size & sort, and enforce a maximum allowed page size so clients cannot request unbounded rows.
</details>

#### S7. A fund-transfer DTO has different validation rules for retail vs corporate customers. How do you manage this?
<details>
<summary><b>Reveal Answer</b></summary>

- Use **Validation Groups**: define marker interfaces `RetailValidation` and `CorporateValidation`, annotate fields with `@NotNull(groups = CorporateValidation.class)`, and trigger with `@Validated(CorporateValidation.class)` on the controller method.
</details>

#### S8. An order response must show `totalAmount`, `currency`, and `itemCount` (not matching the entity). How do you build it?
<details>
<summary><b>Reveal Answer</b></summary>

- Create a purpose-built `OrderSummaryDto`, fetch `Order` + line items via `JOIN FETCH` in the service, compute `totalAmount` & `itemCount`, map to `OrderSummaryDto`, and return it from the controller.
</details>

#### S9. Group banking transactions by type and show the sum per type using Streams.
<details>
<summary><b>Reveal Answer</b></summary>

- `transactions.stream().collect(Collectors.groupingBy(Transaction::getType, Collectors.summarizingDouble(Transaction::getAmount)))` -> gives `Map<String, DoubleSummaryStatistics>` (sum, count, avg, min, max), then map entries to `List<TransactionSummaryDto>`.
</details>

#### S10. Return the top 5 highest-value orders placed in the last 30 days using Streams.
<details>
<summary><b>Reveal Answer</b></summary>

- `orders.stream().filter(o -> o.getOrderDate().isAfter(LocalDate.now().minusDays(30))).sorted(Comparator.comparing(Order::getTotalAmount).reversed()).limit(5).collect(Collectors.toList())`
</details>

#### S11. A developer calls `repository.findAll()` on millions of transactions. What is the risk and fix?
<details>
<summary><b>Reveal Answer</b></summary>

- **Risk:** `OutOfMemoryError` and severe GC pauses/latency.
- **Fix:** Use `Pageable` pagination, `Stream<Transaction>` batch processing, or DB-level SQL/JPQL aggregation for reports.
</details>

#### S12. Flatten all product IDs across a list of orders (each with `List<OrderItem>`) using `flatMap`.
<details>
<summary><b>Reveal Answer</b></summary>

- `orders.stream().flatMap(order -> order.getItems().stream()).map(OrderItem::getProductId).distinct().collect(Collectors.toList())`
</details>

#### S13. Enforce date format `yyyy-MM-dd HH:mm` in JSON payloads.
<details>
<summary><b>Reveal Answer</b></summary>

- Put `@JsonFormat(pattern = "yyyy-MM-dd HH:mm", shape = JsonFormat.Shape.STRING)` on DTO date fields, OR register a global `Jackson2ObjectMapperBuilderCustomizer` bean.
</details>

#### S14. Build a flexible shipment search filtering by optional `status`, `destination`, or `dateRange`.
<details>
<summary><b>Reveal Answer</b></summary>

- For fixed small combos: derived query methods.
- For dynamic optional combinations: extend `JpaSpecificationExecutor<Shipment>`, chain `Specification<Shipment>` predicates only for non-null filters, and call `repository.findAll(spec, pageable)`.
</details>

#### S15. Reject transfers exceeding a customer's daily limit. Where do you enforce this rule?
<details>
<summary><b>Reveal Answer</b></summary>

- **Service layer** (not controller or DTO validation) — because it requires querying DB transaction history to compute the day's running total and throwing a domain exception if exceeded.
</details>

#### S16. Spring Boot starts cleanly, but all controller endpoints return `404`. What do you check?
<details>
<summary><b>Reveal Answer</b></summary>

1. Controller has `@RestController`/`@Controller` and accurate URL mappings.
2. Controller package is under `@SpringBootApplication`'s component-scan root package.
3. `spring.main.web-application-type` is not `none`.
4. No custom `WebMvcConfigurationSupport` bean accidentally disabled Spring Boot's Web MVC auto-configuration.
5. Check Actuator `/beans` to confirm controller registration.
</details>

#### S17. A partner needs XML instead of JSON from the same endpoint. How does Spring handle this?
<details>
<summary><b>Reveal Answer</b></summary>

- **Content Negotiation:** Add `jackson-dataformat-xml` to `pom.xml`. When the client sends `Accept: application/xml`, Spring selects the XML `HttpMessageConverter` and serializes the exact same DTO to XML (DTO needs public no-arg constructor & getters).
</details>

#### S18. Log every incoming banking request and its execution duration. Which MVC component is best?
<details>
<summary><b>Reveal Answer</b></summary>

- **`HandlerInterceptor`**: record start time in `preHandle` (request attribute), compute elapsed ms and log HTTP method, URI, status, and duration in `afterCompletion`, and register globally via `WebMvcConfigurer.addInterceptors()`.
</details>

#### S19. Implement a custom validation rule checking whether a banking account number is `ACTIVE`.
<details>
<summary><b>Reveal Answer</b></summary>

- Create `@ActiveAccount` with `@Constraint(validatedBy = ActiveAccountValidator.class)`. Implement `ConstraintValidator<ActiveAccount, String>`, inject `AccountRepository`, verify account exists with status `ACTIVE` in `isValid`, apply `@ActiveAccount` on DTO field, and trigger with `@Valid`.
</details>

#### S20. Process a list of `DELAYED` orders and send a notification for each using Streams.
<details>
<summary><b>Reveal Answer</b></summary>

- `orders.stream().filter(o -> "DELAYED".equals(o.getStatus())).forEach(notificationService::sendDelayAlert);` (offload to an async executor if notifications are slow).
</details>

#### S21. A report endpoint returns entities directly and auditors want fields hidden. What is the safest fix?
<details>
<summary><b>Reveal Answer</b></summary>

- Introduce dedicated DTOs exposing only audit-approved fields, map entity -> DTO in the service layer, remove `@JsonIgnore` band-aids from entities, and return DTOs from the controller.
</details>

#### S22. A `PATCH` request fails because required DTO fields are missing. Is this expected?
<details>
<summary><b>Reveal Answer</b></summary>

- **Yes**, if the same DTO with `@NotNull`/`@NotBlank` constraints is reused for `PATCH`. Fix by using a dedicated `CustomerPatchDto` (with optional fields), Validation Groups, or `Map<String, Object>` partial patching.
</details>

#### S23. An endpoint throws `LazyInitializationException` after moving to a REST controller. Why, and how do you fix it?
<details>
<summary><b>Reveal Answer</b></summary>

- **Cause:** Jackson tried to serialize a lazily loaded collection on a returned entity *after* the service's Hibernate session/transaction closed.
- **Fix:** Load needed data inside `@Transactional` via `JOIN FETCH`, `@EntityGraph`, or DTO projections, and map to a DTO before returning from the service.
</details>

#### S24. Ensure no duplicate account numbers exist in a batch import using Streams.
<details>
<summary><b>Reveal Answer</b></summary>

- Collect into a `Set` (`!seen.add(accNo)`) or `Collectors.groupingBy` with `count > 1` to detect duplicates in memory, AND back it with a **database unique constraint** as the final concurrency-safe guard.
</details>

#### S25. A `@WebMvcTest` controller test fails because the service is not a bean. What annotation fixes it?
<details>
<summary><b>Reveal Answer</b></summary>

- Annotate the service field in the test class with **`@MockBean`** so Spring injects a Mockito mock into the sliced web context, then stub it with `when(service.method(...)).thenReturn(...)`.
</details>
