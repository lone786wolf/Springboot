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
