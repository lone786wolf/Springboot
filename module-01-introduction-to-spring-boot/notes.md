---
title: "Module 01: Introduction to Spring Framework, Spring Boot & Maven"
course: "Spring Boot & Backend Engineering"
module: 1
role_lens: "Senior Software Engineer Faculty"
date: 2026-12-02
tags: [spring-framework, spring-boot, ioc, dependency-injection, beans, auto-configuration, maven, java, backend, interview-prep]
---

# Module 01 — Introduction to Spring Framework, Spring Boot & Maven

> **Sources:** Coding Shuttle Week 1 Slide Deck (`Introduction_To_Spring_Boot_Full_Week_Notes.pdf`) | Live Lecture Transcript (1.5–1.7 + Homework) | Module 1 Interview Question Bank (`interview_questions_introduction_to_springboot.pdf`)

---

## 1.1 Introduction to Spring Framework

### Evolution Timeline
- **Pre-2003 (Java EE / J2EE):** Heavyweight enterprise apps requiring manual wiring of servers, databases, and logging with massive boilerplate and rigid application servers.
- **2003 (Spring Framework):** Developed by **Rod Johnson** to simplify Java EE development via **IoC (Inversion of Control)** — acting like a *butler* that manages object lifecycles — initially configured via **XML**.
- **2014 (Spring Boot):** Built on top of Spring Framework to eliminate XML/manual boilerplate with **auto-configuration**, **starter dependencies**, and **embedded servers**.

### Core Philosophy
- **Dependency Injection Framework:** Makes Java applications **loosely coupled** *(components depend on abstractions, not hardcoded concrete implementations)*.
- **POJO-Based & Non-Invasive:** Lets you build enterprise apps from **POJOs** *(Plain Old Java Objects — regular Java classes with no forced framework inheritance)* and applies enterprise services (transactions, security, logging) non-invasively.
- **Lightweight:** Does not force heavy external application servers or proprietary base classes; microservices stay small and fast to start.

### Core Modules of Spring Framework
- **Core Container:** `Beans`, `Core`, `Context`, `SpEL` *(Spring Expression Language)* — foundation for IoC and DI.
- **AOP / Aspects / Instrumentation:** Aspect-Oriented Programming for **cross-cutting concerns** *(logging, security, transaction boundaries separated from business logic)*.
- **Data Access / Integration:** `JDBC`, `ORM` *(Hibernate/JPA)*, `OXM`, `JMS`, `Transactions`.
- **Web:** `Web`, `Servlet` *(Spring MVC)*, `Portlet`, `Struts` integration — REST APIs and web apps.
- **Test:** First-class unit and integration testing support (`JUnit`, `Mockito`, `Spring Test`).

### The IoC Container
- **Inversion of Control (IoC):** Design principle where the **framework** (not your code) controls object creation, wiring, and lifecycle.
  - Related patterns under IoC: **DI** *(Dependency Injection)*, **AOP** *(Aspect-Oriented Programming)*, **EDP** *(Event-Driven Programming)*.
- **How the Spring Container Works:**
  - Takes **Your Business Objects (POJOs)** + **Configuration Metadata** *(Annotations / XML / Env properties)* -> produces a **Fully Configured System Ready for Use**.
- **`ApplicationContext` vs `BeanFactory`:**
  - `BeanFactory`: Basic container; **lazy initialization**; minimal features.
  - `ApplicationContext`: Extends `BeanFactory` with **eager initialization** (for singletons), event propagation, AOP support, and internationalization. **Every modern Spring Boot app uses `ApplicationContext`.**

---

## 1.3 Spring Beans, Annotations, Lifecycle & Scopes

### What Is a Bean?
- **Spring Bean:** Any Java object **instantiated, assembled, configured, and managed** by the Spring IoC container.
- Instead of writing `Car obj = new Car();` manually throughout your codebase, Spring creates and wires the object for you.
- Beans form the backbone of every Spring application.

### Spring Annotations (XML -> Java-Based Config)
- **Traditional XML Configuration:** Verbose XML files defining beans, web.xml, and dispatchers.
- **Java-Based Configuration (Annotations):** Programmatic, type-safe bean management directly in Java code (similar to standard Java annotations like `@Override`).

### Two Ways to Define Beans
1. **Stereotype Annotations (Automatic via Component Scanning):**
   - `@Component`: Generic Spring-managed bean.
   - `@Service`: Marks business logic layer *(semantic clarity + future AOP hooks)*.
   - `@Repository`: Marks data-access/persistence layer **and enables automatic persistence exception translation** *(converts vendor-specific SQL exceptions to Spring's unchecked `DataAccessException`)*.
   - `@Controller` / `@RestController`: Marks web/REST controller layer.
2. **Explicit Bean Declaration (`@Configuration` + `@Bean`):**
   - Annotate a class with `@Configuration` and declare factory methods annotated with `@Bean`.
   - **Production Use Case:** Essential for **third-party library/SDK objects** whose source code you cannot edit to add `@Component`.

### Bean Lifecycle (5 Stages)
```mermaid
flowchart LR
    A["1. Bean Created<br/>(Factory / Constructor)"] --> B["2. Dependencies Injected<br/>(Constructor / Setter / Field)"]
    B --> C["3. Bean Initialized<br/>(@PostConstruct / InitializingBean)"]
    C --> D["4. Bean In Use<br/>(Serving App Requests)"]
    D --> E["5. Bean Destroyed<br/>(@PreDestroy / Context Shutdown)"]
```

### Bean Lifecycle Hooks
- **`@PostConstruct`:** Runs **immediately after** the bean is constructed AND all dependencies are injected — ideal for one-time startup tasks *(e.g., loading exchange rates or region codes into memory)*.
- **`@PreDestroy`:** Runs **just before** the container destroys the bean on shutdown — ideal for releasing resources *(closing connections, flushing buffers, cleanup)*.

### Scope of Beans

| Scope | Lifecycle & Instance Count | Production Use Case / Gotcha |
| :--- | :--- | :--- |
| **`singleton`** *(Default)* | **1 instance** per Spring IoC container. | Stateless services (`InterestCalculationService`, `CurrencyConverter`). **NOT thread-safe by default!** |
| **`prototype`** | **New instance** every time the bean is requested. | Stateful builders (`OrderBuilder`). Spring does **not** manage `@PreDestroy` for prototype beans. |
| **`request`** | **1 instance** per HTTP request *(web-aware context only)*. | Request-scoped tracing/context holders. |
| **`session`** | **1 instance** per HTTP session *(web-aware context only)*. | User session carts/preferences. |
| **`websocket`** | **1 instance** per WebSocket lifecycle *(web-aware context only)*. | Live bidirectional chat/ticker state. |

> **Senior SWE Production Trap — Singleton Thread Safety:**
> Singleton beans are **NOT automatically thread-safe**. If a singleton holds mutable shared state (e.g., a counter or plain `HashMap`), concurrent HTTP threads will cause **race conditions**. Always keep singletons **stateless**, pass request data via method parameters, or use thread-safe structures (`ConcurrentHashMap`, `AtomicInteger`).

---

## 1.4 Dependency Injection (DI)

### Core Concept & Bakery Analogy
- **Dependency Injection (DI):** A design pattern implementing IoC where an object **receives its dependencies from outside** (injected by Spring) instead of instantiating them with `new`.
- **Alice & Bob Bakery Analogy:** Alice runs a bakery (`CakeBaker`) that needs `Frosting` and `Syrup`. Instead of Alice manufacturing frosting and syrup herself, Bob (Spring IoC) supplies the required flavor (`Chocolate` or `Strawberry`) from outside.

### Benefits of DI
- **Loose Coupling:** Components depend on interfaces/abstractions, not concrete classes.
- **Flexible Configuration:** Swap implementations externally (e.g., `DevDB` vs `ProdDB`, H2 vs Oracle) without touching business logic.
- **Improved Testability:** Easily pass **Mockito mocks** in unit tests without spinning up real databases or external APIs.

### Types of Dependency Injection
1. **Constructor Injection (Recommended Standard):**
   - Dependencies passed through the class constructor.
   - **Why Senior Engineers Prefer It:**
     - Makes dependencies **explicit** and **mandatory**.
     - Supports **`final` (immutable)** fields.
     - Easy to unit-test with plain `new MyService(mockRepo)` (no reflection needed).
     - **Fails fast at startup** if a dependency is missing or if a **circular dependency** exists.
   - *Note:* Since Spring 4.3, `@Autowired` is optional when a class has a single constructor.
2. **Field Injection (`@Autowired` directly on fields):**
   - Short syntax, **but discouraged in production**: hides dependencies, prevents `final` fields, complicates unit testing (requires reflection/Spring context), and masks circular dependencies until runtime.
3. **Setter Injection:**
   - Dependencies passed via setter methods — useful only for genuinely **optional** dependencies.

### Resolving Multiple Bean Candidates & Circular Dependencies
- **`@Autowired`:** Injects matching bean **by type** automatically.
- **Conflict Resolution (when 2+ beans implement the same interface, e.g., `EmailNotificationSender` & `SmsNotificationSender`):**
  - **`@Primary`:** Placed on a bean class to mark it as the **default choice**.
  - **`@Qualifier("beanName")`:** Placed at the **injection point** to explicitly pick a specific bean by name (overrides `@Primary`).
- **Circular Dependency (`Bean A -> Bean B -> Bean A`):**
  - Causes startup failure with constructor injection.
  - **Best Fix:** Redesign architecture for proper separation of concerns (e.g., extract a third coordinator service or use Spring Events).
  - **Short-Term Workarounds:** `@Lazy` on one injection point, or setter injection.

---

## 1.5 Spring Boot vs Spring Framework

> **One-Line Interview Formula:**
> `Spring Boot = Spring Framework + Auto-Configuration + Opinionated Conventions + Starter Tooling + Embedded Server`
> *(Spring gives you the engine; Spring Boot gives you a ready-to-drive car. Spring Boot does **not** replace Spring — it sits on top of it.)*

### Side-by-Side Comparison

| Dimension | Spring Framework | Spring Boot |
| :--- | :--- | :--- |
| **Core Purpose** | Powerful IoC/DI & modular enterprise Java framework. | Opinionated tool to **bootstrap Spring apps with near-zero config**. |
| **Setup & Configuration** | Manual XML (`web.xml`, `DispatcherServlet`, bean XML) or verbose Java config. | **Auto-Configuration** + **Sensible Defaults** (`application.properties` / `.yml`). |
| **Dependencies** | Add each module manually (`spring-core`, `spring-webmvc`, Jackson, Hibernate) & resolve version conflicts yourself. | **Starter Bundles** (`spring-boot-starter-web`, `spring-boot-starter-data-jpa`) with pre-aligned versions. |
| **Server & Packaging** | External server (Tomcat/Jetty) configured manually; packaged as **WAR** *(Web Archive)*. | **Embedded Server** (Tomcat default; Jetty/Undertow supported); packaged as executable **JAR** *(Java Archive)*. |
| **Production Readiness** | Health checks, metrics, and monitoring built manually. | **Spring Boot Actuator** (`/actuator/health`, `/actuator/metrics`, `/actuator/beans`) out of the box. |
| **Typical Use Case** | Legacy apps, custom WAR deployments to external app servers, granular manual control. | **90%+ of modern microservices and REST APIs** requiring rapid development. |

### Sensible Defaults & Externalized Configuration
- Adding `spring-boot-starter-web` automatically boots an embedded **Tomcat** server on default port **`8080`**.
- Override any default cleanly in `src/main/resources/application.properties` (or `application.yml`) without touching Java code:
  ```properties
  server.port=9000
  ```
- Search *"Spring Boot Common Application Properties"* in official docs for all tunable server/thread-pool (`max-threads`, `accept-count`, `min-spare`), database, and logging defaults.

### What's Inside `spring-boot-starter-web`?
- Pulling just **one** starter dependency brings in a curated transitive dependency tree:
  - `spring-boot-starter` -> `spring-boot`, `spring-boot-autoconfigure`, `spring-core`, **logging**, **Jakarta Annotations API**.
  - `spring-boot-starter-json` -> **Jackson** (JSON serialization/deserialization).
  - `spring-boot-starter-tomcat` -> Embedded **Apache Tomcat** server.
  - `spring-web` & `spring-webmvc` -> `spring-aop`, `spring-beans`, `spring-context`, `spring-expression`.

---

## 1.6 Auto-Configuration & Spring Boot Internal Flow

### Role of `pom.xml` & Parent POM
- **`pom.xml`** *(Project Object Model)*: Declarative XML file specifying project metadata, Java version, dependencies, plugins, and parent POM.
- **`spring-boot-starter-parent`:** Parent POM that provides:
  - Default Java version & compiler/plugin configurations (including Spring Boot Maven plugin).
  - Inherits **`spring-boot-dependencies`**, which defines a massive `<dependencyManagement>` Bill of Materials (BOM) of compatible 3rd-party library versions (ActiveMQ, Flyway, Jackson, Hibernate, etc.) so **you omit `<version>` tags** in your `pom.xml`.
- **Classpath Loading:** On first build, Maven downloads dependencies from **Maven Central** (requires internet once) into your local cache (`~/.m2/repository`) and adds them to the project's **classpath** (*External Libraries*).

### What Is Auto-Configuration?
- **Definition:** Mechanism that automatically configures Spring beans based on **dependencies present on the classpath** and **application-specific properties**, letting developers focus on business logic.
- **Core Truth:** Spring Boot is *not magic* — it is simply a collection of normal `@Configuration` classes bundled in `org.springframework.boot:spring-boot-autoconfigure` JAR that create `@Bean`s **only when specific `@Conditional` checks pass**.

### How Auto-Configuration Works (3-Step Pipeline)
1. **Classpath Scanning:** Scans the classpath to detect which libraries/classes exist (e.g., `spring-boot-starter-data-jpa`, `Redis`, `Tomcat`).
2. **Auto-Configuration Classes:** Reads `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` *(older Boot 2.x used `META-INF/spring.factories`)* inside `spring-boot-autoconfigure.jar` to discover all candidate auto-configuration classes.
3. **Conditional Beans Evaluation:** Evaluates `@Conditional*` annotations on each class/method before registering any bean in `ApplicationContext`.

### Core Features of Auto-Configuration
1. **17 Auto-Registered Property Sources (Precedence Order):**
   - Spring Boot automatically loads externalized config from up to 17 sources (command-line args, OS environment variables, `application.properties`/`.yml`, `@PropertySource`, random values, etc.).
   - **Override Rule:** Higher-priority sources override lower ones — e.g., **OS environment variables override `application.properties`**.
2. **`AutoConfiguration.imports` Registry:**
   - Single manifest inside `spring-boot-autoconfigure.jar` listing all candidate configurations (JPA, MongoDB, Redis, Neo4j, WebMVC, etc.). Unused technologies (like MongoDB if not in `pom.xml`) are skipped automatically.
3. **Enhanced `@Conditional` Annotations:**
   - `@ConditionalOnClass(DataSource.class)` — true only if the class exists on the classpath.
   - `@ConditionalOnBean(DataSource.class)` — true only if that bean already exists in the context.
   - `@ConditionalOnMissingBean` — true only if the user has **not** defined their own custom bean *(lets user config override Boot defaults safely!)*.
   - `@ConditionalOnProperty(name = "deploy.env", havingValue = "development")` — true only if the property matches (e.g., toggling `DevDB` vs `ProdDB`).
4. **Disabling Unwanted Auto-Configuration:**
   - Code: `@SpringBootApplication(exclude = {DataSourceAutoConfiguration.class})`
   - Config: `spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration`

### Anatomy of `@SpringBootApplication`
Every Spring Boot app has **one** main class annotated with `@SpringBootApplication`, which is a meta-annotation combining **3 critical annotations**:
1. **`@SpringBootConfiguration`** *(specialized `@Configuration`)* — Marks the class as a source of `@Bean` definitions.
2. **`@EnableAutoConfiguration`** — Activates classpath-driven auto-configuration via `AutoConfiguration.imports`.
3. **`@ComponentScan`** — Scans the current package **and all sub-packages** for `@Component`, `@Service`, `@Repository`, and `@Controller` classes.
   - *Interview Trap:* Always place the main class in the **root package** (e.g., `com.company.app`); classes in sibling/parent packages won't be scanned by default!

### Spring Boot Internal Flow — What Happens When You Click "Run"?
```mermaid
flowchart TD
    S1["1. JVM starts main() & calls SpringApplication.run(App.class, args)"]
    S2["2. Detects @SpringBootApplication<br/>(@SpringBootConfiguration + @EnableAutoConfiguration + @ComponentScan)"]
    S3["3. Creates SpringApplication object & prints Banner;<br/>Prepares ConfigurableEnvironment (loads 17 PropertySources)"]
    S4["4. Creates ApplicationContext (IoC Container)<br/>& registers Listeners / Initializers"]
    S5["5. Component Scanning + Auto-Configuration<br/>(Scans user beans & evaluates AutoConfiguration.imports conditionals)"]
    S6["6. Refreshes ApplicationContext<br/>(Instantiates Beans, Autowires DI, runs @PostConstruct callbacks)"]
    S7["7. Starts Embedded Web Server (Tomcat/Jetty/Undertow)<br/>& executes CommandLineRunner / ApplicationRunner beans"]
    S8["8. Application Ready — Listening for incoming HTTP requests"]
    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8
```

> **Key Distinction for Interviews:**
> - **Context Creation:** Registers bean definitions, environment, and listeners.
> - **Context Refresh (`refresh()`):** Actually **instantiates** singleton beans, **autowires** dependencies, invokes **`@PostConstruct`**, and boots the embedded web server.

---

## 1.7 Maven — Build & Dependency Management

### What Is Maven?
- **Maven** is a **build automation** and **project/dependency management** tool for Java projects *(not limited to Spring Boot)*.
- **Maven as the Chef Analogy:**
  - **Chef** = `Maven` *(orchestrator)*
  - **Recipe** = `pom.xml` *(declarative instructions, metadata, versions, plugins)*
  - **Ingredients** = Dependencies pulled from **Maven Central** (or private **Nexus / Artifactory**)
  - **Cooked Dish** = Deployable `.jar` (or `.war`) artifact in `target/`

### Maven Default Build Lifecycle
Phases execute **sequentially** — running any phase automatically runs all preceding phases:
```
validate -> compile -> test -> package -> integration-test -> verify -> install -> deploy
```
*(Separate lifecycle: `clean` deletes the `target/` directory from previous builds.)*

### Essential Maven Commands
*(Use `./mvnw` — Maven Wrapper — when Maven isn't globally installed on your machine.)*

| Command | What It Does |
| :--- | :--- |
| `mvn clean` | Deletes the `target/` directory (removes old compiled classes & JARs). |
| `mvn validate` | Validates project structure and `pom.xml` correctness. |
| `mvn compile` | Compiles all `.java` source files into bytecode under `target/classes/`. |
| `mvn test` | Runs unit tests (JUnit/Mockito) without packaging. |
| `mvn package` | Compiles, tests, and bundles the app into a distributable `.jar` / `.war` in `target/`. |
| `mvn install` | Packages and copies the artifact into your **local repo** (`~/.m2/repository`) for other local projects to reuse. |
| `mvn deploy` | Copies the final artifact to a **remote repository** (Maven Central, Nexus, or Artifactory) for team sharing. |
| `mvn spring-boot:run` | Runs the Spring Boot app directly from source without manually building a JAR. |
| `mvn spring-boot:build-image` | Builds an OCI/Docker container image using the Spring Boot Maven plugin. |
| `mvn dependency:tree` | Inspects the full transitive dependency graph to debug version conflicts. |
| `mvn dependency:analyze` | Finds unused direct dependencies or oversized transitive libraries. |
| `mvn clean install -X` | Runs a fresh build in **debug mode (`-X`)** to diagnose CI failures. |

### Running a Packaged Spring Boot JAR Anywhere
```bash
./mvnw clean package
java -jar target/introduction-to-springboot-0.0.2-SNAPSHOT.jar
```
- **Semantic Versioning (`MAJOR.MINOR.PATCH`):** e.g., `1.0.2` -> `1` = breaking/major changes, `0` = backward-compatible minor features, `2` = bug-fix patches.
- **Common Run Error:** *"Port 9000 already in use"* -> Stop the previously running IDE instance before launching via `java -jar`.

### Dependency Scopes & Exclusions (Production Must-Knows)
- **`compile` scope (Default):** Included during compilation, runtime, and inside the final production JAR (e.g., `spring-boot-starter-web`).
- **`test` scope:** Available **only** during testing (e.g., `JUnit`, `Mockito`); excluded from the final production JAR.
- **`<exclusions>`:** Strips a conflicting or unwanted transitive dependency (e.g., excluding `spring-boot-starter-tomcat` to swap in `spring-boot-starter-jetty`, or excluding an old Jackson version).

---

## 1.8 Week 1 Homework & Reference Solution

### Homework Prompts
1. **Annotations Inventory:** List every annotation learned in Week 1 and its purpose *(see `quick-revision.md` Master Annotation Table)*.
2. **When Is Spring Framework Useful Over Node.js?**
   - CPU-intensive workloads (multi-threaded JVM vs Node's single-threaded event loop).
   - Large enterprise / banking / fintech systems needing strict static typing, mature ACID transaction management (`@Transactional`), Spring Security, and long-term maintainability.
   - Heavy relational database / ERP integrations (JPA/Hibernate, JDBC, batch processing).
3. **When Is Spring Boot Useful Over Plain Spring Framework?**
   - Microservices and cloud-native REST APIs needing rapid time-to-market.
   - Containerized/Docker deployments (executable fat JAR + embedded Tomcat/Jetty).
   - Built-in observability (Spring Boot Actuator health checks & metrics) and zero-XML configuration.

### 4. Hands-On Project: *Alice and Her Bakery* (Dependency Injection)

**Problem Statement:**
- Create two interfaces: `Frosting` (`getFrostingType()`) and `Syrup` (`getSyrupType()`).
- Create 4 implementations: `ChocolateFrosting`, `StrawberryFrosting`, `ChocolateSyrup`, `StrawberrySyrup`.
- Create `CakeBaker` depending on `Frosting` and `Syrup` with `bakeCake()`.
- Inject dependencies using Spring DI and invoke `bakeCake()`.

**Clean Senior-SWE Implementation (Constructor Injection + `@Primary` / `@ConditionalOnProperty`):**

```java
// 1. Interfaces
public interface Frosting {
    String getFrostingType();
}

public interface Syrup {
    String getSyrupType();
}

// 2. Implementations (4 Beans — toggle via @Primary or @ConditionalOnProperty)
@Component
@Primary
public class ChocolateFrosting implements Frosting {
    @Override
    public String getFrostingType() { return "Chocolate Frosting"; }
}

@Component
public class StrawberryFrosting implements Frosting {
    @Override
    public String getFrostingType() { return "Strawberry Frosting"; }
}

@Component
@Primary
public class ChocolateSyrup implements Syrup {
    @Override
    public String getSyrupType() { return "Chocolate Syrup"; }
}

@Component
public class StrawberrySyrup implements Syrup {
    @Override
    public String getSyrupType() { return "Strawberry Syrup"; }
}

// 3. Dependent Bean using Constructor Injection
@Component
public class CakeBaker {
    private final Frosting frosting;
    private final Syrup syrup;

    public CakeBaker(Frosting frosting, Syrup syrup) {
        this.frosting = frosting;
        this.syrup = syrup;
    }

    public void bakeCake() {
        System.out.println("Baking cake with " + frosting.getFrostingType()
                + " and " + syrup.getSyrupType());
    }
}

// 4. Main Class executing bakeCake() via CommandLineRunner
@SpringBootApplication
public class BakeryApplication implements CommandLineRunner {
    private final CakeBaker cakeBaker;

    public BakeryApplication(CakeBaker cakeBaker) {
        this.cakeBaker = cakeBaker;
    }

    public static void main(String[] args) {
        SpringApplication.run(BakeryApplication.class, args);
    }

    @Override
    public void run(String... args) {
        cakeBaker.bakeCake();
    }
}
```
> **Pro Tip:** Instead of `@Primary`, you can also use `@Qualifier("strawberryFrosting")` in `CakeBaker`'s constructor, or `@ConditionalOnProperty(name = "bakery.flavor", havingValue = "chocolate")` so switching flavors only requires changing `application.properties`!
