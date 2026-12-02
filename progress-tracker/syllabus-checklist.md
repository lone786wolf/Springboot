# Spring Boot Syllabus Checklist

Track module-by-module completion across conceptual mastery, hands-on code, and interview drills.

## Module 01: Introduction to Spring Framework, Spring Boot & Maven

- [x] **1.1 Introduction to Spring Framework** — History (Java EE -> Spring 2003 -> Spring Boot 2014), POJOs, Core Modules, IoC Container
- [x] **1.3 Spring Beans** — Managed Objects, Stereotype Annotations vs `@Configuration`/`@Bean`, Bean Lifecycle, `@PostConstruct`/`@PreDestroy`, Bean Scopes (`singleton`, `prototype`, `request`, `websocket`)
- [x] **1.4 Dependency Injection (DI)** — Loose Coupling, Constructor vs Field vs Setter Injection, `@Autowired`, `@Primary` vs `@Qualifier`, Circular Dependencies
- [x] **1.5 Spring Boot vs Spring Framework** — Starter Dependencies, Auto-Configuration, Externalized Config & Sensible Defaults, Embedded Servers (Tomcat/Jetty/Undertow), JAR vs WAR, Actuator
- [x] **1.6 Auto-Configuration & Spring Boot Internal Flow** — `pom.xml`, `spring-boot-starter-parent`, `spring-boot-dependencies`, `AutoConfiguration.imports`, `@Conditional*` annotations, `@SpringBootApplication`, `SpringApplication.run()` 7-step flow
- [x] **1.7 Maven** — Build & Dependency Management, Maven as the Chef analogy, Default Lifecycle (`validate` -> `deploy`), Maven Wrapper (`./mvnw`), Essential CLI commands (`compile`, `clean`, `test`, `package`, `install`, `deploy`, `spring-boot:run`, `spring-boot:build-image`)
- [x] **Week 1 Homework & Interview Bank** — Annotations inventory, Spring vs Node.js, Spring Boot vs Spring Framework, *Alice and her Bakery* DI project, 51 Conceptual Qs + 20 Scenario Qs

## Module 02: Spring Boot Web MVC, JPA, Validation, Exception Handling & Streams

- [x] **2.1 Spring Boot Web & MVC Architecture** — REST APIs, `spring-boot-starter-web`, `DispatcherServlet` Request Lifecycle, Traditional MVC vs Modern REST (Jackson `HttpMessageConverter`), 3-Layer Architecture
- [x] **2.2 Presentation Layer** — `@RestController` vs `@Controller`, `@RequestMapping` & HTTP shortcuts, `@PathVariable` vs `@RequestParam` vs `@RequestBody`, DTOs, Content Negotiation, Filters vs Interceptors
- [x] **2.3 Persistence Layer & JPA** — Jakarta Persistence API, JDBC -> Hibernate ORM -> Spring Data JPA, H2 In-Memory & File DB + `/h2-console`, `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `JpaRepository` hierarchy, Lombok, `Optional`, `ddl-auto`, Pagination, `LAZY` vs `EAGER`, N+1 SELECT problem
- [x] **2.4 Service Layer** — `@Service`, Thin Controller / Fat Service, DRY, `ModelMapper` Bean via `@Configuration`, Java 8 Lambdas, Functional Interfaces & Streams
- [x] **2.5 PUT, PATCH & DELETE Mappings** — Full Update vs Partial Update (`Map<String, Object>` + `ReflectionUtils`), `existsById` & `deleteById`, Jackson `isActive` Boolean Trap (`@JsonProperty`), `ResponseEntity` Status Codes (`200`, `201`, `404`)
- [x] **2.6 Input Validation** — `spring-boot-starter-validation`, `@Valid` vs `@Validated` (Groups), 21+ Bean Validation Annotations, Custom Validation Annotations (`@Constraint`, `ConstraintValidator`, `@Retention`, `@Target`)
- [x] **2.7 Exception Handling** — `@ExceptionHandler`, `@RestControllerAdvice`, `GlobalExceptionHandler`, `ApiError` (`@Builder`, `subErrors`), `ResourceNotFoundException`, `MethodArgumentNotValidException` (`BindingResult`)
- [x] **2.8 Transforming API Response** — `GlobalResponseHandler` (`ResponseBodyAdvice<Object>`), Generic `ApiResponse<T>` (`timestamp`, `data`, `error`), `@JsonFormat`
- [x] **2.9 Controller Testing & Homework** — `@WebMvcTest` + `MockMvc` + `@MockBean`, Department REST APIs, Custom `@PrimeNumberValidation` & `@PasswordValidation`, 51 Conceptual Qs + 25 Scenario Qs
