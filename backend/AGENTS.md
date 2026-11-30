# Backend

Quarkus backend for **dewcription**.
Frontend is out of scope.

## General & Project Rules
- **KISS & YAGNI:** Implement the simplest solution that works; ask before adding abstractions or optional features.
- **Dependencies:** Prefer Java SE -> MicroProfile -> Jakarta EE -> Quarkus extensions. Third-party libraries are a last resort. **Always ask before modifying `pom.xml`.**
- **Observability:** Use OpenTelemetry (OTEL) for traces, metrics, and logs.
- **Logging:** Use `java.lang.System.Logger` named `LOGGER` (`static final`). Never use `System.out` or `java.util.logging.Logger`.

## Architecture: BCE (Boundary-Control-Entity)
- **Package layout:** `io.ncopsupport.[project].[bc].[boundary|control|entity]`. Reserve the top-level package for trivial plumbing.
- **Business Components (BC):** Own one domain responsibility or named shared concern. Control-only BCs are valid when no external facade is needed. BCs may depend on each other bidirectionally (including entity-to-entity) when cohesive.
- **Downward dependencies only:** `boundary -> control -> entity`. `control` never imports `boundary`; `entity` never imports `control` or `boundary`.
- **Package doc:** Every BC has a `package-info.java` using Markdown JavaDoc (`///`) stating its responsibility and design decisions (never its contents or BCE theory).

### Boundary Layer
- Coarse-grained external entry points: JAX-RS resources (plural names, e.g., `ConversationsResource`) and health checks.
- Delegate all business logic to `control`; keep boundaries thin.
- Declare `@Consumes` and `@Produces` at class level (override per method only when needed).
- Declare `@Transactional` only at class level on boundaries (or via `@Boundary` stereotype), never on individual methods or controls. Use `@ApplicationScoped` if no stereotype exists.
- **DTOs & Wire Contracts:** Never copy entities into 1:1 mirror DTOs—pass entities directly across layers/BCs. Introduce a separate boundary record only when the wire shape differs:
  - Simple single-endpoint request/response records: nest as `public record` inside the Resource.
  - Complex/polymorphic contracts (e.g., SSE sealed event hierarchies): top-level in `boundary`.
  - Never place transient HTTP DTOs in `entity`.
- **Exceptions:** Throw explicit `WebApplicationException` subclasses (`BadRequestException`, `NotFoundException`, or custom subclasses) rather than building `Response` objects inline for errors.

### Control Layer
- Stateless CDI beans (`@ApplicationScoped`) containing procedural business logic.
- Callable by their own boundary and directly by other BCs.
- **Outbound integrations:** `@RegisterRestClient` interfaces (reuse existing `configKey`) and messaging producers live in `control` and are injected into controls, never into boundaries. Controls map remote payloads to entities.

### Entity Layer
- Rich domain objects holding state and behavior on that state (never anemic data holders).
- Carry explicit references (ID or association) matching the database schema.
- Model finite domain values as `enum` (e.g., `ChatMessageRole`, `FeedbackRating`).

## Quarkus & MicroProfile Conventions
- **Concurrency:** Write blocking, synchronous code on virtual threads (`@RunOnVirtualThread`). Never introduce reactive APIs (`Uni`, `CompletionStage`)
  - **exception:** Mutiny `Multi` is permitted strictly for SSE / Langchain4j token streaming (do not combine @RunOnVirtualThread with Multi without @Blocking, or keep the SSE boundary method non-blocking)
- **CDI:** Use package-private field injection (`@Inject`), never constructor injection.
- **Validation:** Prefer explicit Java guard clauses throwing `BadRequestException` over `quarkus-hibernate-validator` (Bean Validation annotations) — keeps `pom.xml` lean and error messages explicit. Use `@Schema(required = true)` purely for OpenAPI documentation.
- **Serialization:** Use Quarkus's default Jackson serialization with OpenAPI `@Schema` annotations on boundary contracts.

## Java 25 Style
- Target Java 25 GA (no `--enable-preview`). Use module imports (`import module ...;`), `var` when obvious, `switch` expressions, pattern matching, `record`, `sealed` hierarchies, and text blocks (`"""`).
- **Visibility:** Prefer package-private (default) for fields and helper methods so same-package unit tests can access them directly. Reserve `private` for sensitive state/invariants. Do not use `final` on fields, parameters, or locals (except `static final` constants).
- **Interfaces:** Only create interfaces for multiple implementations, strategy patterns, or CDI/REST clients. Prefer composition over inheritance.
- **Naming:** Name after responsibility, never technical terms (`util`, `common`, `dto`, `model`, `helpers`, `shared`). No meaningless suffixes (`*Impl`, `*Service`, `*Manager`, `*Control`). Omit `get` prefix on accessors (`configuration()`, not `getConfiguration()`).
- **Streams & Collections:** Prefer `Stream` API, `.toList()`, `List.of()`/`Set.of()`/`Map.of()`, method references, and `Stream.gather(...)` over loops or `forEach`. Never return `null` collections or store `null` in collections. Never use multi-statement lambdas.
- **Cleanliness:** Use guard clauses, `String.formatted()`, `Files.readString`/`writeString`, try-with-resources, `_` for unused catch variables, and no blank lines between imports. Never swallow exceptions or throw raw `Exception`/`RuntimeException`.
- **Comments:** Default to no comments; document only non-obvious *why* using Markdown JavaDoc (`///`).

## Testing
- **Integration tests:** Suffix with `IT` (executed by Maven Failsafe).
- **System tests (`-st` module):** Black-box E2E tests using MicroProfile REST Client (never RestAssured).
  - Client interfaces in `src/main/java` named `<Resource>Client` with `@RegisterRestClient(configKey = "service_uri")`.
  - Tests in `src/test/java` ending with `IT`.
  - Configure `service_uri/mp-rest/url=http://localhost:8080` in `application.properties` (override via env vars).
  - Run after every major service change (skip in user-activated PoC mode).
