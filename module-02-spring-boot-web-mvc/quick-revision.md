---
title: "Module 02: 5-Minute Quick Revision Cheat Sheet"
course: "Spring Boot & Backend Engineering"
module: 2
role_lens: "Senior SDE-2 & Technical Faculty"
date: 2026-12-03
tags: [quick-revision, cheat-sheet, spring-mvc, jpa, validation, exception-handling, streams]
---

# Module 02 — 5-Minute Quick Revision Sheet

## 1. Request Lifecycle & Architecture (Recall Cold)

### `DispatcherServlet` REST Lifecycle
`Client` -> `Embedded Tomcat` -> `DispatcherServlet (Front Controller)` -> `HandlerMapping` -> `HandlerAdapter` -> `Controller (DTO) -> Service (Business Logic + Mapping) -> Repository (Entity) -> DB` -> `HttpMessageConverter (Jackson POJO <-> JSON)` -> `Client`

### Strict 3-Layer Boundary
| Layer | Package | Talks To | Data Type | Owns |
| :--- | :--- | :--- | :--- | :--- |
| **Presentation** | `controllers/`, `dto/` | Service only | **DTO** | HTTP routing, `@Valid`, `ResponseEntity` |
| **Service** | `services/` | Controller & Repository | **DTO <-> Entity** | Business rules, `@Transactional`, `ModelMapper` |
| **Persistence** | `repositories/`, `entities/` | Database only | **Entity** | JPA ORM, `JpaRepository`, queries |

---

## 2. High-Yield Comparison Matrices

### `@Controller` vs `@RestController`
| Annotation | Default Return Behavior | JSON Response |
| :--- | :--- | :--- |
| `@Controller` | Logical view name (JSP/Thymeleaf) | Needs `@ResponseBody` per method |
| `@RestController` | `@Controller` + `@ResponseBody` | Every method writes JSON/XML directly to body |

### `@PathVariable` vs `@RequestParam` vs `@RequestBody`
| Annotation | Location | Typical Use | Default Required? |
| :--- | :--- | :--- | :--- |
| `@PathVariable` | `/employees/{id}` | Mandatory resource identifier | Yes |
| `@RequestParam` | `/employees?age=25&sortBy=name` | Filtering, sorting, pagination | Yes (set `required = false` to make optional) |
| `@RequestBody` | HTTP body (JSON/XML) | Complex payload (`POST`/`PUT`/`PATCH`) | Yes |

### `PUT` vs `PATCH` vs `DELETE`
| Verb | Semantics | Implementation Pattern | Typical Status |
| :--- | :--- | :--- | :--- |
| `POST` | Create new resource | `@Valid @RequestBody DTO` | `201 Created` |
| `PUT` | **Full replacement** | Send complete DTO (`@Valid`) | `200 OK` |
| `PATCH` | **Partial update** | `Map<String, Object>` + `ReflectionUtils` (or PatchDTO) | `200 OK` |
| `DELETE` | Delete / deactivate | `existsById` -> `deleteById` | `200 OK` / `204` / `404` |

### `Filter` vs `HandlerInterceptor`
| Aspect | Servlet `Filter` | Spring `HandlerInterceptor` |
| :--- | :--- | :--- |
| Runs Where | Servlet container (**before** `DispatcherServlet`) | Spring MVC (**after** `DispatcherServlet`) |
| Context Access | Raw `ServletRequest`/`ServletResponse` | Controller handler, model, view |
| Best For | CORS, compression, security headers | Request timing/logging, correlation ID, auth checks |

### `CrudRepository` vs `PagingAndSortingRepository` vs `JpaRepository`
- `CrudRepository` -> basic CRUD (`save`, `findById`, `findAll`, `deleteById`, `existsById`).
- `PagingAndSortingRepository` -> adds `Pageable` & `Sort`.
- **`JpaRepository`** -> extends both + `flush()`, `saveAll()`, batch deletes *(default choice)*.

### `@Valid` vs `@Validated`
- **`@Valid` (Jakarta):** Standard; triggers recursive validation on `@RequestBody` DTOs & nested objects.
- **`@Validated` (Spring):** Adds **Validation Groups** (e.g., Retail vs Corporate rules) & class/method-level validation.

---

## 3. Master Annotation Cheat Sheet (Module 2)

| Category | Key Annotations |
| :--- | :--- |
| **Web / Routing** | `@RestController`, `@Controller`, `@ResponseBody`, `@RequestMapping`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping`, `@PathVariable`, `@RequestParam`, `@RequestBody` |
| **JPA / Persistence** | `@Entity`, `@Table(name="...")`, `@Id`, `@GeneratedValue(strategy=...)`, `@Repository`, `@Query`, `@EntityGraph`, `@Transactional` |
| **Jackson JSON** | `@JsonProperty("isActive")`, `@JsonIgnore`, `@JsonFormat(pattern="hh:mm:ss dd-MM-yyyy")`, `@JsonInclude(NON_NULL)` |
| **Bean Validation** | `@Valid`, `@Validated`, `@NotNull`, `@NotEmpty`, `@NotBlank`, `@Size`, `@Length`, `@Min`, `@Max`, `@Range`, `@Positive`, `@PositiveOrZero`, `@Negative`, `@NegativeOrZero`, `@Digits(integer, fraction)`, `@DecimalMin`, `@DecimalMax`, `@Email`, `@Pattern(regexp)`, `@Past`, `@PastOrPresent`, `@Future`, `@FutureOrPresent`, `@AssertTrue`, `@AssertFalse`, `@URL`, `@CreditCardNumber` |
| **Custom Constraints** | `@Retention(RUNTIME)`, `@Target({FIELD, PARAMETER})`, `@Constraint(validatedBy = MyValidator.class)` |
| **Global Advice** | `@RestControllerAdvice`, `@ControllerAdvice`, `@ExceptionHandler(X.class)`, `ResponseBodyAdvice<Object>` |
| **Testing** | `@WebMvcTest(MyController.class)`, `MockMvc`, `@MockBean` |

---

## 4. Global Exception + Uniform Response Envelope Pattern

1. **`ApiResponse<T>`:** `{ timeStamp, data, error }` — only `data` OR `error` is non-null.
2. **`ApiError`:** `{ status, message, subErrors }` (`@Builder`).
3. **`GlobalExceptionHandler` (`@RestControllerAdvice`):**
   - `ResourceNotFoundException` -> `404 Not Found` wrapped in `ApiResponse`.
   - `MethodArgumentNotValidException` -> extract `getBindingResult().getAllErrors()` -> `400 Bad Request` with `subErrors`.
   - `Exception` -> `500 Internal Server Error` fallback.
4. **`GlobalResponseHandler` (`@RestControllerAdvice` implementing `ResponseBodyAdvice<Object>`):**
   - `supports(...)` returns `true`.
   - `beforeBodyWrite(...)`: `if (body instanceof ApiResponse<?>) return body; return new ApiResponse<>(body);`

---

## 5. Java 8 Streams Quick Reference

- **Intermediate (Lazy):** `filter`, `map` *(1:1)*, `flatMap` *(1:N flatten)*, `sorted`, `distinct`, `limit`, `skip`, `peek`.
- **Terminal (Triggers Pipeline):** `collect`, `forEach`, `reduce`, `count`, `findFirst`.
- **Top Collectors:** `Collectors.toList()`, `Collectors.toSet()`, `Collectors.groupingBy(...)`, `Collectors.partitioningBy(...)`, `Collectors.summarizingDouble(...)`.

---

## 6. Top 7 Senior SDE-2 Production Traps

1. **Jackson `isActive` Boolean Bug:** Add `@JsonProperty("isActive")` so Jackson doesn't strip `is` into `"active"` or duplicate keys.
2. **Lombok `@Data`/`@EqualsAndHashCode` on `@Entity`:** Never use on JPA entities (breaks proxies & causes infinite loops on bi-directional relations). Use `@Getter`/`@Setter` instead.
3. **`LazyInitializationException` in REST Controllers:** Caused by returning raw entities directly so Jackson touches a lazy collection after the transaction closed. Always map to a DTO inside `@Transactional` or use `JOIN FETCH`.
4. **N+1 SELECT Problem:** 1 parent query + N child queries. Fix with `JOIN FETCH`, `@EntityGraph`, or `hibernate.default_batch_fetch_size`.
5. **Calling `repository.findAll()` on Huge Tables:** Risks `OutOfMemoryError` — always use `Pageable` + max page size validation.
6. **Forgetting `@Valid` on Controller:** DTO constraints silently do nothing unless `@Valid` is on the `@RequestBody` parameter.
7. **Null Check in Custom `ConstraintValidator.isValid()`:** Always guard `if (value == null) return false;` before calling `.contains()` or `.matches()`.
