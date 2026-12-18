# CLAUDE.md

## Project

SpringBoot microservice implementing a Cashback Rewards solution.

## Build & Run

Uses the Maven wrapper; Java 25 required (see `pom.xml` `<java.version>`).

```bash
./mvnw spring-boot:run           # run the app
./mvnw test                      # run all tests
./mvnw -Dtest=ClassName test     # run a single test class
./mvnw -Dtest=ClassName#method test   # run a single test method
./mvnw clean package             # build the jar
```

Stack: `spring-boot-starter-web`, `spring-boot-starter-data-jpa`, `spring-boot-starter-validation`, H2 (runtime). No explicit datasource config — Spring Boot auto-configures an in-memory H2 via `application.yaml`.

## Coding Conventions

### Money
BigDecimal for ALL monetary values. NEVER float, double, or int.
Always explicit RoundingMode. Cashback: RoundingMode.DOWN, scale 2.
BigDecimal.valueOf() or new BigDecimal("...") — NEVER new BigDecimal(double).

### Java 25
Records for value objects, sealed interfaces, pattern matching.
No Lombok — records replace it.

### REST & Spring
Constructor injection only (no field @Autowired).
@Valid on request bodies. 201 create, 200 query, 400 validation, 404 not found.
Domain exceptions for business rule violations. Map to HTTP in controller only.
Never swallow exceptions or leak infrastructure details.

## Project Structure

domain/ — business logic, models, ports. No Spring imports.
application/ — use-case orchestration.
adapter/in/web/ — REST controllers (Spring MVC).
adapter/out/persistence/ — JPA repositories and entities.

NEVER import adapter classes from domain.

## Development Process - ATDD + TDD

Outer loop (ATDD):
1. Pick next acceptance criterion from the example map
2. Write one acceptance test (@SpringBootTest)
3. Inner TDD loop until the acceptance test passes
4. Move to the next AC. NEVER skip ahead

Inner loop (TDD)
1. Write ONE failing test (RED)
2. Minimum code to pass (GREEN)
3. Refactor on green (REFACTOR)
4. Run ALL test, then next test

NEVER write multiple tests before implementing.
NEVER modify a failing test. Fix the production code.

## Testing Standards

- Acceptance tests live in : .../acceptance/ - @SpringBootTest + MockMvc.
- Acceptance tests: @SpringBootTest + MockMvc.
- Domain tests: .../domain/ - plain JUnit + AssertJ, NO Spring.
- Repository tests: .../adapter/out/persistence/ = @DataJpaTest.
- Web testsL @WebMvcTest.
- For money: isEqualByComparingTo("1.60").
- Inline test data per test. No shared fixtures.

## Architecture: Hexagonal (Ports & Adapters)
- Domain 
  - domain/ - Pure Java. NO Spring, NO framework dependencies.
  - model/ - entities and value objects.
  - service/ - business rules.
- Application
  - application/ - port/in/ and port/out/ interfaces.
  - @Service orchestration only - no business logic here.
- Adapters
  - adapter/in/web/ - @RestController, DTOs only.
  - adapter/out/persistence/ - JPA repos and entities (NOT in domain) 

Domain NEVER imports org.springframework or jakarta.persistence.
Controllers NEVER contain business logic.
Dependencies flow inward: adapter → application → domain.

## AI Code Generation Risks

Worthless tests: Watch for tautological assertions,
assertNotNull() instead of value checks,
tests that duplicate implementation logic.

NEVER modify a test to make it pass. Fix the production code.
No @Disabled, no loosened assertions, no swallowed exceptions.

Outdated patterns: jakarta.* not javax.* . JUnit 5 only.
Verbose Java: records over POJO's, pattern matching over if/else.
Over-engineering: no interfaces with one impl (except hex ports).
Complex workarounds: if a fix feels complex, stop and ask.

