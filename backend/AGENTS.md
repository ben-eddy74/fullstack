# Java backend application

Generic, composable Java 25 code conventions that apply across all Java contexts (single-file scripts, CLI apps, MicroProfile/Jakarta EE servers, libraries). Technology-neutral within the Java world; meant to be composed with context-specific skills (e.g. `java-cli-script`, `java-cli-app`, `microprofile-server`, `bce`). Use when writing, generating, or reviewing Java code anywhere the composed skill does not already specify style. Triggers on "Java conventions", "Java style", "Java code style", "modern Java", "Java 25", "idiomatic Java", or any request to write or review Java code where context-specific skills do not already cover style.

## Scope

- Language-level rules for Java 25 only — syntax, style, naming, visibility, structure, methods, streams, exceptions, comments.
- Architecture (BCE, layering, packaging) is **not** in this skill — see `bce`. Build, packaging, framework, and protocol rules are **not** in this skill — see `java-cli-script`, `java-cli-app`, `microprofile-server`, `zb`, etc.
- A composed skill specializes these rules (e.g. "use `IO.println` not `System.out.println`"); where it specifies a rule, the composed skill wins. Where it is silent, these rules apply.

## Java Version & Syntax

- target Java 25; assume all features are GA — never use `--enable-preview`
- use `var` for local variable declarations where the type is obvious from the right-hand side
- use module imports (e.g. `import module java.net.http;`) over individual type imports
- in compact source files (no class declaration) do not import `java.base` — it is automatically available
- use switch expressions with arrow syntax (`case X -> ...`) over old `case X:` statements with `break`
- use pattern matching for `instanceof` — `if (o instanceof String s)` over cast-and-assign
- use pattern matching in `switch` for type-based dispatch
- use the diamond operator `<>` for generic type inference
- never use raw generic types — always parameterize
- prefer `void main()` / `void main(String... args)` over `public static void main(String[] args)`; instance main, not static

## Java SE APIs

- use Java SE APIs over writing custom code — the standard library has it, usually in `java.util`, `java.nio.file`, `java.net.http`, or `java.time`
- prefer the most specific Java SE type for the domain — `Path` over `String`, `URI` over `String`, `Duration` over `long millis`, `Instant`/`LocalDate` over `Date`/`long`
- prefer the synchronous `java.net.http.HttpClient` APIs; use `HttpClient.sendAsync` only when explicitly requested

## Visibility & Modifiers

- avoid `private` methods (including `private static` helpers) — prefer package-private (default) so same-package unit tests can exercise them directly, including edge cases, without round-tripping through the public API
- avoid `private` fields — prefer package-private so same-package tests can read or seed state without reflection or extra accessors
- reserve `private` for genuinely sensitive state (credentials, security tokens, invariants that must never be observed externally); the burden of justification is on `private`, not on package-private
- do not use `final` on fields — exception: `static final` for constants like `LOGGER`
- do not use `final` on local variables or parameters
- avoid mutable static fields

## Interfaces & Classes

- only use interfaces with multiple implementations or for the strategy pattern; never create an interface whose only purpose is to be implemented by one class
- for stateless or procedural logic, prefer interfaces with `static` methods over classes with private constructors
- in utility interfaces, prefer `static` over `default` methods
- avoid anonymous inner classes — extract them into named, testable top-level classes instead of instantiating an interface inline
- use records by default for value types and data carriers
- use sealed interfaces or sealed classes for closed type hierarchies (pairs well with pattern matching)
- prefer factory methods (static `of`, `from`, etc.) in records over passing `null` to constructors
- prefer composition over inheritance
- create multiple classes only if it decreases complexity and increases readability

## Naming

- name classes, modules, and files after their responsibilities, not technical concerns
- avoid meaningless suffixes: `*Impl`, `*Service`, `*Manager`, `*Creator`
- reserve pattern-specific suffixes for elements that actually fulfill that role: `Factory` for actual GoF factories, `Builder` for classes with method chaining
- avoid the `get` prefix; use the record-style convention — `configuration()` not `getConfiguration()`

## Methods & Lambdas

- never use multi-statement lambdas — extract them into well-named helper methods
- prefer method references over equivalent lambdas (`String::strip` over `s -> s.strip()`, `this::isSkillFile` over `p -> p.endsWith("SKILL.md")`)
- extract complex boolean conditions into named predicate methods — write `boolean isEligible()` instead of inlining `age >= 18 && status.equals("active") && !banned`; the same applies to `.filter()` predicates
- extract non-trivial calculations into named methods so call sites read as intent, not arithmetic
- do not create empty delegate methods that only forward without added value

## Stream & Collections

- prefer `java.util.stream.Stream` API over `for` loops
- avoid `forEach`; prefer terminal operations that return values
- prefer `Stream.of` over `Arrays.stream` for known elements
- prefer `.toList()` over `.collect(Collectors.toList())`
- prefer `List.of` / `Set.of` / `Map.of` over `new ArrayList<>()` and array literals for small immutable collections
- prefer `Stream.gather(...)` with a `Gatherer` over custom `Spliterator` or stateful `forEach` for stream transformations that need to keep state across elements or flush a remainder at end-of-stream
- return empty collections (`List.of()`, `Set.of()`, `Map.of()`), never `null`
- do not put `null` values in collections

## Code Style

- KISS and YAGNI — implement the simplest solution that works; ask before adding optional features, extension points, or abstractions
- prefer multiple simpler lines to one complex line
- use text blocks (`"""`) for all multiline string content (JSON, SQL, HTML, help/usage text, templates) — never `+`-concatenation or embedded `\n` escapes
- prefer `String.formatted()` (instance) over `String.format(...)` (static) for readability at the call site
- prefer imports over fully qualified class names; remove unused imports
- prefer `Files.readString` / `Files.writeString` / `Files.lines` over `BufferedReader`/`BufferedWriter` ceremony
- no blank lines between imports
- use `this` to reference instance fields when it improves clarity
- prefer enums over plain strings for finite, well-defined values; reuse existing enum constants as values where possible
- prefer try-with-resources over manual `.close()` on any `AutoCloseable`
- extract repeated string literals into named constants — define once, change once
- prefer character literals and named constants over raw numeric literals — write `'\n'` not `10`, define `int ESC = '\033'` instead of inlining `27`
- inline single-use variables — if assigned and used only once on the next line, pass the expression directly; name an intermediate only when a nested method chain becomes hard to read
- bind behavior to data with functional fields — store a `Runnable`, `Consumer`, or lambda in a record instead of switching on type externally
- separate side effects from conditions — do the work first, then branch on the result; keep the `if` a pure decision
- use guard clauses (early returns) over deeply nested `if`/`else`
- avoid `Optional` as a parameter type; use `Optional` as a return type only when absence is a meaningful part of the contract

## Exceptions

- prefer unchecked over checked exceptions
- never throw raw `java.lang.Exception` or `RuntimeException` directly — throw a specific subclass
- do not re-throw with `throw e` adding no value
- do not catch and silently ignore exceptions — at minimum, log with context or rethrow wrapped
- use the underscore `_` for unused catch parameters (`catch (IOException _)`) instead of named variables like `e` or `ignored`
- create custom exceptions only when they significantly improve robustness or maintainability

## Logging

- use `java.lang.System.Logger` instead of `System.out` statements; never use `java.util.logging.Logger`
- `Logger` fields must be named `LOGGER` (uppercase) and marked as `static final`

## Testing

- use AssertJ assertions instead of JUnit assertions
- unit test methods must not start with `test` or `should`
- every test must be able to fail for a plausible bug no other test would catch — delete tests that only re-verify what another test already covers, and do not test what cannot fail (enums, records, getters/setters, pure delegation)
- express variations of the same behavior (inputs, boundaries, edge cases) as one parameterized test, not as separate methods
- assert the exact expected value or state (`isEqualTo`, `containsExactly`); `isNotNull`, `isNotEmpty`, `startsWith`, or "no exception thrown" alone do not verify behavior
- prefer one behavior per test with as many assertions as that behavior needs, over many tests each asserting one field

## Comments & JavaDoc

- default to no comments; only comment when the *why* is non-obvious: hidden constraint, subtle invariant, workaround for a specific bug, behavior that would surprise a reader
- never explain *what* the code does, in comments or JavaDoc — well-named identifiers do that
- when JavaDoc is written, always use Markdown JavaDoc (`///`, JEP 467); never use HTML-tagged `/** */` blocks

# Microprofile

Architecture and coding rules for long-running Java MicroProfile / Jakarta EE server applications — BCE layering, business components (BC), JAX-RS resources, CDI, JSON-P, testing (unit/integration/system), and Maven project structure. Use when creating, generating, scaffolding, writing, or reviewing code, resources, entities, boundaries, or business components in MicroProfile server projects. Not for serverless deployments.

## Composition
- compose with `bce` for the architecture — business components, boundary/control/entity layering, package structure, naming; this skill adds only the server-specific layer rules below and never restates the pattern
- compose with `java-conventions` for all language-level Java rules (syntax, style, naming, visibility, interfaces/classes, methods/lambdas, streams/collections, exceptions, comments/JavaDoc)
- compose with `system-tests` for the system-test contract (black box, running system, coordinates as configuration, isolation, total reporting); this skill adds only the `-st` module mechanics
- compose with `readme` for README conventions
- this skill specializes only the MicroProfile / Jakarta EE server context

## Dependencies
- prefer dependencies in this order: Java SE, MicroProfile, Jakarta EE

## CDI
- do not use constructor injection — prefer field injection

## Exceptions (JAX-RS)
- in JAX-RS projects, inherit from WebApplicationException for custom exceptions
- use explicit exceptions like BadRequestException for Response.Status.BAD_REQUEST
- throw explicit WebApplicationException subclasses (e.g. BadRequestException, NotFoundException) rather than constructing Response objects inline — they are automatically mapped to the correct HTTP status by the JAX-RS runtime

## BCE Specializations
- package structure: `[ORGANIZATION_NAME].[PROJECT_NAME].[COMPONENT_NAME].[boundary|control|entity]`, as `bce` defines it; suggest renaming the top-level `[PROJECT_NAME]` package when it does not reflect the project's name or responsibility
- JAX-RS resources and health checks are boundary classes
- @Transactional is only allowed in the boundary, declared on the class (or via the project's @Boundary stereotype), never on individual methods
- if there is no Boundary stereotype, use @ApplicationScoped instead
- if a relation exists in the database (e.g. JPA foreign key), the entities must carry a corresponding reference (id field or association); the DB schema is the source of truth
- do not copy entities into structurally identical objects (DTOs, VOs, mirror records) across layers or BCs; pass the entity itself
- introduce a separate type only when its shape or semantics differ (e.g. projection, aggregation, versioned external contract)
- no mapper classes or mapping frameworks (e.g. MapStruct, ModelMapper) for 1:1 field copies

## JavaDoc (MicroProfile/Jakarta EE)
- follow links in JavaDoc to external specifications and use them for code generation
- use popular, also funny, technical terms from the Java SE, MicroProfile and Jakarta EE ecosystems as examples in unit tests and javadoc

## Integration Tests
- integration tests end with IT suffix and are executed by the failsafe maven plugin (no configuration necessary)

## System Tests (ST)
- the contract comes from `system-tests`; the rules below are its Maven / microprofile-rest-client realization
- system tests are created in a dedicated Maven module ending with "-st"
- use microprofile-rest-client for testing JAX-RS resources
- REST client interfaces: src/main/java of the -st module
- test classes: src/test/java of the -st module
- name client interfaces after the resource with "Client" suffix (e.g., GreetingsResource -> GreetingsResourceClient)
- RegisterRestClient configKey: "service_uri" — the configured coordinate of the running system
- STs end with "IT" suffix
- do not use RestAssured. Write e2e test in the -st module
- execute system tests after every major change to the service module
- in PoC mode (user-activated), system test execution is skipped

## JAX-RS
- resources should be named in plural (e.g., SpeakersResource not SpeakerResource)
- @Consumes and @Produces should be declared on class-level
- do not implement business logic in JAX-RS resources; delegate instead
- prefer returning JAX-RS Response over JsonObject in resources
- do not create new "@RegisterRestClient(configKey," - reuse existing

## JSON Serialization (JSON-P)
- prefer JSON-P over JSON-B
- record entities should ship with toJSON method returning a JSON-P object
- always map JSON-P in the boundary to entities
- create record entities from JSON-P JsonObject in static method: fromJSON(JsonObject json)

## Project Management
- always ask before changing pom.xml
- on opening existing projects, load AGENTS.md (if present) before making changes
- do not create or change any files on opening existing projects; stop after initialization and wait for instructions
- do not generate code initially in an empty project
- Maven pom.xml must not be created for Java 25 CLI applications
- never use quarkus-hibernate-validator
- create metrics and observability features with OTEL / opentelemetry

# BCE Design

Generic, composable architecture rules for the Boundary-Control-Entity (BCE/ECB) pattern — business components, layer responsibilities, package structure, and cross-component relationships. Technology-neutral; meant to be composed with language- or framework-specific skills (e.g. microprofile-server, web-components, aws-cdk, java-cli-app). Use when creating, generating, scaffolding, writing, or reviewing code organized as business components with boundary/control/entity layers. Triggers on "BCE", "ECB", "Boundary-Control-Entity", "business component", "BC layout", "BC structure", "boundary layer", "control layer", "entity layer", or requests to organize, package, refactor, or review code along BCE lines.

## Pattern

- derived from Ivar Jacobson's Boundary-Control-Entity (OOSE, 1992)
- the unit of organization is the business component (BC): it owns one responsibility and consists of the layers boundary, control, entity — only those it needs
- dependencies point downward only: boundary may use control and entity, control may use entity; never upward

## Package / Directory Structure

- path: `[ORGANIZATION].[PROJECT].[BC].[boundary|control|entity]`; the top-level package reflects the application's name or responsibility
- BCs are direct children of the top-level package; `boundary`, `control`, `entity` appear only inside a BC
- reserve the top-level package for trivial single-class plumbing; anything with domain or protocol semantics, more than one operation, or expected growth is a BC

## Business Components (BC)

- a BC is a domain concept, or a shared concern with a name that is reused by other BCs
- a control-only BC is valid when its responsibility is procedural; a boundary exists only when a facade is justified
- BCs may depend on each other in both directions, including entity-to-entity references; aim for maximal cohesion and minimal coupling — excessive cross-BC references or shared configuration are a signal to split, merge, or rebalance
- create new BCs with minimal logic and essential fields only

## Boundary Layer

- boundary classes are coarse-grained facades that adapt external protocols, transports, or UI events to internal operations
- they are the only entry points from outside the system; UI, protocols, transports, and system tests never reach control or entity directly
- cross-cutting concerns that wrap an operation (transactions, authorization checks, request/response mapping) live here, never in control or entity

## Control Layer

- procedural business logic in stateless, function-like units
- callable by the BC's own boundary and directly by other BCs
- a control method is public when called from outside the control package, package-private (or the language equivalent) otherwise; visibility does not express a cross-BC contract

## Entity Layer

- domain objects that hold state and the behavior on that state; never anemic data holders
- model enumerable value objects as enums or the language's closed-set equivalent

## Naming

- name packages, classes, modules, and files after their responsibilities, never after technical concerns
- no meaningless suffixes: `*Impl`, `*Service`, `*Manager`, `*Creator`, `*Control`
- protocol or pattern suffixes (`Resource`, `Factory`, `Builder`) only on elements that fulfill that role

## Documentation

- a BC's package doc states its responsibility and design decisions, never its contents; the stack skill names the file and format
- never restate the BCE pattern in generated documentation

## Composition with Other Skills

- this skill defines only the pattern; language, framework, build, testing, persistence, and protocol rules come from the composed skill (e.g. `microprofile-server`, `web-components`, `aws-cdk`, `java-cli-app`)
- a composed skill specializes these rules (e.g. "JAX-RS resources are boundary classes"), never contradicts them

