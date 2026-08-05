# CLAUDE.md

Fantasy football **League Trade Finder**. Full spec in `DESIGN.md` — read it before
non-trivial work.

## Commands
```bash
./mvnw clean install         # compile + test
./mvnw test                  # unit tests only
./mvnw test -Dtest='*ArchTest'       # architecture rules
./mvnw verify                # includes integration tests (failsafe)
docker compose up -d         # Postgres
./mvnw spring-boot:run       # start app on :8080
```

## Stack
**Java 17**, Spring Boot 3.x, **Maven**, PostgreSQL 16, Flyway, Spring Data JPA,
Spring AI, Caffeine, JUnit 5 + AssertJ + Testcontainers + ArchUnit, React/Vite/TS frontend.

## Java 17 — do not use
No virtual threads (use `ThreadPoolTaskExecutor`). No pattern matching for `switch`.
No preview features — never add `--enable-preview`.
Records, sealed interfaces, and text blocks are fine and encouraged.

## Hard rules

1. **`domain` package stays framework-free.** No Spring annotations, no JPA annotations,
   no imports from `org.springframework` or `jakarta.persistence`. ArchUnit enforces this —
   if a test fails on it, fix the design, not the test.
2. **Adapters depend on `domain`, never on each other.** `ingest` must not import `api`.
3. **Algorithms take plain objects.** Anything in `valuation` or `tradesearch` must be
   unit-testable with no Spring context.
4. **Never call a real AI model in tests.** Use the template `PitchWriter`.
5. **No new interface without a second implementation or a named plausible one.**
   Single-implementation interfaces are ceremony.
6. **Every algorithm change needs a test proving correctness**, not just that it compiles.
7. **Don't hardcode scoring settings.** Everything flows from the league's `ScoringSettings`.

## Style
- Records for value objects, sealed interfaces for closed hierarchies.
- Constructor injection only. No field `@Autowired`.
- Package-private by default; public only at genuine module boundaries.
- Meaningful names over comments. Comment *why*, never *what*.

## Working style
- Explain the approach before writing code for anything non-trivial.
- One phase at a time (see `DESIGN.md` §9). Don't skip ahead.
- When you hit a real design tradeoff, surface it instead of silently picking.
