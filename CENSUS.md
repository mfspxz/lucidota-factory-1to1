# FACTORY 1:1 — CENSUS v2 (evidence)

Census v1 run: 2026-12-05 (organelle build system only).
Census v2 run: 2026-12-05, widened on the operator's correction (~16:14 PST:
"ur missing half the factory, praxis, ken code, REA, all derivatives").
Method: estate records first (factory-takeover-2026-11-24/, capability
registry, component READMEs/MANUALs, skills, campaign closure records), then
local git state read directly, then GitHub state verified through the
vault-PAT connector route
(`~/workspace/custom-connectors/custom.github/bin/github_api.py`, auth-check:
login `mfspxz`, HTTP 200). Tree-sha comparison is the match test: remote
branch tree sha vs local `HEAD^{tree}`.

## What v1 missed, and why

The v1 brief scoped "the factory" to the Rust organelle build system — host,
surfaces, governor, dispatch, event bus, and their immediate tooling (15
components). The operator's factory is wider. It also includes:

- **PRAXIS** — the permanent engineering-knowledge / operational-hygiene
  programme (PRAXIS × JANITOR) whose graph, context resolver, preservation
  gate and DOOMSDAY activation machinery live in `~/workspace/praxis-janitor/`.
- **The KEN code** — the ken skill (Ken Thompson working method), installed
  by operator order 2026-12-04; its six-step loop is also embedded as §9 of
  the REA lab constitution. There is no separate KEN code tree; the skill
  *is* the code (see its SOURCES.md, quoted in component 17).
- **REA** — the reverse-engineering lab: two completed campaigns, the
  recreation programme, the pinned upstream REA source, the npm runtime,
  the estate's MCP connector for it, and the engine prefix (Ghidra, JADX,
  apktool, Kuna, …) installed under its sandbox.
- **All derivatives** — every tree estate records identify as derived from,
  built on, or composed from the factory and organelles: Sun Eater (v1
  excluded it as a mere "consumer"; the operator counts derivatives in),
  the Exchange, Civic OS, SkidZ, canon, the kernel-bench/graphapp engine
  that is composed into the dispatcher, and the REA recreation trees
  (GTA2, Postal 2), which have their own GitHub carries.

**Headline v2: of 29 components, 11 can be grabbed 1:1 today (at HEAD /
pin level); 18 are gaps. 2 further candidates are UNRESOLVED (listed
separately, not counted). The factory's core remains entirely inside the
gap set, and v2 adds PRAXIS, the REA lab tree and the REA connector to it.**

## Phase 1 — what the factory is (from estate records)

The factory is the estate's Rust organelle system: the organelle host +
surfaces (surface-mcp / surface-rest / surface-unix) + the ~49 ref-*/guard
crates in the `organelles` workspace; the governor in the `wreck` workspace
(crate `wreck-governor`); the Dispatch Fabric; the `eventd` event bus; the
`factory-engine` job-claim engine; and their tooling (ledger, proof-ledger,
IX, sandbox, trufflepig, capability registry). The composed organism /
dispatcher is not a separate tree: it is the `dispatcher` binary in
`organelles/crates/guardwire-graph` (per the composed-organism skill,
generated from that source 2026-12-01). Around that core sit the PRAXIS
programme, the KEN discipline skill, the REA lab, and the derivative
systems enumerated below.

## Phase 1/2 table — v1 components (1–15, verdicts stand from v1)

Dirty notation: `M` = modified tracked files, `??` = untracked files, from
`git status --porcelain`. Verdicts: MATCH = remote tree sha == local HEAD
tree sha; DIVERGED = both exist, trees differ; ABSENT = no GitHub repo;
UNVERSIONED = not a git repo locally.

### Core

| # | Component | Local path | Local branch @ HEAD (tree) | Dirty | GitHub (mfspxz) | Remote branch @ head (tree) | Verdict |
|---|---|---|---|---|---|---|---|
| 1 | organelles (host, surfaces, guardwire-graph/dispatcher, ref-* crates) | ~/workspace/organelles | pipe-wave/ci-repair @ dc22387c59339e95c270bdeeb722271c03e6a29e (ed11beeadc18e10008cbd9a8ffcb9874ea685d32) | 60 (56 M, 4 ??) | lucidota-organelles | master @ 57cf62be0a3e26adad93f9486a59b417fea40331 (a810042d07f8c52de1cc768b8fac33cb9d75e476), pushed 2026-11-23 | DIVERGED — local branch does not exist on the remote; local tree also dirty |
| 2 | wreck (incl. wreck-governor) | ~/workspace/wreck | pipe-wave/ci-repair @ 7966ea1d694fb2224d4d2b3c2a6ff67933d14302 (35e66caeb770e00ae0953d2a3d4acc20ae24ffe4) | 13 (0 M, 13 ??) | lucidota-wreck | main @ 65e8fc3a4ca90bf033c8a0315325dfb4954a4c95 (bd1d2824edb6b2944d78c1b7b34330ccc962a881), pushed 2026-11-23 | DIVERGED |
| 3 | dispatch-fabric | ~/workspace/dispatch-fabric | master @ 13fd2ed34a3bbba5e44256e11fa5a217d837e20c (9bcaad720f7bef76763c72e140679476b81ecf42) | 1 (1 M) | lucidota-dispatch-fabric | master @ e36791d8951c865bd8ef4a8a0c9ea34b83c78332 (86d57b8c1577bb4fafc8e1068e3ee0fd79a08cd5), pushed 2026-11-21 | DIVERGED |
| 4 | eventd | ~/workspace/eventd | main @ acf1fcb890f83256fced167fb8178ccbeecd1862 (2c54527ae41686cd6d809427582885e48e23355a) | 14 (4 M, 10 ??) | lucidota-eventd | — | ABSENT — no GitHub repo, no local remote, tree dirty (not pushed: dirty) |
| 5 | factory-engine | ~/workspace/factory-engine | NOT A GIT REPO (its own CLAIMFIX-REPORT.md states this) | n/a | lucidota-factory-engine | — | UNVERSIONED — single-file Rust (src/main.rs) + live runtime state (queue.sqlite, worktrees/, engine.pid) |

### Tooling

| # | Component | Local path | Local branch @ HEAD (tree) | Dirty | GitHub (mfspxz) | Remote branch @ head (tree) | Verdict |
|---|---|---|---|---|---|---|---|
| 6 | ledger tooling (ledger.py) | ~/ledger | master @ d07008e2dac3019408d32fb569e1970146fa4535 (f0206a1a2140a30033cdbdc6a076e4f19c5c8b45) | 0 | lucidota-ledger (private, created v1 run) | master @ 88eb8c2fd41ddfae4f367d420787fd0cad573a95 (f0206a1a2140a30033cdbdc6a076e4f19c5c8b45) | **MATCH ✓ — pushed in the v1 run** (remote commit sha differs from local HEAD: the API-created commit sits on a bootstrap parent; the TREE is identical, which is the 1:1 test) |
| 7 | ledger-rs (Rust port of ledger.py) | ~/workspace/ledger-rs | NOT A GIT REPO | n/a | lucidota-ledger-rs | — | UNVERSIONED |
| 8 | proof-ledger (`pl` claim-state tool) | ~/workspace/proof-ledger | master @ c7cab3185ce3114758fa7db81bf4d17067c743b3 (bcab60fdf0e5d031d9efa2305c75464faf7d5417) | 15 (4 M, 11 ??) | lucidota-proof-ledger | master @ fde0ab1e5830a951d3159038191261a658330e82 (f6e3ac7bae9466a769e3af45e746ec9c01b4d98f), pushed 2026-12-04 | DIVERGED |
| 9 | IX (ixrs) | ~/workspace/operation-ix/ix-rs (tree root: ~/workspace/operation-ix) | NOT A GIT REPO (no .git anywhere in operation-ix) | n/a | lucidota-ix, lucidota-operation-ix | — | UNVERSIONED |
| 10 | sandbox (estate sandbox facility, built 2026-12-05) | ~/workspace/sandbox | NOT A GIT REPO | n/a | lucidota-sandbox | — | UNVERSIONED |
| 11 | trufflepig (code-search tool) | vendored clone ~/workspace/eval/trufflepig | master @ 546dfcdf984110efc18ca658975d8045308da5fe (upstream https://github.com/usips/trufflepig) | 6 (vendored copy) | upstream repo (not mfspxz) | upstream @ same project | **VERIFIED-UPSTREAM ✓** — grab = clone upstream, checkout 546dfcdf984110efc18ca658975d8045308da5fe. Deployed binary on the VM: ~/workspace/bin/trufflepig (143,317,696 B) |
| 12 | capability-registry | ~/workspace/capability-registry | main @ 8016a94f5a65652bdf33cf4aa7a1dbac3e78bfb3 (11609c8693c40bfd9336c71c38cfbd87cb00062c) | 3 (2 M, 1 ??) | lucidota-capability-registry | — | ABSENT — no GitHub repo, no local remote, tree dirty (not pushed: dirty) |

### Supporting

| # | Component | Local path | Local branch @ HEAD (tree) | Dirty | GitHub (mfspxz) | Remote branch @ head (tree) | Verdict |
|---|---|---|---|---|---|---|---|
| 13 | watchtower (observability dashboard) | ~/workspace/watchtower | main @ b2fba773b5139e43f84b35d6dfe1e2bb46ab06b4 (d1941f31837c38fe3b31d00a5940e2295531c4cb) | 0 | lucidota-watchtower (private, created v1 run) | main @ f44d4777e68c7e61152c685f0d8e4439dbdec8e9 (d1941f31837c38fe3b31d00a5940e2295531c4cb) | **MATCH ✓ — pushed in the v1 run** (same bootstrap-parent note as #6) |
| 14 | manualforge (manuals/skill generator) | ~/workspace/manualforge | master @ 8fff37be77f3b4d5cd3729c3a18eeaa8253d6441 (5fddd2e2c9c99b354e43a11449f582e62ab37315) | 0 | lucidota-manualforge | master @ 8fff37be77f3b4d5cd3729c3a18eeaa8253d6441 (5fddd2e2c9c99b354e43a11449f582e62ab37315) | **MATCH ✓** (already) |
| 15 | ledger-graph (ledger graph view) | ~/workspace/ledger-graph | main @ 7485cbadc07b8e53ea582fe5c5433fb20ca4de7f (007021a37780165090c61a4d4c6c4ee36d25e9dc) | 0 | lucidota-ledger-graph | main @ 7485cbadc07b8e53ea582fe5c5433fb20ca4de7f (007021a37780165090c61a4d4c6c4ee36d25e9dc) | **MATCH ✓** (already) |

## Phase 1/2 table — v2 components (16–29, new this run)

### PRAXIS

| # | Component | Local path | Local state | Dirty | GitHub (mfspxz) | Verdict |
|---|---|---|---|---|---|---|
| 16 | PRAXIS × JANITOR (directives, PRAXIS graph build + sqlite/jsonl graph, context resolver, preservation-gate Rust crate, DOOMSDAY activation checker + hook state, janitor inventory) | ~/workspace/praxis-janitor | NOT A GIT REPO (no .git anywhere in the tree; 61 files, 13 MB) | n/a | — | UNVERSIONED — nothing to clone; the entire programme exists only on the estate VM |

Derivation/status evidence: PRAXIS-JANITOR-DIRECTIVE.md in the tree is the
programme's own charter (permanent infrastructure, operator order
2026-12-01); the tree carries working machinery, not just papers:
`build_praxis_graph.py` + `praxis-graph.sqlite`/`praxis-graph-nodes.jsonl`/
`praxis-graph-edges.jsonl`, `context_resolver.py`,
`preservation-gate/` (a Rust crate with Cargo.toml/Cargo.lock, src, tests),
`doomsday_activation_check.py` + `doomsday-activation/` (status + receipts).

### KEN

| # | Component | Local path | Local state | GitHub / upstream | Verdict |
|---|---|---|---|---|---|
| 17 | ken skill ("the KEN code") | ~/workspace/custom-skills/ken/ (SKILL.md + SOURCES.md; the enclosing custom-skills tree is NOT a git repo) | single-file skill, sha256-pinned at install | upstream https://github.com/rajnandan1/ken, `skills/ken/SKILL.md` on main, sha256 `4a9d2adc538cca361f04f7a7d3f2da619b34b629c3bc59bb94645651128f209e` (per SOURCES.md, fetched 2026-12-04 via raw.githubusercontent.com; MIT) | **VERIFIED-UPSTREAM ✓** — grab = fetch that file, verify the sha256. No commit sha was recorded at install; the file hash is the pin. |

Evidence there is no other KEN code tree: SOURCES.md states "the 'ken code'
he directed be appended to ~/workspace/rea-lab/AGENTS.md §9 is this skill's
six-step loop" — the operator's own name for the skill. A workspace-wide
name search found no other ken tree (hits were `token` substrings). The §9
embedding lives inside the REA lab constitution (component 18's tree).

### REA

| # | Component | Local path | Local state | Dirty | GitHub / upstream | Verdict |
|---|---|---|---|---|---|---|
| 18 | REA lab tree (AGENTS.md constitution incl. KEN §9; Vibe Churn REA-01…11 + convergence; EAT ME/DRINK ME EMD-REA-01…12; recreation/ incl. GTA2 + Postal 2 working trees; results/ register; sandbox/tools engine prefix — Ghidra 12.2, JADX 1.5.7, apktool 3.0.3, Kuna, Rizin et al., all run-verified per ENGINES-TRANCHE-2.md / KUNA-BUILD-REPORT.md) | ~/workspace/rea-lab | NOT A GIT REPO (131,278 files excl. node_modules, 16 GB — bulk is the sandbox/tools prefix and campaign fixtures) | n/a | — | UNVERSIONED — nothing to clone |
| 19 | REA upstream source (pinned) | ~/workspace/rea-lab/rea | file-by-file acquisition, not a clone (no .git) | n/a | upstream https://github.com/morluto/rea @ `c6438a886adc347d0d806334b23cbb215a2f65dd`, package rea-agents 7.0.0, MIT | **VERIFIED-UPSTREAM ✓** — provenance PROVEN in ~/workspace/rea-lab/results/REA-ALIGNMENT.md (per-file hash verification against the pinned commit, `.acquisition.json` in the tree). Grab = clone upstream, checkout c6438a886adc347d0d806334b23cbb215a2f65dd |
| 20 | REA runtime (the installation the MCP server actually runs from) | ~/workspace/rea-lab/rea-runtime (node_modules/rea-agents 7.0.0, version read back from its package.json) | npm install rea-agents@7.0.0, 2026-12-05 (33 packages, exit 0) | n/a | npm registry, package `rea-agents` version `7.0.0` | **VERIFIED-UPSTREAM ✓** — grab = `npm install rea-agents@7.0.0`. Upstream warns against substituting an npx cache entry (see connector doc) |
| 21 | REA MCP connector (estate client + 200-tool allowlist enforcing REA-Lab §4) | ~/workspace/custom-connectors/custom.rea-local (CONNECTOR.md, connector.yaml, bin/client.py, tools-catalog.json; enclosing custom-connectors tree is NOT a git repo) | not versioned | n/a | — | UNVERSIONED — nothing to clone |

### Derivatives

One line of derivation evidence per row, from estate records.

| # | Component | Derivation evidence (one line) | Local path | Local branch @ HEAD (tree) | Dirty | GitHub (mfspxz) | Remote @ head (tree) | Verdict |
|---|---|---|---|---|---|---|---|---|
| 22 | GTA2 rebuild (REA recreation) | REA Campaign recreation programme: clean-room Rust rebuild of GTA2 verified differentially against the operator's hash-verified original; M7 closure 2026-12-05 (receipts/M7-RECEIPT.md in the tree) | ~/workspace/rea-lab/recreation/gta2-rebuild | NOT A GIT REPO locally | n/a | lucidota-gta2-rebuild | main @ d902ccd671f61177ffbe658665bed2fc891c1352 (tree 8dc777d90fa3411d2158bd44028f10d34841e74a) | **CARRIED ✓** — closure Backup Run 7 verified the GitHub tree blob-for-blob MATCH against the local tree (159 files); the GitHub repo is this component's only git form |
| 23 | Postal 2 rebuild (REA recreation, stood up then cancelled by operator 2026-12-05) | Same recreation programme as #22; charter + Phase 0/1 records in the tree; programme cancelled before a target copy existed | ~/workspace/rea-lab/recreation/postal2-rebuild | NOT A GIT REPO locally | n/a | lucidota-postal2-rebuild | main @ ac41e54892bf98a1a03ae134bc35ed76ff60f3aa (tree 68a78b7d83185e0b768372ae9e74ea182f7e937a) | **CARRIED ✓** — stand-up record verified tree MATCH; the GitHub repo is this component's only git form |
| 24 | Sun Eater (TOTAL ASSURANCE CLOSURE campaign) | Assurance campaign run against the factory's 281 estate capabilities; its P10 audit re-verified factory crates end-to-end through the guardwire-graph worklease composition (capability registry, consolidation-4 annotation) | ~/workspace/sun-eater | main @ 292a12d32eaab18558f3a7777989d07f54162cbf (a5118cc942bf6687b271643b5465a0ab2df6b253) | 2,125 status entries (66 M, 418 ??, 1,641 D — the deletions are the cleanup lane's verified staging removals after the Drive carry completed) | sun-eater | main @ 4f1081bd8f1405eecdd80edbda452b4dfe15d71b (tree 3a588bba0ac8b6f5bc75f61acda164a8a1b78175) — that commit is only the "estate backup init" API seed | GAP — remote holds the seed commit plus 24,855 of 24,861 blobs with NO ref reaching them (rescue tree creation blocked by 5 oversize blobs, CARRY-RELAUNCH-REPORT.md); local HEAD tree is not on GitHub in any reachable form. The verified full copy is the Drive split set (20/20 parts MD5-verified, folder 136TpOmpVh4T0o9ev5Hz62xy6GdDcPmul) + the oversize-binaries folder — see non-git payloads in the Qoder document |
| 25 | Exchange (job exchange, production v0.7.5) | Built on the organelle model: its job contract dispatches organelle/capability jobs and it ships its own exchange-organelles crate set (BUILD-RECORD.md, FLIP-READINESS-2026-11-22.md, PORT-GAPS-CLOSED-2026-11-22.md in the tree) | ~/workspace/exchange | pipe/exc-155-177 @ 06f8401b7865940a464bda79adeccec5b2452b50 (ffee4ce8f7cb582a1089aa768e877e5196ba003a) | 47 (13 M, 34 ??) | lucidota-exchange | master @ 43283e1bfab8d080f7ec592ebbb1fed146c6e059 (tree 6daeb52af63ba5bd7a8c5347cee910bdbdcc056c) | DIVERGED — the local working branch does not exist on the remote; trees differ; local tree dirty |
| 26 | SkidZ on the Block (game) | RFC-001 (in-tree docs/RFC-001-VANITY-PRESS.md): SkidZ is the estate's press and the organelles are its machinery; the game ships through the factory's release pipeline (release worktree line v16→v19) | ~/workspace/skidzontheblock | main @ 6f2a3beeba19c8f84149424c3f16648dc02f05db (tree dc850eb27869852acbae5da27926387e78181cd0) | 189 (186 M, 3 ??) | skidzontheblock | main @ 4eb3d1af2981262661785f4bd2185e6abdf1582e (tree ea356cd6abcec2984e52d47e997e425c411244bf); other branches: release-v16 @ b981e5302f6b81661a4a0c1263a0e26bd0e38c4a, epic4-fix @ af8b252a3f82bebbacca645a4eeab3b1c1443080 | DIVERGED — local HEAD's tree (dc850eb2…) was tree-verified on the remote at the Odin push (remote commit 521b2dfc), but remote main has since advanced to 4eb3d1af with a different tree; local working tree also dirty |
| 27 | Civic OS | Its workspace Cargo.toml path-depends on the factory directly: `organelle-manifest` and `organelle-host` from `../organelles/crates/…`, plus its own civic-organelle crate | ~/workspace/civic-os | master @ a93e0af59efa509bbe56798973145bb475fae957 (tree 768e0fffb742f4756644b76ce9603d79a1d3671e) | 26 | lucidota-civic-os | — (repo check: HTTP 404) | ABSENT — no GitHub repo, no local remote, tree dirty (not pushed: dirty) |
| 28 | kernel-bench / graphapp engine | Capability registry: the graphapp deterministic tick engine is INTEGRATION-VERIFIED, "composed into guardwire-graph + dispatcher" — i.e. a source the factory's dispatcher composition is built from | ~/workspace/kernel-bench | master @ 4d0fa4b002e99b930c28f899287dfd13b865b623 (tree 2b0bbc4f89f693028c57d7e334e71a61c9522f9d) | 7 | lucidota-kernel-bench | — (repo check: HTTP 404) | ABSENT — no GitHub repo, no local remote, tree dirty (not pushed: dirty) |
| 29 | canon (context-receipt tool) | Capability registry: canon's `context` command builds hash-bound context receipts by querying the proof-ledger binary (`pl`) — a tool built on the factory's evidence machinery | ~/workspace/canon | master @ a16a4520135de914cf686d7b7390943b79efdd0c (tree 407e09049d5654acb35c48e2d3dc65f735d979d7) | 9 | lucidota-canon | master @ 2fd6c1fa3ffca2d7ce5484bfb9c155b012017d97; branch vm/master-2026-12-03 @ a16a4520135de914cf686d7b7390943b79efdd0c | **HEAD CARRIED ✓ / working tree GAP** — the local HEAD commit itself is on the remote (under vm/master-2026-12-03), so HEAD is grabbable 1:1; the 9 uncommitted working-tree changes exist only on the estate VM |

## UNRESOLVED candidates (not counted in the 29)

| Candidate | Evidence for | Evidence against | What would settle it |
|---|---|---|---|
| Estate training-data converter (~/workspace/training-data; goal estate-training-data-converter) | Consumes factory-produced records as its input families (ledger records, agent records, musedb staging) and its output package is the Adaption SFT+DPO handoff the factory programme ordered | Its own GOAL.md defines it as "a standalone, deterministic program" with no organelle dependency; no registry entry ties it to the factory | An operator ruling, or a registry/GOAL record naming it a factory component |
| PROJECT 2501 / go50-lab (~/workspace/go50-lab; charter, crates/, impl/) | The 2501 charter (in this tree) is the governing charter of the whole estate programme the factory executes under; the tree holds its own crates and implementation work | Zero `organelle` references in go50-lab/crates or go50-lab/impl (searched this run); no record ties its trees into the factory build | An operator ruling, or a build/dependency record linking the trees |

## Pushes performed

v1 run (via `~/workspace/exposure-census/gh-push2.py`, Git Data API over the
vault-PAT connector; every blob sha checked, created tree sha checked
against local `HEAD^{tree}` by the tool itself; no force, no history
rewrite):

- `mfspxz/lucidota-watchtower` (new private repo): main @ f44d4777e68c7e61152c685f0d8e4439dbdec8e9, tree d1941f31837c38fe3b31d00a5940e2295531c4cb — tree_match: true.
- `mfspxz/lucidota-ledger` (new private repo): master @ 88eb8c2fd41ddfae4f367d420787fd0cad573a95, tree f0206a1a2140a30033cdbdc6a076e4f19c5c8b45 — tree_match: true.
- Both repos needed a one-file bootstrap commit first (the Git Data API
  refuses blob creation on a completely empty repo, HTTP 409); the bootstrap
  file is not in the pushed trees — the pushed trees contain exactly the local
  tracked files. Local `origin` remotes were added to both local repos
  (config only; no tree contents touched).

v2 run: **no pushes.** Every newly-censused ABSENT tree is dirty (civic-os
26, kernel-bench 7) and every other new gap is an unversioned tree with no
local git state to carry (praxis-janitor, rea-lab, custom-connectors,
custom-skills). Under the standing discipline — dirty/diverged hands off,
no force, no history rewrite — there was nothing pushable. The GTA2 and
Postal 2 carries and the canon HEAD carry predate this run and were
verified, not performed, here.

## Excluded trees (checked, not factory components)

| Tree | State | Why excluded |
|---|---|---|
| ~/workspace/compute (lucidota-compute) | local main @ 4816a850bd2ed5e42992359ae38b2454fadd8716, dirty 17; remote main @ 52b80b8d3efec5b3e436b2ebc956e0a56ba2e31a — DIVERGED | Predecessor Python monorepo (claims/court/contracts engine). The current factory is the Rust workspaces above; estate doctrine (SOUL §1) puts new systems in Rust. Recorded here so its state is not lost. |
| ~/workspace/organelle (singular) | git repo with ZERO commits, 8 untracked entries | Cute City-era prototype (factory/ city-infra experiments); superseded by the organelles workspace. |
| ~/workspace/governor | not a repo; documents only | Audit/governance papers. The governor implementation is `wreck-governor` inside the wreck workspace (#2). |
| ~/workspace/bin (lucidota-bin) | local master, dirty 13 (untracked) | Operator shell tooling/scripts, not factory code. (The trufflepig deployed binary lives here as a build product of #11.) |
| mfspxz/lucidota-workspace-mirror | GitHub only, pushed 2026-11-23, ~58 MB | Stale whole-workspace snapshot; not per-component truth. |
| ~/workspace/factory-takeover-2026-11-24 | records directory | The takeover campaign's signed reports — evidence, not code. |
| ~/workspace/organelles/../satellites (litebox-organelle-host, verifier-organelles, organelle-decomposition, factory-engine-bench, factory-remediator, polymath-factory) | various | Experimental/satellite trees; no estate record ties them to the production factory path checked in this census. (kernel-bench is NOT in this class in v2: the capability registry ties its graphapp engine into the dispatcher composition — see #28.) |
| ~/workspace/abolish-bureaucracy | governance campaign tree | Its GOAL record contains no organelle/factory/dispatcher tie (searched this run); it is a governance-optimization campaign, not a factory derivative. |
| ~/workspace/decide-auditor | external-auditor client tree | Decide is the estate's external auditor, not factory machinery; its API use is suspended by operator order. |
| ~/workspace/atlas-mapping (KE-003 / Claude Atlas) | investigation tree | A case tree investigated *with* the factory's tools (and exercised in the REA convergence), not a derivative of them. |

## Toolchain evidence

- No `rust-toolchain.toml` exists in the core factory trees (organelles, wreck,
  eventd, dispatch-fabric, watchtower, sandbox, operation-ix — searched to
  depth 3, plus an estate-wide find).
- The estate's pin, where pinned, is **`channel = "1.99.0"`** — quoted verbatim
  from `rust-toolchain.toml` in ~/workspace/factory-engine/worktrees/DEC-*/
  (8+ worktrees) and ~/workspace/memory-system/rust-toolchain.toml.
- The VM's installed default toolchain, which built everything above:
  `rustc 1.99.0 (b940084d7 2026-09-28)`, `cargo 1.99.0 (5f94df478 2026-08-27)`.
- REA runtime: Node v24.22.1 (`/usr/bin/node` on the estate VM) runs the
  rea-agents 7.0.0 MCP server (connector doc, component 20/21).

## Secrets — names only (values never recorded)

Verified in source (organelles/crates/ref-cf-storage): `CF_API_TOKEN`,
`CF_ACCOUNT_ID`. The factory's model-call path (ref-model-call-live) targets
NVIDIA NIM endpoints; its API key is operator-supplied (not hardcoded in the
crates checked). Cloning the private repos (lucidota-watchtower,
lucidota-ledger) requires a GitHub credential for the operator's own account.
The REA connector needs no credential at all (local-only, no account, no API
key — connector doc).

— Muse, 2026-12-05 (v2)
