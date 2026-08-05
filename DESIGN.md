# League Trade Finder — Design Doc

Find mutually beneficial fantasy football trades across an entire league.

Input: a Sleeper league ID.
Output: a ranked list of trades that make **both** (or all three) sides better by their own valuations, with a generated pitch message.

---

## 1. Why this project

The Sleeper API gives you rosters, matchups, and transactions. It does **not** give you
projections, roster valuations, or trade suggestions. Everything interesting here has to be
computed. That computation is the project; the CRUD and the UI are scaffolding around it.

The core insight: a fantasy roster's value is **not** the sum of its players. It's the points
your *optimal starting lineup* produces each week. That makes roster valuation a constrained
optimization problem, and it makes trades non-obvious — giving away your WR3 might cost you
nothing if your WR4 is close, while acquiring a TE might swing four points a week if your
current TE is replacement level.

That non-linearity is why trades that help both teams exist at all, and why finding them
requires search rather than a lookup table.

---

## 2. Tech stack

| Layer | Choice | Why |
|---|---|---|
| Language | Java 17 | Records, sealed interfaces, text blocks; Spring Boot 3.x baseline |
| Framework | Spring Boot 3.x | Target stack |
| Build | Maven | Ubiquitous in Spring shops; `mvnw` wrapper committed |
| DB | PostgreSQL 16 | JSONB for raw API payloads, real SQL for the rest |
| Migrations | Flyway | Versioned schema, reviewable in PRs |
| Persistence | Spring Data JPA | Standard; drop to JdbcClient for hot read paths |
| Cache | Caffeine | In-process, sufficient; Redis only if you extract a service |
| AI | Spring AI | Trade pitch generation |
| API docs | springdoc-openapi | Free Swagger UI |
| Testing | JUnit 5, AssertJ, Testcontainers | Real Postgres in integration tests |
| Arch tests | **ArchUnit** | Machine-enforced module boundaries — see §6 |
| Metrics | Micrometer + Actuator | Search latency, cache hit rate |
| Frontend | React + Vite + TypeScript | One page, deliberately minimal |
| Infra | Docker Compose, GitHub Actions | Reproducible local + CI |

### Java 17 constraints

Available and used: records, sealed interfaces, text blocks, `instanceof` pattern matching,
enhanced `switch` expressions (arrow form).

**Not** available — do not reach for these:
- **Virtual threads** (21). For the async league sync, use a bounded
  `ThreadPoolTaskExecutor`. This is arguably better anyway: it forces you to reason about
  pool sizing against Sleeper's rate limit instead of hiding it.
- **Pattern matching for `switch`** (21). It's preview in 17 — don't enable preview features,
  they complicate the build and signal nothing good.
- **Sequenced collections** (21), `Stream.toList()` ordering guarantees beyond the basics.

None of this touches the architecture. Every interface and algorithm in this doc compiles on 17.

### Data sources
- **Sleeper API** — `https://api.sleeper.app/v1/`, read-only, no auth, ~90 req/min per IP.
  Leagues, rosters, users, matchups, transactions, players.
- **nflverse** — free CSV/parquet on GitHub, play-by-play and weekly stats back to 1999.
  Used to build the projection model.

Cache the Sleeper player dictionary aggressively — it's ~5MB and changes daily at most.

---

## 3. Architecture: modular monolith, hexagonal core

Not microservices. One deployable, hard internal boundaries. If someone asks why in an
interview, the answer is: these modules share a database and a request lifecycle, deploy
together, and have no independent scaling need. Splitting them would add network calls and
distributed failure modes to buy nothing. That's a better answer than "I wanted to say
microservices."

```
com.tradefinder
├── domain/          ← pure Java. NO Spring annotations. NO JPA annotations.
│   ├── model/         Player, Roster, League, ScoringSettings, Lineup, Trade
│   ├── port/          LeagueProvider, StatsProvider, PitchWriter  (interfaces)
│   └── ...
├── ingest/          ← adapters that implement the inbound ports
│   ├── sleeper/       SleeperClient, DTOs, mappers
│   └── nflverse/      historical stats loader
├── projection/      ← rest-of-season point projections
├── valuation/       ← lineup solver + roster valuation  ★ core DSA
├── tradesearch/     ← the search engine                  ★ core DSA
├── narrative/       ← Spring AI pitch generation
├── persistence/     ← JPA entities, repositories, mappers
└── api/             ← REST controllers, request/response DTOs
```

**Dependency rule:** `domain` depends on nothing. Everything depends on `domain`. Adapters
never depend on each other. Enforced by ArchUnit, not by discipline.

The payoff is concrete: `valuation` and `tradesearch` unit tests run in milliseconds with no
Spring context, because they operate on plain objects behind interfaces. When your test suite
is fast you actually run it.

---

## 4. The algorithms

This is the part that matters. Everything else is plumbing.

### 4.1 Optimal lineup solver ★ the keystone

**Problem:** given a roster and league slot config (e.g. QB, RB, RB, WR, WR, WR, TE, FLEX,
SUPERFLEX), assign players to slots maximizing projected points. A player is only eligible
for slots matching their position; FLEX takes RB/WR/TE; SUPERFLEX also takes QB.

This is **maximum-weight bipartite matching** — players on one side, slots on the other,
edge weights are projected points. Options:

- **Hungarian algorithm** — O(n³), correct for any slot configuration, ~50 lines.
- **Greedy by slot restrictiveness** — fill most-restricted slots first, then FLEX.
  Fast and *usually* right, but provably wrong in some cases.

Implement **both**, behind a `LineupOptimizer` interface. Then write a property-based test
that generates random rosters and asserts greedy ≤ optimal, and find a concrete case where
greedy loses. That counterexample is an excellent thing to have in your README, and an
excellent thing to be asked about in an interview.

This solver is called **millions** of times during trade search, so it is the hot path.
Memoize on a roster content hash. Measure the hit rate and put it in the README.

### 4.2 Roster valuation

```
rosterValue(roster) = Σ over remaining weeks: optimalLineupPoints(roster, week)
```

Positional need falls out for free — no hand-tuned weights needed:

```
marginalValue(player, roster) = rosterValue(roster) − rosterValue(roster − player)
```

A WR4 on a WR-rich team has near-zero marginal value. The same player on a WR-poor team is
worth several points a week. **That asymmetry is the entire reason mutually beneficial trades
exist.** Derive it rather than hardcoding "needs a WR."

### 4.3 Two-team trade search

For each pair of teams, enumerate subsets of size 1–3 from each roster.
Naive: C(16,3)² ≈ 313k combinations per pair × 55 pairs ≈ **17M evaluations**, each requiring
two lineup solves. Too slow without pruning.

Pruning strategies, layered:
- **Value banding** — skip pairs whose total projected value differs by more than a threshold;
  wildly lopsided packages are never accepted.
- **Positional filter** — only consider giving away positions where you have surplus.
- **Branch and bound** — upper-bound the best achievable gain for a partial package; prune
  the branch when the bound can't beat the current k-th best.
- **Dominance** — if package A ⊂ package B and A is better for both sides, skip supersets.

Keep the best K trades in a **bounded min-heap**. Filter to the **Pareto frontier** — drop
any trade where another trade is better for both sides.

Instrument this. "Pruning cut the search space 94%, bringing p95 latency from 31s to 380ms"
is exactly the kind of sentence that makes a README worth reading.

### 4.4 Three-team trade search

Sometimes A and B can't make a deal, but A→B→C→A works. Model it as a directed graph:
an edge A→B exists when A has surplus at a position B needs. **Find 3-cycles**, then search
package combinations within each cycle.

Cycle detection in a 12-node graph is trivial; the value is that it's real graph modeling of
a real problem, and three-team trades are something no consumer tool offers.

### 4.5 Complexity summary (for the README)

| Component | Technique | Complexity |
|---|---|---|
| Lineup solve | Hungarian matching | O(n³), n ≈ 16 |
| Marginal value | Leave-one-out + memoized solves | O(n · solve) |
| 2-team search | Bounded enumeration + branch & bound | O(pairs · C(n,k)²) pruned |
| 3-team search | Cycle enumeration on 12-node digraph | O(V³) + per-cycle search |
| Top-K | Bounded min-heap | O(m log K) |

---

## 5. Key interfaces

Every one of these has a real second implementation or an obvious future one. Interfaces with
exactly one implementation and no plausible second are ceremony, not design — don't add them.

```java
// port — swap Sleeper for ESPN without touching the core
public interface LeagueProvider {
    League fetchLeague(String leagueId);
    List<Roster> fetchRosters(String leagueId);
}

// two real implementations: baseline average, and EWMA-weighted recent form
public interface ProjectionModel {
    double projectPoints(PlayerId id, int week, ScoringSettings settings);
}

// two real implementations: Hungarian (optimal) and greedy (fast)
public interface LineupOptimizer {
    Lineup optimize(List<Player> roster, SlotConfig slots, Map<PlayerId, Double> points);
}

// two real implementations: pairwise and three-team cycle
public interface TradeSearchStrategy {
    List<TradeCandidate> search(League league, TeamId perspective, SearchParams params);
}

// chain of responsibility — each rule is a class, order is config
public interface TradeFilter {
    boolean accepts(TradeCandidate candidate, League league);
}
// RosterSizeFilter, PositionMinimumFilter, ParetoImprovementFilter, FairnessBandFilter

// two real implementations: Spring AI, and a template fallback so tests
// and CI run with no API key
public interface PitchWriter {
    String writePitch(TradeCandidate trade, TeamId from, TeamId to);
}
```

The `PitchWriter` fallback matters more than it looks. CI that requires an API key is CI that
eventually gets disabled.

---

## 6. Enforcing the architecture

Add ArchUnit tests. This is the difference between claiming clean architecture and having it.

```java
@Test void domainHasNoSpringDependencies() {
    noClasses().that().resideInAPackage("..domain..")
        .should().dependOnClassesThat().resideInAnyPackage(
            "org.springframework..", "jakarta.persistence..")
        .check(classes);
}

@Test void adaptersDoNotDependOnEachOther() {
    noClasses().that().resideInAPackage("..ingest..")
        .should().dependOnClassesThat().resideInAPackage("..api..")
        .check(classes);
}

@Test void noCyclicDependencies() {
    slices().matching("com.tradefinder.(*)..").should().beFreeOfCycles().check(classes);
}
```

Now the boundary is a failing build, not a code review comment.

---

## 7. Data model (initial)

```sql
league(id, name, season, scoring_settings JSONB, slot_config JSONB, fetched_at)
team(id, league_id, owner_name, display_name)
player(id, name, position, nfl_team, status, bye_week)
roster_slot(team_id, player_id, acquired_at)
weekly_stat(player_id, season, week, stat_line JSONB, fantasy_points)
projection(player_id, week, model_version, projected_points, generated_at)
trade_suggestion(id, league_id, payload JSONB, score, generated_at)
```

Store raw Sleeper payloads in JSONB alongside normalized columns. When their schema shifts
mid-season you can re-derive without re-fetching. Version your projections — you'll want to
compare model v1 against v2 honestly.

---

## 8. API surface

```
POST /api/v1/leagues/{sleeperId}/sync      → ingest or refresh a league
GET  /api/v1/leagues/{id}/teams            → teams with valuations
GET  /api/v1/leagues/{id}/teams/{tid}/needs → positional surplus/deficit
GET  /api/v1/leagues/{id}/trades?team={tid}&maxPlayers=3&strategy=pairwise
GET  /api/v1/leagues/{id}/trades/{tradeId}/pitch → AI-generated message
```

Sync is slow (many Sleeper calls). Make it async: return 202 with a job id, poll for status.
Gives you a legitimate reason to talk about async processing without inventing one.

---

## 9. Build order

Each phase ends with something that runs. Never have a phase that's only refactoring.

| Phase | Deliverable | Done when |
|---|---|---|
| 0 | Skeleton: Maven, Compose, Flyway, CI, `/actuator/health` | CI green on an empty app |
| 1 | Sleeper ingestion → Postgres | Real league in your DB |
| 2 | Baseline projection from nflverse | Every rostered player has a weekly number |
| 3 | **Lineup solver** + marginal value | Hungarian matches brute force on random rosters |
| 4 | **2-team search** + filters + top-K | First real trade suggestion printed |
| 5 | REST API + React page | Paste league ID in a browser, see trades |
| 6 | Pruning + benchmarks | Before/after latency table in README |
| 7 | 3-team cycle search | A trade no 2-team search could find |
| 8 | Spring AI pitch | Copyable message in the UI |
| 9 | README as design doc, deploy | Public URL |

**Phase 4 is the moment the project becomes real.** Get there fast; resist polishing phases
0–3. The frontend is deliberately late — one page: league ID input, team selector, ranked
trade cards, expand for the math, button for the pitch.

---

## 10. Testing strategy

- **Domain / algorithms:** pure unit tests, no Spring. Must run in under two seconds total.
- **Lineup solver:** property-based (jqwik) — random rosters, assert greedy ≤ Hungarian,
  assert optimal matches brute force for small rosters.
- **Trade search:** golden-file tests on a fixed snapshot league so results are deterministic.
- **Adapters:** WireMock for Sleeper, Testcontainers Postgres for persistence.
- **Pitch writer:** template implementation in tests; never call a real model in CI.

Snapshot one real league's JSON into `src/test/resources` early. Fixed test data is what lets
you refactor the search engine without fear.

---

## 11. Things that will bite you

- **Sleeper rate limits** — ~90 req/min. Cache the player dictionary; batch and back off.
  Size your sync thread pool against this, not against your CPU count. A pool of 4 with a
  rate limiter beats a pool of 32 that gets your IP blocked.
- **Scoring settings vary wildly** — PPR, half-PPR, TE premium, superflex, IDP. Parse them
  into a first-class `ScoringSettings` object immediately. Hardcoding standard scoring is a
  rewrite waiting to happen.
- **Bye weeks and injuries** — a player projected for zero this week isn't worthless
  rest-of-season. Value over the remaining schedule, not the current week.
- **Lineup solve is the hot path** — profile before optimizing, but expect it to dominate.
- **"Fair" is not "mutually beneficial"** — trades can help both sides while looking lopsided
  by raw points. Show both numbers and let the user judge.

---

## 12. What makes this stand out

The README should lead with:

1. **The counterexample** where greedy lineup selection is provably suboptimal.
2. **The pruning benchmark** — search space and latency, before and after.
3. **A real three-team trade** your engine found in an actual league.
4. **The architecture decision record** on why this is a monolith.

Those four things are what an interviewer remembers. Everything else in the repo exists to
make them credible.
