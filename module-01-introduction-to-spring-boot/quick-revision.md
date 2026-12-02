---
title: "Module 01: 5-Minute Quick Revision Cheat Sheet"
course: "Spring Boot & Backend Engineering"
module: 1
role_lens: "Senior Software Engineer Faculty"
date: 2026-12-02
tags: [quick-revision, cheat-sheet, spring-boot, maven, annotations, interview-prep]
---

# Module 01 — 5-Minute Quick Revision Sheet

## 1. Core Mental Models (1-Liners)

- **Spring Framework (2003, Rod Johnson):** Lightweight POJO-based IoC/DI framework for loosely coupled enterprise Java apps.
- **Spring Boot (2014):** `Spring Framework + Auto-Configuration + Starter Dependencies + Embedded Server + Actuator` *(Engine vs Ready-to-Drive Car)*.
- **IoC vs DI:** **IoC** is the *principle* (framework controls object creation/flow); **DI** is the *mechanism* (injecting dependencies from outside).
- **Spring Bean:** Any Java object instantiated, wired, and lifecycle-managed by the Spring IoC Container (`ApplicationContext`).
- **Auto-Configuration:** Not magic — normal `@Configuration` classes in `spring-boot-autoconfigure.jar` (`AutoConfiguration.imports`) that create `@Bean`s only when `@Conditional*` checks pass.
- **Maven as the Chef:** `Maven` (Chef) reads `pom.xml` (Recipe), pulls dependencies from Maven Central (Ingredients), and cooks a runnable `.jar` (Dish).

---

## 2. High-Yield Comparison Matrices

### Spring Framework vs Spring Boot
| Feature | Spring Framework | Spring Boot |
| :--- | :--- | :--- |
| Config | Manual XML / verbose Java config | Auto-Configuration + sensible defaults |
| Dependencies | Manual module-by-module + version alignment | Curated `spring-boot-starter-*` bundles |
| Server | External Tomcat/Jetty (WAR) | Embedded Tomcat default; Jetty/Undertow (JAR) |
| Monitoring | Manual setup | Built-in **Actuator** (`/actuator/health`, `/beans`) |
| Best For | Legacy apps, custom WAR setups | 90%+ modern REST APIs & microservices |

### `@Component` vs `@Bean`
| Aspect | `@Component` (and `@Service`, `@Repository`, `@Controller`) | `@Bean` |
| :--- | :--- | :--- |
| Applied To | **Class** level | **Method** level inside `@Configuration` |
| Discovery | Automatic via `@ComponentScan` | Explicit programmatic factory method |
| Best For | Your own application classes | **3rd-party SDK / library classes** you can't edit |

### `BeanFactory` vs `ApplicationContext`
| Feature | `BeanFactory` | `ApplicationContext` |
| :--- | :--- | :--- |
| Initialization | Lazy (on first request) | **Eager** (singletons created at startup) |
| Extras | Minimal container | Events, AOP, i18n, Boot standard |

### Constructor vs Field vs Setter Injection
| Type | Production Verdict | Why |
| :--- | :--- | :--- |
| **Constructor** | **ALWAYS PREFER** | Explicit, `final` immutable fields, easy JUnit/Mockito testing, fails fast on missing/circular beans. |
| **Field (`@Autowired`)** | Avoid in prod | Hides dependencies, needs reflection for tests, masks circular dependencies. |
| **Setter** | Optional deps only | Mutable; useful only when dependency isn't required at construction. |

---

## 3. Master Annotation Cheat Sheet (Week 1)

| Annotation | Purpose / Layer | Key Interview Trap |
| :--- | :--- | :--- |
| `@SpringBootApplication` | Combines `@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan`. | Place in **root package** so sub-packages are scanned. |
| `@Component` | Generic Spring-managed bean. | Base stereotype for `@Service`, `@Repository`, `@Controller`. |
| `@Service` | Business logic layer bean. | Semantic marker + clean layer separation. |
| `@Repository` | Data access / DAO layer bean. | Enables **automatic SQL -> `DataAccessException` translation**. |
| `@Controller` / `@RestController` | Web / REST endpoint controller. | `@RestController` = `@Controller` + `@ResponseBody`. |
| `@Configuration` + `@Bean` | Explicit bean factory class & method. | Use for **3rd-party classes** outside your codebase. |
| `@Autowired` | Auto-injects matching bean **by type**. | Optional on a single constructor (Spring 4.3+). |
| `@Primary` | Default bean when multiple candidates match type. | Overridden by `@Qualifier` at injection point. |
| `@Qualifier("name")` | Picks exact bean by name at injection point. | Solves `NoUniqueBeanDefinitionException`. |
| `@Scope("prototype")` | Changes bean scope from default `singleton`. | Singletons are **NOT thread-safe** if stateful! |
| `@PostConstruct` | Runs right after construction + DI injection. | Ideal for one-time cache/rate loading on startup. |
| `@PreDestroy` | Runs right before container destroys bean. | Not invoked by Spring for `prototype` beans. |
| `@Lazy` | Delays bean initialization until first use. | Short-term workaround for circular dependencies. |
| `@ConditionalOnClass` | Loads bean only if class is on classpath. | Core engine behind Spring Boot Auto-Configuration. |
| `@ConditionalOnBean` | Loads bean only if specified bean exists. | Used inside auto-configuration classes. |
| `@ConditionalOnMissingBean` | Loads bean only if user hasn't defined one. | Lets your custom `@Bean` override Boot defaults. |
| `@ConditionalOnProperty` | Loads bean only if property matches value. | Great for `dev` vs `prod` bean switching. |

---

## 4. Three Internal Flows to Recall Cold

### A. Bean Lifecycle (5 Steps)
`Bean Created` -> `Dependencies Injected` -> `Bean Initialized (@PostConstruct)` -> `Bean In Use` -> `Bean Destroyed (@PreDestroy)`

### B. Auto-Configuration (3 Steps)
1. **Classpath Scanning** (detects JARs like JPA, Web, Redis)
2. **Reads `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`** (in `spring-boot-autoconfigure.jar`)
3. **Evaluates `@Conditional*` checks** + loads **17 externalized PropertySources** *(OS Env Vars override `application.properties`)*

### C. `SpringApplication.run()` Startup Flow (7 Steps)
1. `main()` invokes `SpringApplication.run()` & detects `@SpringBootApplication`.
2. Creates `SpringApplication`, prints banner, prepares `ConfigurableEnvironment` (17 property sources).
3. Creates `ApplicationContext` & registers listeners/initializers.
4. Runs **Component Scan** + **Auto-Configuration** (registers bean definitions).
5. **Refreshes Context** — instantiates beans, autowires DI, runs `@PostConstruct`.
6. Boots **Embedded Web Server** (default Tomcat on port `8080`, override via `server.port`).
7. Executes `CommandLineRunner` / `ApplicationRunner` -> **Application Ready** to serve HTTP traffic.

---

## 5. Maven Quick CLI Reference

**Default Lifecycle:** `validate` -> `compile` -> `test` -> `package` -> `verify` -> `install` -> `deploy`

| Command | Action |
| :--- | :--- |
| `./mvnw clean` | Deletes `target/` folder |
| `./mvnw compile` | Compiles Java code to `target/classes` |
| `./mvnw test` | Runs JUnit/Mockito tests |
| `./mvnw package` | Builds runnable `.jar` / `.war` in `target/` |
| `./mvnw install` | Installs artifact to local `~/.m2/repository` |
| `./mvnw deploy` | Pushes artifact to remote repo (Nexus/Artifactory/Central) |
| `./mvnw spring-boot:run` | Runs app directly from source |
| `./mvnw spring-boot:build-image` | Builds Docker/OCI image |
| `mvn dependency:tree` | Debugs transitive dependency version conflicts |
| `mvn dependency:analyze` | Finds unused/oversized dependencies |
| `mvn clean install -X` | Debug-mode build for CI troubleshooting |
| `java -jar target/app.jar` | Runs packaged Spring Boot fat JAR anywhere |

---

## 6. Top 5 Production & Interview Traps

1. **Singleton Thread Safety:** Default `singleton` beans are shared across all HTTP threads — never store mutable request state in fields; keep beans stateless or use `ConcurrentHashMap`.
2. **Switching Tomcat -> Jetty:** Exclude `spring-boot-starter-tomcat` inside `spring-boot-starter-web` and add `spring-boot-starter-jetty` explicitly.
3. **Disabling Unwanted Auto-Config:** Use `@SpringBootApplication(exclude = {XAutoConfiguration.class})` or `spring.autoconfigure.exclude` in `application.yml`.
4. **Build Once, Deploy Everywhere:** Run `mvn clean package` once to produce a single JAR; externalize `dev`/`uat`/`prod` config via Spring Profiles (`application-prod.yml` + `spring.profiles.active`) or env vars.
5. **Viewing All Loaded Beans:** Call `applicationContext.getBeanDefinitionNames()` or check Actuator's `/actuator/beans` endpoint.
