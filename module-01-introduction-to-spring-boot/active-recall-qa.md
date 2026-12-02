---
title: "Module 01: Active Recall Q&A & Production Scenario Bank"
course: "Spring Boot & Backend Engineering"
module: 1
role_lens: "Senior Software Engineer Faculty"
date: 2026-12-02
tags: [active-recall, flashcards, interview-questions, scenarios, spring-boot, maven]
---

# Module 01 — Active Recall Q&A Bank (71 Flashcards)

> **How to Practice:** Read the question, speak or jot down your answer from memory **first**, then click **Reveal Answer** to verify. Track weak questions for your next spaced-repetition cycle (`R1` / `R2` / `R3` / `R4`).

---

## Part A: Core Conceptual Interview Questions (Q1–Q51)

### Section 1: Spring Framework & IoC (Q1–Q10)

#### Q1. What is the Spring Framework?
<details>
<summary><b>Reveal Answer</b></summary>

- Lightweight Java framework for building enterprise applications.
- Provides an IoC container that manages objects (**beans**) and wires them via **Dependency Injection (DI)**.
- *Example:* In a banking system, Spring manages `AccountService`, `TransactionRepository`, and `PaymentGateway` without manual `new` calls.
</details>

#### Q2. What are the advantages of the Spring Framework?
<details>
<summary><b>Reveal Answer</b></summary>

- Reduces boilerplate code, supports declarative transactions, integrates cleanly with databases & messaging, and makes unit testing easy via DI.
- *Example:* Swap a real `ShippingClient` with a Mockito mock during tests because dependencies are injected externally.
</details>

#### Q3. What are the main modules of the Spring Framework?
<details>
<summary><b>Reveal Answer</b></summary>

- **Spring Core** (Beans & DI), **Spring AOP** (cross-cutting concerns), **Spring Data Access** (JDBC, JPA, Transactions), **Spring MVC/Web** (REST & web apps), **Spring Security** (authN/authZ), and **Spring Test**.
</details>

#### Q4. Why is Spring called a lightweight framework?
<details>
<summary><b>Reveal Answer</b></summary>

- Does not force heavy application servers or inheriting from proprietary framework base classes.
- Uses **POJOs** *(Plain Old Java Objects)* configured with annotations or XML, keeping microservices small and fast to start.
</details>

#### Q5. What is Inversion of Control (IoC) in Spring?
<details>
<summary><b>Reveal Answer</b></summary>

- Design principle where the **Spring container** controls object creation, wiring, and lifecycle instead of your code doing it.
- *Example:* Instead of an order service creating `new WarehouseClient()`, Spring injects a ready-made instance.
</details>

#### Q6. What are the ways to create a Spring Boot project?
<details>
<summary><b>Reveal Answer</b></summary>

- **Spring Initializr** (`start.spring.io`) in a browser, **Spring Boot CLI**, IDE plugins (**IntelliJ IDEA** / Eclipse), or manually creating a Maven/Gradle project.
</details>

#### Q7. What is Spring Initializr?
<details>
<summary><b>Reveal Answer</b></summary>

- Web tool (`start.spring.io`) that generates a ready-to-import Spring Boot project skeleton (directory structure, `pom.xml`, and `@SpringBootApplication` main class) from your chosen language, build tool, Boot version, and starters.
</details>

#### Q8. What is the typical structure of a Spring Boot project?
<details>
<summary><b>Reveal Answer</b></summary>

- `src/main/java`: Application code (commonly organized into `controller`, `service`, `repository`, `model`, `config`) + `@SpringBootApplication` main class in root package.
- `src/main/resources`: `application.properties` / `application.yml` and static files.
- `src/test/java`: Unit & integration tests.
</details>

#### Q9. What is the role of the main class in a Spring Boot application?
<details>
<summary><b>Reveal Answer</b></summary>

- Single entry point containing `main()` and annotated with `@SpringBootApplication`.
- Calls `SpringApplication.run()`, which starts the `ApplicationContext`, triggers auto-configuration, runs component scanning, and starts the embedded server.
</details>

#### Q10. What is the default embedded server in Spring Boot, and how do you switch it?
<details>
<summary><b>Reveal Answer</b></summary>

- Default: **Apache Tomcat**. Also supports **Jetty** and **Undertow**.
- To switch (e.g., to Jetty for high-throughput APIs): exclude `spring-boot-starter-tomcat` from `spring-boot-starter-web` and add `spring-boot-starter-jetty`.
</details>

---

### Section 2: Spring Beans, Lifecycle & Scopes (Q11–Q17)

#### Q11. What is a Spring Bean?
<details>
<summary><b>Reveal Answer</b></summary>

- Any Java object created, configured, wired, and managed by the Spring IoC container (typically annotated with `@Component`, `@Service`, `@Repository`, `@Controller`, or declared via `@Bean`).
</details>

#### Q12. What are Spring bean scopes?
<details>
<summary><b>Reveal Answer</b></summary>

- `singleton` *(default — 1 instance per IoC container)*, `prototype` *(new instance on every request)*, `request` *(1 per HTTP request)*, `session` *(1 per HTTP session)*, and `websocket` *(1 per WebSocket lifecycle)*.
</details>

#### Q13. What is the default bean scope in Spring?
<details>
<summary><b>Reveal Answer</b></summary>

- **`singleton`**: Spring creates exactly one shared instance across the entire `ApplicationContext` — efficient for stateless services like `InterestCalculationService`.
</details>

#### Q14. Are singleton Spring beans thread-safe?
<details>
<summary><b>Reveal Answer</b></summary>

- **No!** Singleton beans are **not** automatically thread-safe.
- If a singleton holds mutable shared state, concurrent threads can corrupt it (race conditions).
- *Fix:* Keep beans **stateless**, pass state via method parameters, or use thread-safe structures (`ConcurrentHashMap`, locks).
</details>

#### Q15. What is the Spring bean lifecycle?
<details>
<summary><b>Reveal Answer</b></summary>

1. Container **creates** bean instance.
2. **Injects** dependencies (constructor/setter/field).
3. Runs initialization callbacks (`@PostConstruct` / `InitializingBean`).
4. Bean is **in use** by the application.
5. Runs destruction callbacks (`@PreDestroy`) when context shuts down.
</details>

#### Q16. What is the difference between `@Component`, `@Service`, `@Repository`, and `@Controller`?
<details>
<summary><b>Reveal Answer</b></summary>

- All four register a Spring bean, but denote distinct architectural layers:
  - `@Component`: Generic bean.
  - `@Service`: Business logic layer.
  - `@Repository`: Data access layer **+ enables automatic persistence exception translation**.
  - `@Controller`: Web/MVC controller layer.
</details>

#### Q17. What is the difference between `@Bean` and `@Component`?
<details>
<summary><b>Reveal Answer</b></summary>

- `@Component`: **Class-level** annotation discovered automatically by `@ComponentScan` (for your own classes).
- `@Bean`: **Method-level** annotation inside a `@Configuration` class to manually instantiate/configure objects — essential for **third-party SDK/library classes** you cannot edit.
</details>

---

### Section 3: Dependency Injection & Wiring (Q18–Q24)

#### Q18. What is Dependency Injection (DI)?
<details>
<summary><b>Reveal Answer</b></summary>

- Pattern where an object receives its dependencies from an external source (Spring IoC) at runtime instead of instantiating them itself with `new`, enabling loose coupling and easy testing.
</details>

#### Q19. What are the types of dependency injection in Spring?
<details>
<summary><b>Reveal Answer</b></summary>

- **Constructor injection** *(recommended)*, **Setter injection**, and **Field injection** (`@Autowired` on field).
</details>

#### Q20. Why is constructor injection preferred in Spring?
<details>
<summary><b>Reveal Answer</b></summary>

- Makes dependencies explicit and required.
- Allows **`final` (immutable)** fields.
- Easy to unit test without reflection or a Spring context.
- **Fails fast at startup** if a dependency is missing or a circular dependency exists.
</details>

#### Q21. What is `@Autowired`?
<details>
<summary><b>Reveal Answer</b></summary>

- Instructs Spring to inject a matching bean automatically **by type** (can be placed on a constructor, setter, or field). Resolve multiple-bean conflicts with `@Qualifier` or `@Primary`.
</details>

#### Q22. What is the difference between `@Qualifier` and `@Primary`?
<details>
<summary><b>Reveal Answer</b></summary>

- `@Primary`: Placed on a bean class to designate it as the **default** when multiple beans of the same type exist.
- `@Qualifier("beanName")`: Placed at the **injection point** to explicitly choose a specific bean by name (takes precedence over `@Primary`).
</details>

#### Q23. What is a circular dependency in Spring, and how do you resolve it?
<details>
<summary><b>Reveal Answer</b></summary>

- Occurs when Bean A depends on Bean B and Bean B depends on Bean A (fails at startup with constructor injection).
- **Best Fix:** Redesign classes for clean separation of concerns or decouple via Spring Events.
- **Short-Term Fixes:** `@Lazy` on one dependency, or setter/field injection.
</details>

#### Q24. What is the difference between IoC and DI?
<details>
<summary><b>Reveal Answer</b></summary>

- **IoC** is the broader architectural **principle** (framework controls object creation and flow).
- **DI** is a concrete **mechanism/pattern** used to implement IoC by supplying dependencies from outside.
</details>

---

### Section 4: Spring Boot vs Spring Framework (Q25–Q29)

#### Q25. What is the difference between Spring and Spring Boot?
<details>
<summary><b>Reveal Answer</b></summary>

- **Spring** is the core framework (IoC, transactions, data access, MVC).
- **Spring Boot** sits on top of Spring and eliminates boilerplate via auto-configuration, embedded servers, and starter dependencies. *(Engine vs Ready-to-Drive Car.)*
</details>

#### Q26. Why do we use Spring Boot over Spring Framework?
<details>
<summary><b>Reveal Answer</b></summary>

- Drastically reduces setup time with auto-configuration, starter POMs, embedded servers, sensible defaults, and production-ready Actuator monitoring — spin up a REST API in minutes instead of hours of XML config.
</details>

#### Q27. What are Spring Boot starter dependencies?
<details>
<summary><b>Reveal Answer</b></summary>

- Curated dependency bundles that pull in everything needed for a layer with pre-aligned versions.
- *Examples:* `spring-boot-starter-web` (Spring MVC, Tomcat, Jackson); `spring-boot-starter-data-jpa` (Hibernate, Spring Data JPA, HikariCP connection pool).
</details>

#### Q28. Does Spring Boot replace Spring Framework?
<details>
<summary><b>Reveal Answer</b></summary>

- **No.** Spring Boot builds *on top of* Spring Framework and still uses Spring Core, Spring MVC, Spring Data, etc. underneath.
</details>

#### Q29. When would you choose plain Spring over Spring Boot?
<details>
<summary><b>Reveal Answer</b></summary>

- When you need granular manual control over every configuration detail, deploy as a WAR to an existing external application server, or maintain a legacy codebase with custom Spring XML/Java setup.
</details>

---

### Section 5: Auto-Configuration & Spring Boot Internals (Q30–Q39)

#### Q30. What is Spring Boot auto-configuration?
<details>
<summary><b>Reveal Answer</b></summary>

- Mechanism that automatically configures Spring beans based on dependencies on your classpath and properties (e.g., adding `spring-boot-starter-data-jpa` auto-configures `DataSource` and `EntityManagerFactory`), while allowing overrides in `application.properties`.
</details>

#### Q31. How does Spring Boot auto-configuration work internally?
<details>
<summary><b>Reveal Answer</b></summary>

- Reads `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` *(or `META-INF/spring.factories` in older versions)* to find candidate auto-configuration classes.
- Evaluates `@Conditional` annotations (`@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty`) so beans are only created when relevant.
</details>

#### Q32. What is `@SpringBootApplication`?
<details>
<summary><b>Reveal Answer</b></summary>

- Convenience meta-annotation combining `@SpringBootConfiguration` (`@Configuration`), `@EnableAutoConfiguration`, and `@ComponentScan`.
</details>

#### Q33. What is the `ApplicationContext` in Spring?
<details>
<summary><b>Reveal Answer</b></summary>

- The Spring IoC container: holds bean definitions, creates and wires beans, manages lifecycles, and provides event publishing and internationalization. Created by `SpringApplication.run()`.
</details>

#### Q34. What is the difference between `ApplicationContext` and `BeanFactory`?
<details>
<summary><b>Reveal Answer</b></summary>

- `BeanFactory`: Basic container with **lazy initialization** and minimal features.
- `ApplicationContext`: Extends `BeanFactory` with **eager initialization**, event propagation, AOP support, and easier integration. Modern Spring Boot apps always use `ApplicationContext`.
</details>

#### Q35. What happens when you run `SpringApplication.run()`?
<details>
<summary><b>Reveal Answer</b></summary>

- Detects `@SpringBootApplication`, prepares the environment (17 property sources), creates & refreshes `ApplicationContext` (component scan + auto-configuration + bean instantiation + `@PostConstruct`), starts the embedded web server, and executes `ApplicationRunner`/`CommandLineRunner` beans.
</details>

#### Q36. What is component scanning?
<details>
<summary><b>Reveal Answer</b></summary>

- Process by which Spring automatically discovers classes annotated with `@Component`, `@Service`, `@Repository`, or `@Controller` under the `@ComponentScan` base package and registers them as beans.
</details>

#### Q37. How do you disable a specific auto-configuration class?
<details>
<summary><b>Reveal Answer</b></summary>

- Code: `@SpringBootApplication(exclude = {DataSourceAutoConfiguration.class})`
- Properties: `spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration`
</details>

#### Q38. What are `@Conditional` annotations in Spring Boot?
<details>
<summary><b>Reveal Answer</b></summary>

- Guard annotations controlling when beans are created:
  - `@ConditionalOnClass`: Class exists on classpath.
  - `@ConditionalOnProperty`: Specific property matches expected value.
  - `@ConditionalOnMissingBean`: Bean isn't already defined by the user.
</details>

#### Q39. How can you view all beans loaded by Spring Boot?
<details>
<summary><b>Reveal Answer</b></summary>

- Inject `ApplicationContext` and call `getBeanDefinitionNames()`, OR enable Spring Boot Actuator and query the `/actuator/beans` endpoint.
</details>

---

### Section 6: Maven & Build Automation (Q40–Q51)

#### Q40. What is Maven and what problem does it solve?
<details>
<summary><b>Reveal Answer</b></summary>

- Build automation and dependency management tool for Java.
- Standardizes project structure, resolves & downloads libraries from repositories, enforces consistent versions across teams, and automates compile/test/package/deploy lifecycles.
</details>

#### Q41. What is a `pom.xml` file?
<details>
<summary><b>Reveal Answer</b></summary>

- **Project Object Model** XML file containing project metadata, parent POM reference, dependencies, plugins, and build settings — the recipe Maven follows to build the project.
</details>

#### Q42. What are the Maven lifecycle phases?
<details>
<summary><b>Reveal Answer</b></summary>

- **Default lifecycle:** `validate` -> `compile` -> `test` -> `package` -> `verify` -> `install` -> `deploy`.
- **Clean lifecycle:** `clean` removes previously generated files (`target/`).
</details>

#### Q43. What is the difference between `mvn clean` and `mvn install`?
<details>
<summary><b>Reveal Answer</b></summary>

- `mvn clean`: Deletes the `target/` directory from previous builds.
- `mvn install`: Compiles, tests, packages, and copies the artifact into your local Maven repository (`~/.m2/repository`). CI pipelines typically run `mvn clean install`.
</details>

#### Q44. What is the difference between `compile`-scope and `test`-scope dependencies?
<details>
<summary><b>Reveal Answer</b></summary>

- `compile` *(default)*: Needed to compile and run the app, and **included** in the production JAR (e.g., `spring-boot-starter-web`).
- `test`: Used **only** during testing (e.g., JUnit, Mockito) and **excluded** from the final production artifact.
</details>

#### Q45. What is the Maven local repository?
<details>
<summary><b>Reveal Answer</b></summary>

- Local cache folder on your machine (default `~/.m2/repository`) where Maven stores downloaded JARs so it checks locally before fetching from Maven Central or a corporate Nexus.
</details>

#### Q46. What is a Maven repository manager like Nexus or Artifactory?
<details>
<summary><b>Reveal Answer</b></summary>

- Private server hosting internal company artifacts and proxying public repositories — used by enterprises/banks to share private libraries, control versions, enforce security, and speed up builds via caching.
</details>

#### Q47. What is `<dependencyManagement>` in Maven?
<details>
<summary><b>Reveal Answer</b></summary>

- Centrally declares dependency versions (BOM) **without adding them directly** to the project, allowing child modules/dependencies to omit `<version>` tags. Spring Boot's parent POM uses this to align all starter versions.
</details>

#### Q48. How do you exclude a transitive dependency in Maven?
<details>
<summary><b>Reveal Answer</b></summary>

- Add an `<exclusions>` block inside the `<dependency>` tag in `pom.xml` to strip conflicting or unwanted transitive JARs (e.g., an old Jackson version or Tomcat).
</details>

#### Q49. How do Maven profiles help in a Spring Boot project?
<details>
<summary><b>Reveal Answer</b></summary>

- Let you define environment-specific build configurations (`dev`, `test`, `prod`) inside the same `pom.xml` (e.g., running H2 tests locally vs Oracle integration tests).
</details>

#### Q50. What is `spring-boot-starter-parent`?
<details>
<summary><b>Reveal Answer</b></summary>

- Parent POM providing default Java version, managed dependency versions (via `spring-boot-dependencies`), plugin configurations, and resource filtering — drastically simplifying your `pom.xml`.
</details>

#### Q51. How do you run a Spring Boot application using Maven?
<details>
<summary><b>Reveal Answer</b></summary>

- Directly from source: `mvn spring-boot:run`
- Or package & run the fat JAR: `mvn clean package` followed by `java -jar target/app.jar` *(standard for CI/CD pipelines: build once, deploy anywhere)*.
</details>

---

## Part B: Senior SWE Scenario-Based Production Questions (S1–S20)

#### S1. Your team needs to build a new real-time fund-transfer microservice. How would you set it up using Spring Boot?
<details>
<summary><b>Reveal Answer</b></summary>

- Use **Spring Initializr** with Java, Maven, and starters: `spring-boot-starter-web`, `spring-boot-starter-data-jpa`, `spring-boot-starter-security`, `spring-boot-starter-validation`.
- Structure packages cleanly: `controller`, `service`, `repository`, `model`, `config`.
- Place `@SpringBootApplication` main class in the root package to trigger auto-configuration and component scanning.
</details>

#### S2. The fund-transfer service needs `TransactionService` and `TransactionRepository`. How do you wire them using Spring DI?
<details>
<summary><b>Reveal Answer</b></summary>

- Annotate `TransactionService` with `@Service` and `TransactionRepository` with `@Repository`.
- Inject `TransactionRepository` into `TransactionService` via **constructor injection** (with `private final` field).
- Keeps `TransactionService` trivially unit-testable by passing a Mockito mock in tests.
</details>

#### S3. A developer used field injection everywhere. What risk does this create, and how do you fix it?
<details>
<summary><b>Reveal Answer</b></summary>

- **Risks:** Hides dependencies, prevents `final` immutability, makes unit testing require reflection/Spring context, and can mask circular dependencies until runtime.
- **Fix:** Refactor to **constructor injection** so dependencies are explicit, immutable, and fail fast at startup.
</details>

#### S4. During load testing, the `TransactionService` singleton shows race conditions. What could be wrong?
<details>
<summary><b>Reveal Answer</b></summary>

- **Root Cause:** Singleton beans are **not thread-safe** by default — mutable shared fields (counters, plain `HashMap`) get corrupted under concurrent HTTP threads.
- **Fix:** Make the bean **stateless**, move per-request data to method parameters/local variables, use thread-safe collections (`ConcurrentHashMap`), or use `prototype`/`request` scope if stateful.
</details>

#### S5. The service must support `dev`, `UAT`, and `prod` environments. How do you manage this in Spring Boot?
<details>
<summary><b>Reveal Answer</b></summary>

- Use **Spring Profiles**: `application-dev.yml`, `application-uat.yml`, `application-prod.yml` (each defining its DB URL, logging level, feature flags).
- Activate via `spring.profiles.active` environment variable or JVM argument (`-Dspring.profiles.active=prod`).
- In `prod`, secure Actuator endpoints and disable dev tools.
</details>

#### S6. A warehouse order API receives a request, reserves stock via inventory, then charges payment. How do you design this?
<details>
<summary><b>Reveal Answer</b></summary>

- `OrderController` (`@RestController`) -> handles HTTP mapping.
- `OrderService` (`@Service`) -> orchestrates inventory reservation + payment charge.
- `InventoryClient` & `PaymentClient` (beans) -> encapsulate external HTTP calls.
- Wire all dependencies via **constructor injection** for clarity and testability.
</details>

#### S7. `InventoryClient` and `PaymentClient` depend on each other, causing startup failure. How do you break the circular dependency?
<details>
<summary><b>Reveal Answer</b></summary>

- **Proper Fix:** Redesign for separation of concerns — keep both clients independent and let `OrderService` coordinate them (or decouple via events).
- **Short-Term Workaround:** `@Lazy` on one injection point or setter injection.
</details>

#### S8. The team accidentally added both Tomcat and Jetty starters. How does Spring Boot decide, and how do you force Jetty?
<details>
<summary><b>Reveal Answer</b></summary>

- Spring Boot checks classpath order and picks the first embedded server found (usually Tomcat).
- **Fix:** Explicitly add an `<exclusion>` for `spring-boot-starter-tomcat` inside `spring-boot-starter-web` and declare `spring-boot-starter-jetty`.
</details>

#### S9. You need to expose order health status to the operations team. What Spring Boot feature helps?
<details>
<summary><b>Reveal Answer</b></summary>

- Add `spring-boot-starter-actuator` to expose `/actuator/health` (and other production metrics).
- Secure sensitive Actuator endpoints with Spring Security, and implement a custom `HealthIndicator` to verify warehouse DB & payment gateway connectivity.
</details>

#### S10. The application fails to start with a "missing bean" error. How do you investigate?
<details>
<summary><b>Reveal Answer</b></summary>

1. Verify the class has a stereotype annotation (`@Component`, `@Service`, `@Repository`, `@Controller`).
2. Confirm its package is inside `@SpringBootApplication`'s component-scan root package.
3. Verify any 3rd-party class is declared with `@Bean` inside a `@Configuration` class.
4. Inspect loaded beans via `ApplicationContext.getBeanDefinitionNames()` or `/actuator/beans`.
</details>

#### S11. A banking build passes locally but fails in CI with dependency conflicts. How do you fix this with Maven?
<details>
<summary><b>Reveal Answer</b></summary>

- Run `mvn dependency:tree` to pinpoint conflicting transitive dependency versions.
- Pin the right version via `<dependencyManagement>` or strip the conflicting version via `<exclusions>`.
- Verify CI points to the exact same Nexus/Artifactory repository as local dev machines.
</details>

#### S12. CI needs to build a JAR once and deploy it to `dev`, `UAT`, and `prod`. How do you configure Maven?
<details>
<summary><b>Reveal Answer</b></summary>

- Run `mvn clean package` once to produce a single immutable JAR.
- Externalize environment configs into profile YAML files or OS environment variables — **never bake environment secrets/URLs into the JAR**. Promote the exact same artifact across environments.
</details>

#### S13. A developer pushed a commit that breaks the Maven build for everyone. Which Maven commands isolate the problem?
<details>
<summary><b>Reveal Answer</b></summary>

- `mvn clean install -X` (debug-mode logs for exact failure trace).
- `mvn dependency:tree` (spot new version conflicts).
- `mvn test` (isolate failing unit tests).
- Then revert or fix the POM/dependency conflict.
</details>

#### S14. During peak season, the order API must handle 10x normal traffic. Which Spring Boot settings matter?
<details>
<summary><b>Reveal Answer</b></summary>

- Tune embedded server thread pool (`server.tomcat.threads.max`, etc.) in `application.yml`.
- Tune DB connection pool (**HikariCP** `maximum-pool-size`) within safe DB limits.
- Add caching (**Redis** / **Caffeine**) and scale horizontally behind a load balancer.
- Monitor response time & error rates via **Actuator** metrics.
</details>

#### S15. The order API must switch from in-memory H2 (dev) to Oracle (prod) with zero code changes. How is this possible?
<details>
<summary><b>Reveal Answer</b></summary>

- Externalize datasource properties into `application.yml` using **Spring Profiles** (`dev` -> H2, `prod` -> Oracle URL/credentials/driver).
- Spring Boot Auto-Configuration detects the DB driver on the classpath and configures `DataSource`, while the same Spring Data JPA code runs unchanged against both databases.
</details>

#### S16. A new starter auto-configures a bean your team doesn't want. How do you disable it?
<details>
<summary><b>Reveal Answer</b></summary>

- Code: `@SpringBootApplication(exclude = {UnwantedAutoConfiguration.class})`
- Config: `spring.autoconfigure.exclude` in `application.yml`.
</details>

#### S17. You have `PaymentController`, `PaymentService`, and `PaymentRepository`. How do you annotate and wire them?
<details>
<summary><b>Reveal Answer</b></summary>

- `PaymentController` -> `@RestController` (injects `PaymentService` via constructor).
- `PaymentService` -> `@Service` (injects `PaymentRepository` via constructor).
- `PaymentRepository` -> `@Repository`.
</details>

#### S18. Two beans of type `NotificationSender` exist (email and SMS). How do you inject the right one?
<details>
<summary><b>Reveal Answer</b></summary>

- Use `@Qualifier("emailNotificationSender")` or `@Qualifier("smsNotificationSender")` at the injection point.
- Optionally mark one as `@Primary` to act as the default when no `@Qualifier` is specified.
</details>

#### S19. A bean must load exchange rates once at startup. Which lifecycle callback do you use?
<details>
<summary><b>Reveal Answer</b></summary>

- Annotate a method inside the singleton bean with **`@PostConstruct`** — Spring invokes it right after dependency injection completes and before the bean serves traffic.
</details>

#### S20. Your Spring Boot JAR is 200 MB due to unnecessary dependencies. What do you check?
<details>
<summary><b>Reveal Answer</b></summary>

- Run `mvn dependency:analyze` and `mvn dependency:tree` to spot unused direct deps and bloated transitive libraries.
- Remove unused dependencies, add `<exclusions>` for unneeded transitive JARs, and ensure test libraries (JUnit/Mockito) have `<scope>test</scope>`, not `compile`.
</details>
