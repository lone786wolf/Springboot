# Module 01: Introduction to Spring Framework, Spring Boot & Maven

## Files in This Module

- **[notes.md](notes.md)** — Complete Senior SWE Faculty notes merging Week 1 slides, live class transcript, code examples, production traps, and Week 1 Homework (*Alice and her Bakery*).
- **[quick-revision.md](quick-revision.md)** — 5-minute cheat sheet (comparison matrices, master annotation table, Maven CLI reference, internal startup flows, and interview traps).
- **[active-recall-qa.md](active-recall-qa.md)** — 71 collapsible active-recall flashcards (`Q1`–`Q51` Conceptual Interview Questions + `S1`–`S20` Production Scenario Questions).

## Core Learning Outcomes

- Differentiate **Spring Framework** (core IoC/DI engine) from **Spring Boot** (opinionated rapid-bootstrapping layer).
- Explain **Spring Beans**, scopes (`singleton` thread-safety trap!), lifecycle hooks (`@PostConstruct` / `@PreDestroy`), and **Dependency Injection** (why constructor injection wins in production).
- Trace **Auto-Configuration** (`AutoConfiguration.imports` + `@Conditional*`) and the full **`SpringApplication.run()`** internal execution flow.
- Use **Maven** (`pom.xml`, `spring-boot-starter-parent`, lifecycle phases, `./mvnw` commands) to build, test, package, and troubleshoot Spring Boot JARs.
