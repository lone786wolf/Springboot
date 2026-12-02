# Module 02: Spring Boot Web MVC, JPA, Validation, Exception Handling & Streams

## Files in This Module

- **[notes.md](notes.md)** — Complete Senior SDE-2 Faculty notes merging Week 2 slides, full lecture transcript, tutorial project architecture (`springbootwebtutorial`), production traps, Java 8 Streams, `@WebMvcTest`, and Week 2 Homework reference solutions.
- **[quick-revision.md](quick-revision.md)** — 5-minute cheat sheet (MVC request flow, HTTP mappings & status codes, Bean Validation table, Exception/Response transformation pattern, Streams & JPA N+1 quick fixes, top 7 SDE-2 production traps).
- **[active-recall-qa.md](active-recall-qa.md)** — 76 collapsible active-recall flashcards (`Q1`–`Q51` Conceptual Interview Questions + `S1`–`S25` Production Scenario Questions).

## Production Package Layout Covered

```text
com.codingshuttle.springbootwebtutorial
├── advices/        # ApiError, ApiResponse<T>, GlobalExceptionHandler, GlobalResponseHandler
├── annotations/    # EmployeeRoleValidation, EmployeeRoleValidator (Custom Constraints)
├── configs/        # MapperConfig (ModelMapper @Bean)
├── controllers/    # EmployeeController (@RestController — Thin Layer, DTOs only)
├── dto/            # EmployeeDTO (API Contract + Jakarta Bean Validation)
├── entities/       # EmployeeEntity (@Entity, @Table, @Id, @GeneratedValue)
├── exceptions/     # ResourceNotFoundException
├── repositories/   # EmployeeRepository extends JpaRepository<EmployeeEntity, Long>
└── services/       # EmployeeService (@Service — Fat Business Logic + Mapping)
```
