---
tags:
  - status/active
  - type/project
  - area/methodology
---

# Engineering backlog — high-value / low-effort

> Small, independent items that are worth doing but do not deserve a slice each. Opened
> **2026-08-18** at the SPA-CHALLENGE-UX close-out. Ordered by **value ÷ effort**, not by
> severity — everything here is Low or cosmetic in isolation; the case for the top items is that
> they **mechanise defect classes that cost three adversarial review rounds to find by hand**.
>
> Take from the top. Each item is self-contained: no item blocks another.
>
> **Status 2026-12-11: items 1–10 are SHIPPED.** (Item 10 closed at the 1.5.0 cut by `springBoot` 4.0.8 → 4.0.10 + `jackson` 3.1.7 → 3.1.8.) (Items 21–24 were opened 2026-10-10 by MCP-AUTH-LIBRARY — 24 by its layer-3 review.) (Items 25–29 were opened 2026-10-29 by GATEWAY-AUDIENCE-BINDING — 25–26 its two named successors; 27–28 found by its real-client login, QA E13, and fixed on the same branch; 29 found by its review.)
> Each shipped item carries the correction its own estimate needed — read those before trusting a
> future backlog entry's effort figure: five of the eight were wrong in a way that mattered.

## Why this list exists

The SPA-CHALLENGE-UX layer-3 review ran three adversarial rounds and produced **27 findings, 0
Critical, none in the authorization logic**. Every one landed in the **verification and scaffolding
layer** — Postman cells, shell runners, CI wiring, a gate script, docs. Rounds 2 and 3 found defects
*exclusively in the previous round's fixes*.

The lesson is not "review harder". It is that **this repo has no static analysis over its
verification layer at all**: the Sonar gate scans only changed `.java` files, so 14 of the first 16
findings were in file types nothing checks. Multi-agent review was filling that gap at roughly 1.8M
tokens a round. The top items below move that work to machines.

**Measured, not assumed:** `shellcheck` was tested against the two shell defects this review found
(a `set -e`-masked guard and an unchecked `git rev-parse` that made a gate fail-open) with **every
optional check enabled** — it flags neither. It is not on this list. A 15-line bespoke check found
both, because the invariant is repo-specific.

---

## 1. Mutation testing (PIT) on the Java modules — ✅ SHIPPED 2026-08-18

**Baseline + full findings: `docs/code-review/MUTATION-TESTING-BASELINE-2026-08-18.md`.**

Wired report-only over six modules (both library authorization surfaces, `spring-data`,
`keycloak-directory`, the starter, and `example-catalog-management-service`). `./gradlew mutationTest`,
~1m20s warm. **1668 mutations, 1123 killed, 98 survived**; test strength 83–94% per module.

Two corrections to what this item assumed — both measured, do not re-derive:

- **Not a Gradle plugin.** `info.solidsoft.pitest` last shipped 2023-09 and cannot apply on Gradle 9
  (`ReportingExtension.baseDir`, removed). PIT is wired as a `JavaExec` on its own CLI in the root
  build. `pitestRuntime` must stay **first** on the classpath — Boot's test starter drags ASM 9.7.1,
  which cannot read Java 25 class files.
- **PIT does not catch the defect that motivated this item.** Reverting `CatalogProvenanceAdviceTest`
  to its vacuous pre-fix form yields a byte-identical PIT report: a sibling test already covers the
  return value, and no mutator generates "return a rebuilt-but-equivalent object". **The manual
  discipline — prove a test by mutating the code it guards — stays a review step.**

**Follow-up (not scheduled):** close the five survivor rows in the baseline note — chiefly
`HttpOpaClient.isSafePath`, where making the policy-path validator accept everything fails no test —
then re-baseline. **Do not** gate on a repo-wide mutation score; see §What NOT to do next.

## 2. A guarded-substitution check for `scripts/` — ✅ SHIPPED 2026-08-18 ([#116](https://github.com/Void3110/spring-boot-starter-opa-abac/pull/116))

`scripts/checks/check-shell-guards.py` (+ `--fix`, + `test-shell-guards.sh`), CI job
`verification-layer`. **50 sites fixed across 13 runners** — not the handful this item implied.
Corrections worth keeping: classification must be over the WHOLE pipeline (`printf | python3` and
`printf | base64` both start with `printf` and both can fail); `local`/`declare`/`export` never trip
`set -e`; a substitution absorbing its own failure (`$(cmd || echo x)`) exits 0. The first draft
spliced `|| true` INSIDE a multi-line SQL string in `run-load.sh` — `bash -n` passed — which is why
the span scanner is quote-aware and the shape is a test arm.

**Value: high. Effort: ~20 lines.**

Two findings were the same bug: `X="$(cmd)"` under `set -euo pipefail` **aborts before** the
friendly `[ -n "$X" ] || { echo "..."; exit 1; }` guard below it, so the operator gets a bare exit
instead of the reason. `shellcheck` does not catch it (tested).

The check that does: parse each `run-*.sh`, find every assignment-from-substitution whose variable is
later guarded (`[ -n "$VAR" ]` or `require_token … "$VAR"`), and fail if that substitution lacks
`|| true`. This found `SHIPPED_MAX_AGE` and five token mints after a hand sweep had already "fixed"
three sites and declared victory.

## 3. Newman collection conformance lint — ✅ SHIPPED 2026-08-18 ([#116](https://github.com/Void3110/spring-boot-starter-opa-abac/pull/116))

`scripts/checks/check-collection-conformance.py` + `test-collection-conformance.sh`. **Clean at 18
collections**, so the arms that matter are the PRE-FIX shapes of the real E32b and E31j. The ~13
false positives below were two rules being too broad: the noun rule now matches only a CLAIM-shaped
noun (`<resource> ids?`), a positive `to.include` counts as an absence-control, and a LITERAL
`max_age="300"` pin is brittle but fails loudly rather than vacuously. No collection needs the
`owns-drill` waiver after that.

**Value: high — 5 of the first 16 findings were in one collection. Effort: medium (needs scoping).**

A prototype exists and was validated against the real pre-fix collection: it caught **both Mediums
and one Low** in milliseconds —

- **ABSENCE-ONLY** — a cell asserting only `not.include` over a collection with no count/length
  control passes trivially when the page is empty. (`E32b` guarded a leak against a page that
  teardown had already emptied.)
- **NAME-OVERCLAIM** — a cell whose title claims a resource its request never touches. (`E31j`
  promised product ids and only ever read categories.)
- **UNPINNED-WINDOW** — a cell that parses `max_age` without comparing it to the shipped value, so
  it passes on a rig left in the freshness drill.

**Before adopting:** it currently throws ~13 false positives across the other collections — the
step-up matrix legitimately reads drilled values because it *owns* the drill, and prose like
"MEMBERS UNAFFECTED" trips the noun rule. Needs per-collection scoping (a collection can declare
"I own the drill") and a tighter noun rule. **A noisy gate gets ignored.**

## 4. `verify-package.sh` should accept a declared-collaborative package — ✅ SHIPPED 2026-08-18 ([#116](https://github.com/Void3110/spring-boot-starter-opa-abac/pull/116))

`**Build: collaborative**` in the package index; arms [1]/[5] stand down. Near-misses are rejected
and collaborative-plus-a-prompt is a contradiction. `test-parts-gates.sh` 39 → 47.

**Value: medium. Effort: trivial.**

The gate fails two arms on any package built collaboratively rather than autonomously — it demands
`AUTONOMOUS-IMPLEMENTATION-PROMPT.md` and then reports "no prompt to check". SPA-CHALLENGE-UX is
legitimately prompt-less by an explicit roadmap decision, so its ship-time verify is red for reasons
that are not defects. Let the package index declare `**Build: collaborative**` and skip both arms.

## 5. Demo-console UI: replace the fixed-height shell with a sticky header — ✅ SHIPPED 2026-08-18 ([#117](https://github.com/Void3110/spring-boot-starter-opa-abac/pull/117))

Measured before/after at 1440×900: the window did not scroll at all, `main` grew an internal
scroller for **45px** of overflow, and that scrollbar sat **208px inset** from the window edge.
**The diff below is wrong in one respect** — there is no `--color-bg` token in this stylesheet, so
taken verbatim the sticky header would have been transparent. `--color-canvas` is the body's own
background and is what shipped.

**Value: medium (it is the first thing a visitor sees). Effort: two lines.**

`App.tsx`'s shell is `mx-auto flex h-full max-w-5xl flex-col` with `main` as `flex-1 overflow-auto`.
That scrolls **inside** a centred 1024px column, so the scrollbar sits in the middle of the window
rather than at its edge — and on a ~900px-tall viewport the header (73px) eats almost exactly the
overflow, producing a scrollbar for ~71px of content. Nothing is broken (no horizontal overflow at
any width tested, mobile included) but it reads as a glitch.

```diff
- <div className="mx-auto flex h-full max-w-5xl flex-col">
+ <div className="mx-auto flex min-h-full max-w-5xl flex-col">
-   <header className="flex items-center justify-between border-b …">
+   <header className="sticky top-0 z-10 bg-[var(--color-bg)] flex items-center justify-between border-b …">
-   <main className="flex-1 overflow-auto px-6 py-6">
+   <main className="flex-1 px-6 py-6">
```

Normal window-edge scrollbar, header still pinned, no phantom scroll. Pre-existing since the Phase
7.0 demo SPA (`46d63ff`); **verify in the Browser pane**, since no test in the repo covers layout.

## 6. Dedupe the per-catalog lookups in the demo console — ✅ SHIPPED 2026-08-18 ([#117](https://github.com/Void3110/spring-boot-starter-opa-abac/pull/117))

The measurement below was **2/3 right**. Real: `lookupTeamByTarget` ×2 (CatalogDetail + TeamPanel)
and `listTeamTagDefinitions` ×2 (CatalogDetail + **Roster** — a different second caller than the
stated cause). `listAllUsers` was ×1: that ×2 was `<StrictMode>`'s dev-only double-invoke, which
doubles EVERY count read off the dev-tools network tab. `App.catalog-fanout.test.tsx` mounts without
StrictMode and pins the production fan-out.

**Value: medium. Effort: small.**

Opening one catalog issues `teams` ×2, `users` ×2 and `tag-definitions` ×2, because `CatalogDetail`'s
`tagDefs` and the TeamPanel each resolve the governing team independently. Measured by wrapping
`window.fetch` and counting one grid→catalog navigation. **Not** the elevation chip's 1 Hz tick —
that was checked explicitly, since a tick-driven refire would have been a defect introduced by T4.

## 7. Guard `required_acr` against an acr the realm cannot mint — ✅ SHIPPED 2026-08-18 ([#118](https://github.com/Void3110/spring-boot-starter-opa-abac/pull/118))

`scripts/checks/check-step-up-acr.py`, in the `opa-policy-tests` CI job. **Not** startup validation:
the guide already explained why that would be wrong (the resource server would have to read realm
config it deliberately does not couple to), so this compares `step_up.json` against the realm
export's `acr.loa.map` instead. The guide already documented the footgun itself — the doc change is
an update, not the new section this item implied.

**Value: medium (operator footgun). Effort: small, or doc-only.**

Setting `step_up.required_acr` to a value the realm does not map produces a well-formed RFC 9470
challenge that **Keycloak then rejects outright** (`Invalid parameter: claims`). It does not
downgrade and does not authenticate, so the user lands on a Keycloak error page and the client never
sees a response it could explain. Either validate the setting against the realm's acr↔loa mapping at
startup, or at minimum warn where it is documented.

## 8. A jsdom component test for the SPA restoration effect — ✅ SHIPPED 2026-08-18 ([#117](https://github.com/Void3110/spring-boot-starter-opa-abac/pull/117))

`App.restore.test.tsx`, one `// @vitest-environment jsdom` file; suite 63 → 69 and still ~1.4s.
Mutation-proven on the defensive arm; two further mutations survive and are EQUIVALENT, not
uncovered (the initial view is already `{ kind: 'catalogs' }`) — recorded in the file.

**Value: medium. Effort: small.**

The restoration effect's defensive branch — a restored `getCategory` still refused after a completed
verification — has no test, because the vitest suite is deliberately pure-seam (no DOM) and the state
is the **structurally unreachable E12(b)** one. Its *happy* path is now proven live; the defensive arm
is verified by reading. A `// @vitest-environment jsdom` docblock on one new file closes it without
slowing the existing suite.

---

## 9. Three Boot-managed CVEs — waiting on Spring Boot 4.0.8 — ✅ SHIPPED 2026-09-07

**Closed by the bump, as predicted: `springBoot` 4.0.7 → 4.0.8** (Central 2026-08-20; manages
`jackson-bom` 3.1.5 = this repo's own pin, and `log4j2` 2.25.5). Resolved after the bump:
`com.fasterxml.jackson.core:jackson-databind:2.21.5`, `org.apache.logging.log4j:log4j-api:2.25.5` —
all four advisories below are gone from OSV's affected ranges. `./gradlew build` green, **1110 tests /
0 failures**, no `.java` touched (the Sonar gate does not apply). **The sweep is now a committed
pair** so "re-run the sweep" is a command, not a note to reconstruct:
`./gradlew -q -I scripts/checks/osv-resolved.init.gradle.kts printResolvedRuntime | python3 scripts/checks/osv-sweep.py`
(192 distinct resolved coordinates, all projects). This item's estimate held — the bump is one
line. What the re-run found *instead* is item 10.

**Value: hygiene. Effort: one line, once upstream moves. BLOCKED on an external release.**

Added **2026-08-18** at the 1.2.0 pre-publish sweep (full detail and method:
`docs/code-review/PRE-PUBLISH-SWEEP-2026-08-18.md`). Three MODERATE advisories affect versions that
**Spring Boot 4.0.7 manages**, not versions this repo pins:

| Advisory | Dep | Fixed in |
|---|---|---|
| GHSA-5gvw-p9qm-jgwh, GHSA-mhm7-754m-9p8w, GHSA-5jmj-h7xm-6q6v | `com.fasterxml.jackson.core:jackson-databind:2.21.4` | 2.21.5 |
| GHSA-qv9r-c865-cp47 | `org.apache.logging.log4j:log4j-api:2.25.4` | 2.25.5 |

**Not fixed at the 1.2.0 cut, deliberately.** Boot **4.0.8 did not exist** on Central (checked), so the
only way to close them was to override the BOM's managed versions — which is the thing the BOM exists to
prevent — for advisories with **nil measured reachability** here: `@JsonView` **0** usages,
`@JsonUnwrapped` **0**, `MapMessage` **0**, and GHSA-5jmj needs case-insensitive deserialization, which
is never enabled. The one advisory on a version *this repo* pins was fixed in the release
(`jackson` 3.1.4 → 3.1.5).

**The action is to re-check, not to patch:** when a Boot 4.0.x patch lands, bump `springBoot` in
`gradle/libs.versions.toml` and re-run the sweep (§CVE of the sweep note has the exact OSV method —
query **resolved** coordinates via `dependencyInsight`, never the dependency tree). Override the BOM
only if Boot stalls *and* a reachable path appears.

---

## 10. Boot-managed advisories (Tomcat 11.0.24; Jackson 3.1.5 / 2.21.5 since 2026-10-05) — ✅ SHIPPED 2026-12-11

**Closed at the 1.5.0 cut:** `springBoot` **4.0.8 → 4.0.10** (`springBootCompat` **4.1.1 → 4.1.3**),
which manages `tomcat.version` **11.0.27**, `jackson-bom` **3.1.8**, and `jackson-2-bom` **2.21.8**;
our own `jackson` pin re-aligned **3.1.7 → 3.1.8**. Re-running the committed sweep
(`printResolvedRuntime | osv-sweep.py`) over **193 distinct resolved coordinates** across all 9 projects
returned **`CLEAN — no OSV advisory on any resolved coordinate`** (down from 18 hits on 4.0.8, which
also picked up a fourth Tomcat 11.0.24 advisory — `GHSA-f525-44xv-f2qj` / `CVE-2026-65637`, HTTP/2
no-authority SNI bypass, fixed in 11.0.25).

**Value: hygiene. Effort: one line, once upstream moves.**

Found **2026-09-07** by the item-9 re-sweep, on the version **Spring Boot 4.0.8 manages** (`tomcat.version`
11.0.24 — and 4.1.1 still manages 11.0.24, so no Boot line closes it yet; Tomcat 11.0.25 shipped on
Central 2026-08-12):

| Advisory | Dep | Fixed in |
|---|---|---|
| GHSA-9xv2-5v5q-p794 / CVE-2026-65905 — DIGEST authenticator nonce-replay bypass | `org.apache.tomcat.embed:tomcat-embed-core:11.0.24` | 11.0.25 |
| GHSA-gcx9-497g-6cp6 / CVE-2026-65182 — `<security-constraint>` ordering lets a longer path's constraint bypass a shorter sub-path's | same | 11.0.25 |
| GHSA-h3x4-894j-xpx5 / CVE-2026-68525 — FORM authentication bypasses a POST-only constraint via GET | same | 11.0.25 |

**Exposure here is nil, measured not assumed:** all three live in Tomcat's *container-managed*
security — the DIGEST/FORM authenticators and `web.xml` security constraints. This repo does none of
that: authentication and authorization are Spring Security + the starter's gate, and the grep over
`security-constraint`, `login-config`, `auth-method`, `DigestAuthenticator`, `FormAuthenticator`,
`BasicAuthenticator`, `web.xml`, `tomcat.*Realm`, `TomcatContextCustomizer`, `addConstraint`,
`SecurityConstraint`, `authenticator` returns **0 files** for every pattern. The severity label is
Tomcat's, for deployments that use those features.

**Not fixed, deliberately — the item-9 rule again:** `tomcat.version` is a BOM-managed property, and
overriding it is the thing the BOM exists to prevent, for advisories with no reachable path here.
**The action is to re-check, not to patch:** when a Boot patch managing ≥ 11.0.25 lands, bump
`springBoot` and re-run the committed sweep. Override the BOM only if Boot stalls *and* a reachable
path appears (an adopter who turns on container-managed auth is the one who must not wait).

**Widened 2026-10-05 (the 1.4.0 pre-publish sweep) — seven Jackson advisories on the Boot-managed copies.**
Published 2026-09-28 – 10-01, on both lines Boot 4.0.8 manages: `tools.jackson.core` **3.1.5** and
`com.fasterxml.jackson.core` **2.21.5** (core + databind). Fixed in 3.1.6/3.1.7 and 2.21.6/2.21.7, both on Central;
Boot 4.0.8 is still the latest 4.0.x, and Tomcat 11.0.25/11.0.26 are now on Central too.

| Advisory | Kind | Affected feature |
|---|---|---|
| GHSA-7hhh-6rmp-j9qf / CVE-2026-89425 (HIGH) | core DoS | `UTF8DataInputJsonParser` — parsing from a `DataInput` |
| GHSA-p6pp-m3f8-5c89 / CVE-2026-89407 (HIGH) | core ReDoS | `NumberInput.looksLikeValidNumber` — string → number coercion |
| GHSA-cxp5-3px4-pw24 / CVE-2026-91777 (HIGH) | databind DoS | forward-reference completion — object identity |
| GHSA-wv8q-qhhj-9h54 / CVE-2026-91776 (HIGH) | databind DoS | unknown raw type ids — polymorphic typing |
| GHSA-q4xh-88c3-wmh7 / CVE-2026-68497 (HIGH) | databind DoS | `Duration` / `XMLGregorianCalendar` parsing |
| GHSA-gx83-3vf8-gh7j / CVE-2026-83557 (MODERATE) | databind | `DefaultBaseTypeLimitingValidator` denylist — default typing |
| GHSA-wjgm-6hv5-3cvf / CVE-2026-19032 (MODERATE) | databind | `java.nio.file.Path` deserialization |

**Exposure in the library is nil, measured:** the grep over the library's `src/main` for `JsonTypeInfo`,
`JsonIdentityInfo`, `activateDefaultTyping`, `PolymorphicTypeValidator`, `XMLGregorianCalendar`,
`javax.xml.datatype`, `DataInput` and `java.nio.file.Path` returns **0 files**, and its one parse site is
`HttpOpaClient`'s `readTree(byte[])` of the configured OPA's response. **Split by ownership, the item-9 rule:** the
`tools.jackson` pin in `libs.versions.toml` is **ours** — it is what `opa-abac-core` resolves and publishes — so
it moved to **3.1.7** in the 1.4.0 cut (the sweep's hits on `:opa-abac-core` went 7 → 0). The modules that import
the Boot BOM (spring-security, spring-data, keycloak-directory, the starter, the examples) still resolve Boot's
3.1.5 / 2.21.5, like every Boot adopter. **Same action as the Tomcat trio:** bump `springBoot` when a 4.0.x patch
manages Jackson ≥ 3.1.7 / 2.21.7 and Tomcat ≥ 11.0.25, re-run the sweep, and re-align the `jackson` pin with
Boot's managed version.

---

## 11. A self/descendant re-parent answers 500 — map `AncestorResolutionException` (found 2026-09-11)

**Found by** the TAG-GATED-CREATE security review (pre-existing, outside that slice's diff — on the
path the slice gates). `PUT /api/v1/catalogs/{c}/categories/{id}` with `parentId` = the category
itself (or one of its descendants) by any WRITE holder: the update gate passes, the placement gate
passes, the same-catalog check passes, and `CatalogHierarchyService.reparentCategory` →
`HierarchicalPathMaintainer.computeNewSelfPath` throws `AncestorResolutionException("… under its own
descendant")`, which no `@ExceptionHandler` maps — Spring's default **500** (the transaction rolls
back; no cycle is committed). **Fix:** map it in `ApiExceptionHandler` to a `409`/`422` problem
body with a vocabulary code, or pre-check self/descendant before `reparentCategory`; pin with an IT.

## 12. No request-body bound at the gateway or the app (noted 2026-09-11)

**Noted by** the same review: APISIX answers 401 for a 5 GB `Content-Length`, and neither the
routes nor Spring set a body limit, so an authenticated caller can post a very large body; since
ADR 0034 the raw tag map reaches OPA before dictionary validation (a 20k-key / 200-deep map evaluated
without error — no 5xx, one heavier OPA round-trip). Pre-existing surface. **Fix shape:** a
`client_max_body_size` on the catalog route (APISIX `client-control`/nginx config) and
`spring.servlet.multipart`/`server.max-http-request-header-size`-style bounds where they apply; pin
with a gateway cell (413).

## 13. The built-in ancestor resolvers still classify their own SQL failures as "degrade" (noted 2026-10-05)

**Left by** ENGINE-ERRORS ([[0037-indeterminate-decision-distinct-from-deny|ADR 0037]] §7, deliberately).
`LtreeAncestorResolver` and `RecursiveCteAncestorResolver` wrap a data-access failure into
`AncestorResolutionException`, which every consumer degrades to a direct-grant-only decision — the same
wrap as a cycle or a broken link, though an outage is "could not decide", not a data answer. An adopter's
*own* source SPI can already opt in (the resolvers rethrow a `DecisionIndeterminateException`); the
built-ins do not. Rare in practice: the leaf resolve fails first when the database is down, and that stays a
deny (ADR 0013). **Fix shape:** split a data-access failure (`DataAccessException`) into a new
`AncestorUnavailableException extends DecisionIndeterminateException`, keep cycles / breaks / depth as
`AncestorResolutionException`; one test per site.

## 14. A root-type list still answers an empty 200 when its base-scope source is down (noted 2026-10-05)

**Left by** ENGINE-ERRORS (ADR 0037 §3a, a documented blind spot). `GET /api/v1/catalogs` is scoped by a
`GovernedScopeResolver` and, in the example, a supervised-scope client — base-scope SPIs whose contract is
*fail closed to empty, never throw* (mx-1ce7d5). When the user-service behind them is down they answer an
empty scope, and `CatalogListAuthorizer` returns an empty 200 before any role lookup or OPA call — or, for
a member who also supervises when only the supervised source is down, a silently **membership-only** 200:
fail-closed, but the same "you may see nothing" / partial-page lie ADR 0037 removed from the other lists
(the review ranked this the first of 13–15 to schedule). **Fix shape:** amend the
base-scope SPI contract so an outage throws a `DecisionIndeterminateException` subtype (the example's
`HttpGovernedScopeResolver` / `SupervisedScopeClient` opt in), keeping "authoritatively empty" as `List.of()`;
an IT + the resilience matrix's stub can prove it.

## 15. The user-service's "is this role assignable" policy call answers 422 on an outage (noted 2026-10-05)

**Left by** ENGINE-ERRORS (out of its mechanism). `RoleAssignableClient` in the example user-management
service queries the policy engine through its own `RestClient` (`/v1/data/role/assignable`), not through
`OpaClient`, and returns `false` on any failure — so an engine outage reads as "not assignable" (422). The
same lie class, outside the `OpaClient` contract. **Fix shape:** route it through `OpaClient` (a decide on
the `role` document), or classify its failures into `PolicyEngineException` itself and let the base advice
answer 503.

## 16. Measure the OPA breaker's defaults under an OPA kill (noted 2026-10-05)

**Left by** the ENGINE-ERRORS review. Since 1.4.0 the OPA breaker opens on a real outage for the first time
(ADR 0037 §4): with the defaults (`failure-threshold` 5, one retry, `open-duration` 10 s) about three
fast-failing requests open it (five for timeouts, which are not retried under the default 5 s timeout), and every OPA-backed call answers `CIRCUIT_OPEN` (503) until a half-open probe succeeds —
up to 10 s after a sidecar that restarted in a few hundred milliseconds is back. The defaults were kept and
documented (maintainer decision); nobody has measured them. **Fix shape:** one load ceiling (the ADR 0021
host-run harness) with OPA killed and restarted mid-run, reading the 503 window against the restart time;
then decide whether the OPA edge wants its own shorter `open-duration` default.

## 17. A list with an ALLOW_ALL residual and a subtree widening shows only the subtree — ✅ FIXED 2026-10-05 (ENGINE-ERRORS branch, its own commit)

**Found by** the ENGINE-ERRORS review, while writing an I6 contrast cell — **pre-existing** on `main` since the
4-arg/paged `findAuthorized` (June 2026), not caused by that slice. `AbacQueryService.authorizedSpec` composes
`scope.and(tagResidual.or(subtreeSpec))`; an `ALLOW_ALL` residual is `Specification.unrestricted()`, whose
predicate is `null`, and Spring Data JPA's composition returns the *other* side when one is null — so
`ALLOW_ALL OR subtree` becomes just the subtree. Fail-closed (rows go missing, nothing extra shows), but wrong:
a catalog member with an unconditional role who also supervises another catalog sees only the supervised one;
an inheritable-grant list with an unconditional direct residual sees only the subtree. **Fix shape:** skip the
OR when the residual is `ALLOW_ALL` (or map ALLOW_ALL to an explicit `cb.conjunction()` and re-verify every
composition), pinned by a Testcontainers cell; then extend `CatalogListOutageIT`'s contrast cell to assert both
ids. **Done:** `authorizedSpec` skips the OR for an `ALLOW_ALL` residual; `HierarchyListFilterIT` I9 (scope D,
widening on C → D's rows; it answered `[]` before the fix) and the I6 contrast cell (both catalogs, count 2).

## 18. The example HTTP clients accept an invalid base URL (noted 2026-10-05)

**Left by** the ENGINE-ERRORS review (pre-existing, example-only; the library's sibling was fixed). The catalog
example's `HttpRoleDefinitionSupplier`, `TagDefinitionClient`, `SupervisedScopeClient` and
`HttpGovernedScopeResolver` only strip a trailing slash; `catalog.user-service.base-url=localhost:8080` makes
`HttpRequest.newBuilder` throw on every call — the role supplier's throw is outside the family, so every
protected request answers 403 (the lie ADR 0037 removes), and the two scope clients' "never throws" promise
becomes a 500. **Fix shape:** the same startup validation as `OpaClientConfig` in each constructor (no value
echoed).

## 19. An e2e cell for the mixed catalog page — a member of A who supervises B — ✅ SHIPPED 2026-10-05

**Left by** the item-17 fix. The supervised-scope matrix covers a pure supervisor (E1/E2), an outsider (E3), and a
dual hat on **one** catalog (E9 — supervised `S \ M` is empty, so no widening runs). No cell lists the mixed page —
member of catalog A, supervisor of catalog B — the one shape that composes a residual with the subtree widening,
so the rig never exercised what item 17 broke and fixed. **Fix shape:** a persona (or a seed on an existing one)
that is a member of one catalog and supervises another, under a role whose `filter` compiles unconditional (the
item-17 trigger); `GET /catalogs` must list **both** ids, A stamped `member` and B stamped `supervised`, and the
count must be exactly two (assert the cut, not the shape). Add it to `supervised-scope-matrix`, keep
`check-collection-conformance.py` clean, and run it on the rig (`ENABLE_OIDC=1 ENABLE_USER_SERVICE=1`).
**Done:** `supervised-scope-matrix` **E11**. `sup-victor` (nobody reports to him, so no other reach moves) is bound
in-collection, after E2, as `owner` of a sixth fixture, `Sup Victor Co` (`eeee…00a0`, its team seeded empty);
**E11b** asserts his page is exactly `{Sup Victor Co, Sup Erin Co}`, `count: 2`, the member row `member` with
`update:true` and the supervised row `supervised` and view-only. **Falsifier, measured:** against a catalog image
built from `24bee89` (main just before the item-17 fix) only E11b fails — one row, `count: 1`, the member row
missing — and the other 46 assertions stay green; on the rebuilt `main` image the whole matrix is green.

## 20. `opa.abac.enabled=false` silently ungated every `@OpaPreAuthorize` — ✅ FIXED 2026-10-07 (ADR 0038)

**Found** 2026-10-03 while planning the MCP-auth library extraction: a downstream adopter that ships
`opa.abac.enabled=false` had to drop the annotation for explicit gate calls. The master switch gates
`OpaAbacAutoConfiguration` as a whole, so off removed the method-security advisor too and every annotated
method ran with **no decision**. There was no error and no log, and the property was undocumented.
Confirmed on `4b6c474` by an `ApplicationContextRunner` test (on: denied; off: the method returned).
**Done** ([[0038-disabled-starter-never-ungates-declared-gates|ADR 0038]], 1.5.0): off plus any gated method fails
startup, naming each `Type#method`, unless `opa.abac.allow-ungated-methods=true` acknowledges it (then a WARN
names them). Detection is the advisor's own pointcut. `OpaAbacDisabledAutoConfigurationTest` pins 12 cells
(interface declarations, a JDK-proxied bean judged by its target, a lazy bean, the rig's env-var form).
`UnguardedBootIT` pins that the real catalog refuses to start unacknowledged and names its controllers and
`TagDecisionGate`. `deploy.sh`'s unguarded branch and the user-service's standalone default set the
acknowledgment.

## 21. A supported `tools/list` roster installer — waiting on java-sdk #578 (left by MCP-AUTH-LIBRARY, 2026-10-10)

**Left by** [[MCP-AUTH-LIBRARY]] ([[0036-mcp-auth-library-module|ADR 0036]] §5). `opa-abac-mcp` ships the roster
**decision** (`ToolRosterFilter`), but the only way to install it on MCP SDK 2.0.x is the example's
`RosterFilterInstaller`, which reflects into two SDK-private fields — never shipped in a published jar. Adopters copy
it. **Fix shape:** when java-sdk #578 (a supported per-caller `tools/list` seam, milestone 2.2) ships, add a
supported installer to the module in a minor release and retire the example's reflective one. Blocked upstream.

## 22. Identity from the MCP transport context, not the thread (left by MCP-AUTH-LIBRARY, 2026-10-10)

**Left by** [[MCP-AUTH-LIBRARY]] (ADR 0036 §4). Every wrapper reads the caller from `SecurityContextHolder` and the
request attributes on the thread the handler is invoked on — proven for all four server configurations on Spring MVC,
but it rests on Spring AI invoking handlers on the request thread (`immediateExecution(true)` for the sync servers),
and it is why WebFlux fails startup. The planned successor carries the identity in the SDK's `McpTransportContext`;
Spring AI's transport auto-configuration exposes no context-extractor hook for it (2.0.0). **Fix shape:** open the
upstream Spring AI issue asking for that hook; adopt it in the module when it exists (and lift the WebFlux refusal).
The async wrappers' **labelling** read is the same class: `ToolFailureRecord` is read from the thread that *emits* the
result, so a body completing on a thread bound to another request could mislabel that request's error (error to error
only — never a success). Capturing the request at `apply` would close it once the identity carrier moves.

## 23. `MemoizingRoleDefinitionSupplier` keys its request memo per class, not per instance (noted 2026-10-10)

**Noted by** the MCP-AUTH-LIBRARY part-0 review (layer 2), which fixed the same shape in the slice's own two memos
(`MemoizingPrincipalCeilingSupplier`, `TurnScopedCapabilityCache` — per-instance attributes since `5c02a4f`) but left
this one alone: it is pre-existing `opa-abac-spring-security` code outside the slice boundary. Two decorated
`RoleDefinitionSupplier` beans in one application would read each other's memoized answers for the same key within a
request — cross-**supplier**, never cross-caller. Low: the starter wires one. **Fix shape:** key the request attribute
on the decorator instance (the slice's fix), with a two-decorators-one-request test.

## 24. Tool-gate startup-verifier and agent-tool runner hardening (left by the MCP-AUTH-LIBRARY layer-3 review, 2026-10-10)

**Left by** the [[MCP-AUTH-LIBRARY-REVIEW|MCP-AUTH-LIBRARY review]] — its terminal round (3) was a no-fix round by the
loop rule, so these stayed out of the branch. None of them can fail open; each is a message, a test or a doc gap.

- **Step 2 certifies the binding, not the passage.** A `registerSingleton` list (never post-processed) whose element
  is hand-gated to the application's authorizer for its *own* name, with the tool **undeclared**, passes steps 2 and 3
  and is served — every call then denies `tool-undeclared`. Fail-closed, but the "a never-post-processed list fails
  startup" promise holds only for an absent or mis-bound gate. **Fix shape:** step 2 also requires the element's name
  in the post-processor's gated set.
- **A `null` `tool` component** in a hand-built specification fails startup with a bare NPE (the post-processor's
  `toolName`, and the record patterns' `tool.name()`) instead of the verifier's named message. **Fix shape:** a
  null-tool arm that throws the named `IllegalStateException`.
- **The prototype-authorizer case pins one list only**, so it cannot observe that the installed instance is kept
  *across* lists (a "re-resolve on every list" mutant fails closed but survives). **Fix shape:** a second list in
  `PrototypeAuthorizerDeclared`.
- **Docs for a non-singleton `ToolCallAuthorizer`:** pre-gating can never match the instance the starter installed, so
  every pre-gated element is wrapped again with a WARN — true and harmless, but unstated in ADR 0036 §13 and the guide.
- **`run-agent-tool-matrix.sh`:** an operator who overrides only `OPA_HEALTH` moves the health wait but not the
  schema probe (`OPA_URL`), and the timeout message then blames the policy — name the probed URL in the error (or
  default `OPA_URL` from an explicit `OPA_HEALTH`); `wait_opa` / `wait_mcp` call `curl` without `--max-time`;
  `restore_rig` recreates the MCP pod even on an exit before any drill.

## 25. RFC 8693 token exchange at the MCP server — the successor to the forwarded bearer (left by GATEWAY-AUDIENCE-BINDING, 2026-10-29)

**The gap.** `example-mcp-server` forwards the caller's own bearer to the catalog API in-network. Under ADR 0035
that token was issued for the gateway's one audience, which the catalog shares, so it is a documented deviation and
not a confused deputy. A strict reading of the MCP authorization spec still forbids it: a server *"MUST NOT pass
through the token it received"*.

**Fix shape** (its own slice):
- per-resource audiences — one for `/mcp`, one for the catalog API;
- a confidential exchange client in the realm, with Keycloak's token-exchange configuration;
- an exchange step in the example's `CatalogApiClient`: a catalog-audience token minted per call, carrying the
  actor;
- the failure classes pinned — exchange refused, exchange outage, a narrowed scope.

The gateway's `match_with_client_id` binding would then become a per-route audience. See
[[0035-audience-bound-gateway-tokens|ADR 0035]] §The documented deviation, and [[AGENT-TOOL-AUTHORIZATION]]
§MCP OAuth discovery.

## 26. A library seam for RFC 9728 protected-resource metadata — at its second consumer (left by GATEWAY-AUDIENCE-BINDING, 2026-10-29)

**The gap.** The document's contract lives in example code (`example-mcp-server`'s `oauth` package): off = `404`,
half or malformed = startup failure, never request-derived, exactly two paths. An adopter of `opa-abac-mcp` who wants
discovery copies it. Spring Security 7's `OAuth2ProtectedResourceMetadataFilter` is not a substitute: it matches every
sub-path, presets `resource` from the request's `Host`, and answers whenever installed.

**Fix shape:** when a second consumer appears — ADR 0036's incubating stance — move the properties, the validated
document and the two-path endpoint into `opa-abac-mcp` behind an opt-in property, with the example's tests (U1–U6) as
the module's.

## 27. The MCP transport's error bodies carry a full stack trace (found by QA E13) — ✅ FIXED 2026-10-29 (GATEWAY-AUDIENCE-BINDING branch)

**The gap.** Spring AI 2.0.1's `WebMvcStreamableServerTransportProvider` answers its transport errors by serializing
the whole `McpError` object as the body — `stackTrace` (117 frames on the rig, framework classes plus one of this
app's), `cause`, `suppressed`, `localizedMessage`, roughly 29 KB:
- `400` "Invalid Accept headers" — a `POST /mcp` without both `application/json` and `text/event-stream`;
- `404` "Session not found" — a stale `Mcp-Session-Id`.

Claude Code 2.1.286's first post-login request hit the first of these (it recovered on its own). Only an
**authenticated** caller sees it: the gateway answers a token-less request `401` first. So this is a low-severity
information disclosure (CWE-209), not an auth bypass.

**Fixed** by `example-mcp-server`'s `McpErrorJsonMixin`: a Boot `@JacksonMixin(McpError.class)` that ignores
`stackTrace`/`cause`/`suppressed`/`localizedMessage`. The body is now `{"jsonRpcError":{…},"message":"…"}`. It is
pinned by U10 (`McpTransportErrorBodyTest`, both statuses) and on the rig by the agent matrix's E17. **Still open:**
reporting it upstream to Spring AI. The library module needs the same treatment if `opa-abac-mcp` ever ships a
transport.

## 28. The four demo tools declare no MCP annotations, so hosts label them destructive (found by QA E13) — ✅ FIXED 2026-10-29 (GATEWAY-AUDIENCE-BINDING branch)

**The gap.** `@McpTool`'s `annotations` default to `readOnlyHint=false`, `destructiveHint=true`,
`idempotentHint=false`, `openWorldHint=true` (`javap -v`, spring-ai-mcp-annotations 2.0.1). The example's four tools
are reads and set none of them, so Claude Code lists every one as **"destructive · open-world"**. A host may ask for
approval on each call, or a reviewer may read the demo as handing an agent write tools.

**Fixed:** the four tools carry `@McpTool.McpAnnotations(readOnlyHint = true, destructiveHint = false,
idempotentHint = true, openWorldHint = false)`. U9 (`McpToolSurfaceTest`) reads them off every specification list
the context serves, and the agent matrix's E10 roster cell reads them back through the gateway. The guide says the
hints are advisory.

## 29. Refresh rotation signs out a second console tab, and races the gateway's own session renewal (found by the slice review, 2026-10-29)

**The gap.** The realm rotates refresh tokens (ADR 0035 §7), and that has two consequences no runner exercises:
- **The demo SPA's single-flight `freshUser()` is per tab.** Tokens live in per-tab `sessionStorage`, and every tab
  sits in one Keycloak client session. Once one tab refreshes, a second tab holding an older refresh token
  answers `invalid_grant` ("Stale token") and is signed out.
- **The gateway's own browser-flow session renewal can race.** On an `ENABLE_SPA=0` rig, two parallel requests on an
  expired APISIX session can present the same refresh token.

Both follow from Keycloak 26.3.2's measured reuse semantics. Neither is measured on the rig.

**Fix shape:** a cross-tab lock for the SPA (Web Locks or a `BroadcastChannel` sharing the renewed user), and a
measured browser-flow drill. Or scope rotation to the public clients that need it (`catalog-spa`,
`catalog-mcp-host`) as a client attribute instead of realm-wide, and re-measure.

---

## Related

- [[SPA-CHALLENGE-UX]] — the slice these came out of
- `docs/code-review/SPA-CHALLENGE-UX-REVIEW.md` — the three-round record, incl. the two structural
  mitigations: **prove a test by mutating the code it guards**, and **wire a gate to the write path
  it polices**
