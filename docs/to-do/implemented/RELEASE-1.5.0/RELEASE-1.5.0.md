---
tags:
  - status/done
  - type/project
  - area/release
---

# RELEASE-1.5.0 — `opa-abac-mcp` (incubating), fail-closed disabled starter, and Boot 4.0.10

> **Status: the cut of 2026-12-11.** Main has been on `1.5.0-SNAPSHOT` since the 1.4.0 cut (2026-10-05).
> This release adds the **7th published coordinate** (`opa-abac-mcp`, incubating — ADR 0036), closes a
> startup fail-open when `opa.abac.enabled=false` meets `@OpaPreAuthorize` (ADR 0038), updates the
> gateway-trust documentation to name audience binding (ADR 0035), and bumps the Spring Boot baseline to
> **4.0.10** (closing backlog item 10 — 0 OSV advisories). The runbook is
> [`RELEASING.md`](../../../../RELEASING.md); the previous cut's record is [[RELEASE-1.4.0]].

## 1. What is actually in this release

The **six** published libraries and the BOM (**seven coordinates total**):
`dev.dmitriikonovalov:opa-abac-{core, spring-security, spring-data, keycloak-directory, mcp, spring-boot-starter}`
plus `opa-abac-bom`. Library `src/main` since `v1.4.0` is **46 files, +3,390/−12**, spanning three slices
(full adopter-facing detail and upgrade notes in [`CHANGELOG.md`](../../../../CHANGELOG.md) `[1.5.0]`):

- **Disabled starter fails closed (ADR [[0038-disabled-starter-never-ungates-declared-gates|0038]], PR #136):**
  with `opa.abac.enabled=false` and any bean method carrying `@OpaPreAuthorize`, context startup now fails
  with an `IllegalStateException` naming each method unless `opa.abac.allow-ungated-methods=true` is set
  explicitly (in which case startup succeeds with a WARN). `OpaMethodSecurityConfiguration.opaPreAuthorizePointcut()`
  is now public.
- **New incubating module `opa-abac-mcp` (ADR [[0036-mcp-auth-library-module|0036]], PR #139):**
  the agent tool-call authorization gate extracted from `example-mcp-server` into a published library module
  (in `opa-abac-bom`), auto-configured by `OpaMcpAutoConfiguration` when `opa-abac-mcp` + Spring AI's MCP
  server are on the classpath. Gates all four MCP Java SDK 2.0.x tool-specification types (sync/async ×
  stateful/stateless), adds `PrincipalCeilingSupplier`, `opa.abac.mcp.identity.agent-clients`
  (`tool-gate-actor-required`), wrap-time bidirectional `ToolRegistry` verification, and tool-gate input
  schema v1 (`input.environment.schema = "opa-abac.mcp.tool-gate/v1"`). Depends on `mcp-core` 2.0.0 and on
  no Spring AI artifact; supported on Spring Boot **4.0.x and 4.1.x** (both tested in CI).
- **Gateway-trust posture documentation (ADR [[0035-audience-bound-gateway-tokens|0035]], PR #143):**
  the `opa.abac.subject.trust-forwarded-jwt` property javadoc, `ABAC-AUTHORIZATION.md`, `README.md`, and the
  adopter prompt now explicitly name all four gateway checks (signature, expiry, issuer, and audience). No
  library runtime behavior changed.
- **Dependencies:** Spring Boot baseline moves **4.0.8 → 4.0.10** (`springBootCompat` **4.1.1 → 4.1.3**),
  re-aligning `opa-abac-core`'s Jackson 3 pin (**3.1.7 → 3.1.8**) with Boot's managed `jackson-bom`.

**Since 1.4.0, not published (examples / rig / docs):**
- `GATEWAY-AUDIENCE-BINDING` rig & example work (PR #143, ship-moved in PR #144): APISIX 3.19.0,
  `claim_validator.audience` + `valid_issuers` replacing the Lua issuer guard, RFC 9728 OAuth discovery in
  `example-mcp-server`, `catalog-mcp-host` public PKCE agent client, refresh-token rotation + SPA single-flight
  refresh, `McpErrorJsonMixin` (backlog 27) and MCP tool annotations (backlog 28).
- Spring AI **2.0.1** bump for `example-mcp-server` and starter tests (PR #141).
- `run-resource-resolution-matrix.sh` ADR 0034 fixture rebinding (PR #142).
- List-filter SQL volume benchmark (PR #138) and system-wide roles planning research (PR #137).

### Compatibility

Source- and binary-compatible with 1.4.0. Two opt-in / operational upgrade notes in `CHANGELOG.md`:
1. Deployments setting `opa.abac.enabled=false` while keeping `@OpaPreAuthorize` methods now fail startup
   unless `opa.abac.allow-ungated-methods=true` is set (ADR 0038).
2. Adopters of `opa-abac-mcp` 1.5.0 should deploy the v1-aware `agent_tools.rego` alongside the jar (ADR 0036).

## 2. Decisions already taken

- **Version 1.5.0**, as ADRs 0036 and 0038 planned: new published module + startup safety behavior change.
- **Spring Boot `4.0.10` + Jackson `3.1.8` (`springBootCompat` `4.1.3`) included in this cut** (maintainer,
  2026-12-11): closes all 18 OSV advisories from Boot 4.0.8 and closes backlog item 10 cleanly in one shot.
- **`opa-abac-mcp` joins the published allow-list** as the 7th coordinate (6 jar modules + BOM), marked
  incubating per ADR 0036.
- **No separate pre-publish live rig rerun required:** no runtime code changed after PR #143's full
  three-rig e2e run (787 assertions, 0 failed + agent matrix E1–E17 110/0 + SPA smoke 4/4 + QA E13 real
  Claude Code login) except the Boot patch bump verified by the full uncached unit/IT + Testcontainers build
  and the Boot 4.1.3 compat test run.
- **The quiet-host perf re-run still does not gate a release**, as for 1.1.0–1.4.0.

## 3. Pre-flight — every gate green (2026-12-11)

- [x] `./gradlew clean build --no-build-cache --no-daemon` on the release tree (`VERSION_NAME=1.5.0`,
      Spring Boot `4.0.10`, Jackson `3.1.8`): **BUILD SUCCESSFUL in 3m 4s**, `61 actionable tasks: 61 executed`,
      **0 `FROM-CACHE`**. JUnit XMLs sum to **1,537 tests, 0 failures, 0 errors** (2 skipped:
      `OpaMcpReactiveGuardTest`, which requires `-PwithWebflux` — proven by CI):
  - `opa-abac-core`: 148
  - `opa-abac-spring-security`: 258
  - `opa-abac-spring-data`: 154
  - `opa-abac-keycloak-directory`: 8
  - `opa-abac-mcp`: 152
  - `opa-abac-spring-boot-starter`: 159 (2 skipped without `-PwithWebflux`)
  - `example-catalog-management-service`: 296
  - `example-user-management-service`: 260
  - `example-mcp-server`: 102
- [x] Boot 4.1 compat line (`-PspringBootLine=compat`, Boot `4.1.3`):
      `:opa-abac-mcp:test :opa-abac-spring-boot-starter:test :example-mcp-server:test` **BUILD SUCCESSFUL in 25s**.
- [x] `opa test infra/opa/policies`: **459/459 PASS** (OPA 1.10.1).
- [x] `example-demo-ui`: `npm run lint` clean; `vitest` **72/72 PASS**.
- [x] Verification-layer lints: `check-shell-guards.py` (**28 scripts clean**),
      `check-collection-conformance.py` (**18 collections clean**).
- [x] Live e2e (PR #143 on `2c8817a`; `#144` was docs-only): three-rig newman suite **787/0**, agent matrix
      E1–E17 **110/0**, SPA smoke **4/4**, QA E13 real Claude Code login.
- [x] CI on `main` (`440d62f`): all five checks green.

## 4. Pre-publish sweeps (delta since 1.4.0)

- [x] **Secret scan** over added lines of `git diff v1.4.0..main` (excluding `docs/`, `.mulch/`, `*.md`;
      9,469 added lines scanned): **0 real hits** (9 expected test/demo/shell-variable false positives:
      `auth.test.ts` mock tokens, `CatalogToolGateTest` fake bearer string, `init-routes.sh` `/dev/urandom`,
      Postman runner demo client secrets).
- [x] **CVE sweep** (`./gradlew -q -I scripts/checks/osv-resolved.init.gradle.kts printResolvedRuntime | python3 scripts/checks/osv-sweep.py`):
  - Before the Boot bump (`4.0.8`): 195 resolved coordinates, 18 hits across Boot-BOM-importing modules
    (7 Jackson 2.21.5 + 7 Jackson 3.1.5 + 4 Tomcat 11.0.24, including `GHSA-f525-44xv-f2qj` /
    `CVE-2026-65637`); `:opa-abac-core` had 0 hits.
  - After bumping to Spring Boot **`4.0.10`** + Jackson **`3.1.8`**: **193 distinct resolved coordinates
    across 9 projects — `CLEAN — no OSV advisory on any resolved coordinate` (0 hits)**. Backlog item 10
    closed.
- [x] **Zero-config fail-closed:** `OpaAbacAutoConfigurationTest` **64/64**,
      `OpaAbacDisabledAutoConfigurationTest` **12/12**, `OpaMcpAutoConfigurationTest` **43/43**,
      `OpaDirectoryAutoConfigurationTest` **4/4**, `OpaResolveMemoAutoConfigurationTest` **10/10**.
      A bare classpath with no `opa.abac.*` denies by default; `opa.abac.enabled=false` fails startup if any
      `@OpaPreAuthorize` gate exists; `opa-abac-mcp` fails startup if any required prerequisite is absent.

## 5. The cut — PR 1 (`release: 1.5.0`)

1. This PR:
   - `gradle.properties`: `VERSION_NAME=1.5.0`;
   - `gradle/libs.versions.toml`: `springBoot = "4.0.10"`, `springBootCompat = "4.1.3"`, `jackson = "3.1.8"`;
   - `CHANGELOG.md`: `[1.5.0] — 2026-12-11`, plus the *Dependencies* entry;
   - `ENGINEERING-BACKLOG.md`: item 10 marked SHIPPED;
   - this record.
2. **Signed dry-run** into `~/.m2/repository/dev/dmitriikonovalov/` with `/tmp/use-gpg-cmd.init.gradle.kts`
   (`RELEASING.md` §3): **exactly 7 coordinates**, no `example-*`.
   - Each of the **6 libraries** has a `.jar`, `-sources.jar`, `-javadoc.jar`, `.pom`, and `.module`;
     `opa-abac-bom` has `.pom` (`<packaging>pom</packaging>`, all 6 library modules managed at `1.5.0`) and
     `.module` (no jar).
   - Every artifact has a `.asc` signature (**`unsigned=0`**), and `opa-abac-core-1.5.0.pom.asc` carries
     **`hashed subpkt 33 (issuer fpr v4 D0B66BE9D0861ED9BAE711C1EDC25E3A289FE64E)`**.
   - `opa-abac-core-1.5.0.pom` declares `tools.jackson.core:jackson-databind:3.1.8`; `opa-abac-mcp-1.5.0.pom`
     declares `opa-abac-spring-security:1.5.0`, `io.modelcontextprotocol.sdk:mcp-core:2.0.0`, imports
     `spring-boot-dependencies:4.0.10`, and carries no Spring AI dependency.
3. Merge this PR (CI 5/5 green, including `-PwithWebflux` and `-PspringBootLine=compat` on Boot `4.1.3`),
   then **the maintainer publishes** from a clean checkout on the merged `main` commit:

   ```bash
   JAVA_TOOL_OPTIONS="-Djavax.net.ssl.trustStoreType=KeychainStore-ROOT -Djavax.net.ssl.trustStore=NONE" \
     ./gradlew publishAndReleaseToMavenCentral -I /tmp/use-gpg-cmd.init.gradle.kts --no-configuration-cache --no-daemon
   ```

   Watch the Portal's **Deployments** tab (expect 8 of 8 components validated: the 7 coordinates, with the BOM
   listed both as its `.pom` and `.module`). If the uplink crawls (< ~500 KB/s), upload
   `build/publish/dev.dmitriikonovalov-1.5.0-*.zip` via `RELEASING.md` §4a.

## 6. PR 2 (`release: open 1.6.0-SNAPSHOT + 1.5.0 README updates`)

1. `git tag v1.5.0` on the released `main` commit, then `git push origin v1.5.0`.
2. `gradle.properties`: `VERSION_NAME=1.6.0-SNAPSHOT`.
3. **README sync:**
   - move the status headline and BOM snippet to `1.5.0` (and list `opa-abac-mcp` among the published coordinates);
   - add / date the `1.5.0` release summary;
   - reconcile the proof-point callouts (unit/IT test total, `opa test` 459/459, ADR count, slice count).
4. Fill §7 below with the publish log (deployment ID, upload time, Portal publish confirmation).

## 7. The publish log (2026-12-11) — what actually happened

- **Release PR merged:** [#145](https://github.com/Void3110/spring-boot-starter-opa-abac/pull/145), squash-merged
  as `27e5ce4`, with all five CI checks green on both the PR and `main` (run `48779527423`).
- **Uplink probe:** a 5 MB POST to `https://speed.cloudflare.com/__up` uploaded at **4.71 MB/s** (`http=200`,
  `1.11 s`), well above the ~500 KB/s threshold (`RELEASING.md` §4a).
- **Publish (attempt 1 — succeeded):** ran from `main` @ `27e5ce4` with `GRADLE_USER_HOME="$HOME/.gradle"`,
  the macOS keychain truststore (`JAVA_TOOL_OPTIONS`), `-I /tmp/use-gpg-cmd.init.gradle.kts`,
  `--no-configuration-cache`, and `--no-daemon`. Uploaded as `AUTOMATIC`, deployment
  **`ba7a8d9a-cb2f-4ada-aa9a-3212a0ebca52`**, validated and moved to `PUBLISHING` with `errors: {}`:
  **BUILD SUCCESSFUL in 15 s**.
- **PUBLISHED** (Portal, 2026-12-11): deployment `ba7a8d9a-cb2f-4ada-aa9a-3212a0ebca52`, **8 of 8 components
  validated** (all 7 coordinates, with `opa-abac-bom` listed both as `pom` and module). Verified all 7 POMs
  live (`HTTP 200`) on `repo1.maven.org`, including the new `opa-abac-mcp:1.5.0`.
- **Tagged:** `v1.5.0` pushed on `27e5ce4`.

## Not in this release

- Backlog items 11–18, 21–26, 29 (including RFC 8693 token exchange at the MCP server, a library seam for
  RFC 9728 metadata, and realm-wide refresh-rotation caveats).
- Phase 8 (ReBAC-in-Rego), Phase 11 (Keycloak capability projection), system-wide roles, the quiet-host perf
  re-run.

## Related

- [[RELEASE-1.4.0]] — the previous cut, and the shape this note follows
- [[MCP-AUTH-LIBRARY]] · ADR [[0036-mcp-auth-library-module|0036]]
- ADR [[0038-disabled-starter-never-ungates-declared-gates|0038]]
- [[GATEWAY-AUDIENCE-BINDING]] · ADR [[0035-audience-bound-gateway-tokens|0035]]
- [`CHANGELOG.md`](../../../../CHANGELOG.md)
- [[ENGINEERING-BACKLOG]] — item 10 closed
- [`RELEASING.md`](../../../../RELEASING.md)
