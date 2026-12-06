# QODER — SET UP THE ENTIRE FACTORY ON THIS PC, 1:1 (v2)

> **READ THIS FIRST — THE HONEST STATE OF THE WORLD (2026-12-05, verified).**
> The factory is **not yet fully on GitHub**. Of its 29 components, **11 can
> be grabbed 1:1 today** (marked VERIFIED-MATCH / VERIFIED-UPSTREAM /
> CARRIED below) and **18 are GAPS** — the current code exists only on the
> estate VM. The gaps include the factory's core (organelles, wreck,
> eventd, factory-engine, dispatch-fabric) and, newly counted in v2,
> PRAXIS, the REA lab tree and the REA connector. For every GAP component
> this document gives you (a) exactly what a clone gets you today, with its
> commit sha, and (b) the local commit sha that true 1:1 requires, so you
> can verify later when the operator closes the gap. Do not report the
> setup as "1:1 complete" unless every line of the final checklist (§8)
> passes. Report GAP lines as GAP.
>
> **Scope is settled by this document — do not reopen it.** Two candidate
> trees (the estate training-data converter; PROJECT 2501 / go50-lab) are
> UNRESOLVED-EXCLUDED: their derivation from the factory is not established
> in estate records, so they are NOT part of this setup. Record them in the
> map's GAP section as UNRESOLVED-EXCLUDED and move on.
>
> **Two standing requirements govern the whole setup: keep a map (§6) and
> work in a cleanroom (§7). A setup without a current map is not done.**

---

## 0. What the factory is

The factory is a Rust organelle system: a capability host (`organelle-host`)
that invokes ~49 small, contract-bound organelle crates through three
surfaces (`surface-mcp`, `surface-rest`, `surface-unix`), a governor
(`wreck-governor`, in the `wreck` workspace) that schedules and leases work,
a dispatch fabric that composes and executes jobs, an event bus (`eventd`)
that wakes work on events, a job-claim engine (`factory-engine`), and the
evidence machinery around them — an append-only ledger (`ledger.py`, ported
as `ledger-rs`), a proof-ledger claim tool (`pl`), and agent tooling (IX
code-structure search, the sandbox facility, trufflepig code search). The
"composed organism" is the `dispatcher` binary inside
`organelles/crates/guardwire-graph`.

Around that core, the factory includes: **PRAXIS** (the permanent
engineering-knowledge graph + JANITOR hygiene machinery in the
praxis-janitor tree, incl. its preservation-gate Rust crate); the **KEN
code** (the ken discipline skill — a single sha256-pinned file, §2 line 6);
**REA** (the reverse-engineering lab: pinned upstream source, the npm
runtime, the estate MCP connector, the lab tree with two completed
campaigns and the engine prefix); and the **derivatives** built on the
organelles — the Exchange, Civic OS, SkidZ, canon, the kernel-bench
graphapp engine composed into the dispatcher, Sun Eater, and the REA
recreation rebuilds (GTA2, Postal 2).

Everything is Rust (edition 2021/2024 per crate) except ledger.py (Python),
the REA runtime (Node), and the PRAXIS graph tooling (Python). One pinned
Rust toolchain (§1).

## 1. Prerequisites

- **OS:** Linux x86_64 (the estate runs this on a Linux VM; systemd is used
  for the eventd supervisor and the watchtower service on the estate —
  replicate with systemd units where shipped, or run the binaries
  directly).
- **Rust — PINNED TOOLCHAIN, install exactly this:**
  ```
  rustup toolchain install 1.99.0
  rustup default 1.99.0
  ```
  Quoted from the estate's own `rust-toolchain.toml` files
  (`channel = "1.99.0"`). The estate VM's default toolchain, which built
  every component below, reports: `rustc 1.99.0 (b940084d7 2026-09-28)`,
  `cargo 1.99.0 (5f94df478 2026-08-27)`. Note: the core repos carry no
  `rust-toolchain.toml` of their own — the pin is the installed default, so
  setting the default matters. Record the installed toolchain in the map
  (§6).
- **Git** (any current version).
- **Python 3** (for `ledger.py`, the PRAXIS tooling, and estate scripts).
- **Node.js** (for the REA runtime; the estate runs Node v24.22.1) and npm.
- **Disk / RAM:** the estate VM runs the factory in ~8 GB RAM on a 250 GB
  disk. Rust `target/` directories for these workspaces are multi-GB each —
  put the cleanroom (§7) on a real disk with **tens of GB free**, never on
  a small tmpfs/RAM disk (a 512 MB tmpfs fills mid-build; this is a proven
  estate failure, not a theory). The REA lab tree alone is 16 GB on the
  estate; you will not be grabbing it (§2 line 23), but budget for the
  engine prefix if the operator later ships it as a payload.
- **Crates:** builds fetch dependencies from crates.io (each repo carries
  its own `Cargo.lock`; build with the lockfile, do not regenerate it).

## 2. THE GRAB LIST — in dependency/build order

Clone into the cleanroom root (§7; suggested: `~/factory-cleanroom/`).
After each clone, check out the exact commit given. "Tree" is the git tree
sha of that commit — it is the 1:1 test: `git rev-parse HEAD^{tree}` must
print it. Update the map (§6) after every line.

### Tier A — grabbable 1:1 today

1. **ledger tooling** — VERIFIED-MATCH
   ```
   git clone https://github.com/mfspxz/lucidota-ledger.git ledger
   cd ledger && git checkout 88eb8c2fd41ddfae4f367d420787fd0cad573a95
   # tree must be f0206a1a2140a30033cdbdc6a076e4f19c5c8b45
   ```
   (Private repo — authenticate as the operator. This commit's tree is
   byte-identical to the estate's `~/ledger` HEAD tree; the commit sha
   differs because the repo was bootstrapped through the API.)
2. **trufflepig** — VERIFIED-UPSTREAM (third-party tool, GPLv3, run as a
   subprocess, never linked)
   ```
   git clone https://github.com/usips/trufflepig.git trufflepig
   cd trufflepig && git checkout 546dfcdf984110efc18ca658975d8045308da5fe
   ```
3. **watchtower** — VERIFIED-MATCH
   ```
   git clone https://github.com/mfspxz/lucidota-watchtower.git watchtower
   cd watchtower && git checkout f44d4777e68c7e61152c685f0d8e4439dbdec8e9
   # tree must be d1941f31837c38fe3b31d00a5940e2295531c4cb
   ```
   (Private repo. Same bootstrap note as line 1.)
4. **manualforge** — VERIFIED-MATCH
   ```
   git clone https://github.com/mfspxz/lucidota-manualforge.git manualforge
   cd manualforge && git checkout 8fff37be77f3b4d5cd3729c3a18eeaa8253d6441
   # tree must be 5fddd2e2c9c99b354e43a11449f582e62ab37315
   ```
5. **ledger-graph** — VERIFIED-MATCH
   ```
   git clone https://github.com/mfspxz/lucidota-ledger-graph.git ledger-graph
   cd ledger-graph && git checkout 7485cbadc07b8e53ea582fe5c5433fb20ca4de7f
   # tree must be 007021a37780165090c61a4d4c6c4ee36d25e9dc
   ```
6. **KEN code (ken skill)** — VERIFIED-UPSTREAM (single file, hash pin)
   ```
   mkdir ken && cd ken
   # fetch skills/ken/SKILL.md from https://github.com/rajnandan1/ken (main)
   # the file's sha256 MUST be:
   # 4a9d2adc538cca361f04f7a7d3f2da619b34b629c3bc59bb94645651128f209e
   ```
   (MIT, per the file's own frontmatter. No commit sha was recorded at
   install; the sha256 is the pin — if the fetched file's hash differs, do
   not substitute it: record a GAP in the map. The skill's six-step loop is
   also §9 of the REA lab constitution, line 23 — that copy is a GAP until
   the lab tree is carried.)
7. **REA upstream source** — VERIFIED-UPSTREAM
   ```
   git clone https://github.com/morluto/rea.git rea-upstream
   cd rea-upstream && git checkout c6438a886adc347d0d806334b23cbb215a2f65dd
   ```
   (MIT, morluto/rea, package rea-agents 7.0.0. Provenance on the estate
   was proven by per-file hash verification against this commit.)
8. **REA runtime** — VERIFIED-UPSTREAM (npm pin; this is what the MCP
   server runs from — do NOT substitute an `npx` cache entry, upstream
   warns the registration breaks when the cache entry is removed)
   ```
   mkdir rea-runtime && cd rea-runtime && npm install rea-agents@7.0.0
   # verify: node_modules/rea-agents/package.json reports version 7.0.0
   # entry script: node_modules/rea-agents/scripts/rea.mjs
   ```
9. **GTA2 rebuild** — CARRIED (the GitHub repo is this component's only git
   form; its closure verified the tree blob-for-blob against the estate
   working tree, 159 files)
   ```
   git clone https://github.com/mfspxz/lucidota-gta2-rebuild.git gta2-rebuild
   cd gta2-rebuild && git checkout d902ccd671f61177ffbe658665bed2fc891c1352
   # tree must be 8dc777d90fa3411d2158bd44028f10d34841e74a
   ```
10. **Postal 2 rebuild** — CARRIED (same note as line 9; the programme was
    cancelled by the operator after stand-up — the tree is the charter +
    Phase 0/1 record, which is the complete state)
    ```
    git clone https://github.com/mfspxz/lucidota-postal2-rebuild.git postal2-rebuild
    cd postal2-rebuild && git checkout ac41e54892bf98a1a03ae134bc35ed76ff60f3aa
    # tree must be 68a78b7d83185e0b768372ae9e74ea182f7e937a
    ```
11. **canon** — HEAD CARRIED ✓ / working tree GAP
    ```
    git clone https://github.com/mfspxz/lucidota-canon.git canon
    cd canon && git checkout a16a4520135de914cf686d7b7390943b79efdd0c
    # tree must be 407e09049d5654acb35c48e2d3dc65f735d979d7
    ```
    (That commit is the estate's local HEAD, carried on the remote under
    branch `vm/master-2026-12-03`. The estate also has 9 uncommitted
    working-tree changes that exist nowhere else — record them as a GAP
    note on this line in the map; HEAD itself is 1:1.)

### Tier B — GAPS. What git has today vs what 1:1 requires

For each: the clone line gets you the STALE remote state (sha given). True
1:1 requires the estate-local commit (sha given), which is **not on
GitHub**. Clone the stale state only if the operator tells you to;
otherwise create the directory, record the gap in the map, and move on.

12. **organelles — THE CORE. GAP: DIVERGED + dirty on the estate.**
    Everything else in the Rust core depends on this workspace, so its gap
    blocks full 1:1.
    - GitHub today: `git clone https://github.com/mfspxz/lucidota-organelles.git`
      → `master` @ `57cf62be0a3e26adad93f9486a59b417fea40331`
      (tree `a810042d07f8c52de1cc768b8fac33cb9d75e476`, last pushed 2026-11-23).
    - 1:1 requires: branch `pipe-wave/ci-repair` @
      `dc22387c59339e95c270bdeeb722271c03e6a29e`
      (tree `ed11beeadc18e10008cbd9a8ffcb9874ea685d32`) **plus** 60
      uncommitted working-tree changes (56 modified, 4 untracked) that
      exist only on the estate VM. Contains: organelle-host, surface-mcp,
      surface-rest, surface-unix, guardwire, guardwire-graph (the
      `dispatcher` binary), host-boundary, claim-reconciler,
      organelle-manifest, organelle-typed, organelle-equivalence, and the
      ref-* organelle crates.
13. **wreck (incl. the governor, crate `wreck-governor`) — GAP: DIVERGED.**
    - GitHub today: `git clone https://github.com/mfspxz/lucidota-wreck.git`
      → `main` @ `65e8fc3a4ca90bf033c8a0315325dfb4954a4c95`
      (tree `bd1d2824edb6b2944d78c1b7b34330ccc962a881`, last pushed 2026-11-23).
    - 1:1 requires: branch `pipe-wave/ci-repair` @
      `7966ea1d694fb2224d4d2b3c2a6ff67933d14302`
      (tree `35e66caeb770e00ae0953d2a3d4acc20ae24ffe4`) plus 13 untracked
      files that exist only on the estate VM.
14. **dispatch-fabric — GAP: DIVERGED.**
    - GitHub today: `git clone https://github.com/mfspxz/lucidota-dispatch-fabric.git`
      → `master` @ `e36791d8951c865bd8ef4a8a0c9ea34b83c78332`
      (tree `86d57b8c1577bb4fafc8e1068e3ee0fd79a08cd5`, last pushed 2026-11-21).
    - 1:1 requires: `master` @ `13fd2ed34a3bbba5e44256e11fa5a217d837e20c`
      (tree `9bcaad720f7bef76763c72e140679476b81ecf42`) plus 1 modified file.
15. **proof-ledger (`pl`) — GAP: DIVERGED.**
    - GitHub today: `git clone https://github.com/mfspxz/lucidota-proof-ledger.git`
      → `master` @ `fde0ab1e5830a951d3159038191261a658330e82`
      (tree `f6e3ac7bae9466a769e3af45e746ec9c01b4d98f`, last pushed 2026-12-04).
    - 1:1 requires: `master` @ `c7cab3185ce3114758fa7db81bf4d17067c743b3`
      (tree `bcab60fdf0e5d031d9efa2305c75464faf7d5417`) plus 15 uncommitted
      changes (4 modified, 11 untracked).
16. **eventd — GAP: NO GITHUB REPO AT ALL.**
    - Nothing to clone. 1:1 requires the estate tree at branch `main` @
      `acf1fcb890f83256fced167fb8178ccbeecd1862`
      (tree `2c54527ae41686cd6d809427582885e48e23355a`) plus 14 uncommitted
      changes (4 modified, 10 untracked). Includes the systemd supervisor
      unit under `systemd/` in that tree.
17. **capability-registry — GAP: NO GITHUB REPO AT ALL.**
    - Nothing to clone. 1:1 requires the estate tree at branch `main` @
      `8016a94f5a65652bdf33cf4aa7a1dbac3e78bfb3`
      (tree `11609c8693c40bfd9336c71c38cfbd87cb00062c`) plus 3 uncommitted
      changes (2 modified, 1 untracked).
18. **factory-engine — GAP: NOT A GIT REPO ANYWHERE.**
    - Nothing to clone. The estate tree (single-file Rust, `src/main.rs`,
      edition 2021) has never been versioned. Its directory also carries
      live runtime state (`queue.sqlite`, `worktrees/`, logs) — source and
      state must be separated by the operator before this can be grabbed.
19. **ledger-rs — GAP: NOT A GIT REPO ANYWHERE.**
    - Nothing to clone. The Rust port of `ledger.py`; its MANUAL.md ships
      in the tree. (Until it is versioned, the Python `ledger.py` in
      line 1 is the authoritative ledger implementation — that is the
      estate's own stated cutover rule.)
20. **IX (ixrs) — GAP: NOT A GIT REPO ANYWHERE.**
    - Nothing to clone. The estate tree is `operation-ix/` (the tool
      itself in `operation-ix/ix-rs`, plus `ix-surface/` and related work)
      and has never been versioned.
21. **sandbox — GAP: NOT A GIT REPO ANYWHERE.**
    - Nothing to clone. Pure-Rust std-only facility (no dependencies),
      built on the estate 2026-12-05; source is `src/main.rs` +
      `src/sha256.rs` with `tests/acceptance.sh` in the tree.
22. **PRAXIS × JANITOR — GAP: NOT A GIT REPO ANYWHERE.**
    - Nothing to clone. The estate tree `praxis-janitor/` (61 files,
      13 MB) has never been versioned: the PRAXIS-JANITOR / DOOMSDAY /
      KRAMPUS / MAXIMUM-THROUGHPUT directives, the SOUL revision texts,
      the PRAXIS graph build (`build_praxis_graph.py` + the sqlite/jsonl
      graph), `context_resolver.py`, the `preservation-gate/` Rust crate,
      and the DOOMSDAY activation checker. All of it exists only on the
      estate VM.
23. **REA lab tree — GAP: NOT A GIT REPO ANYWHERE.**
    - Nothing to clone. The estate tree `rea-lab/` (16 GB) has never been
      versioned: the lab constitution (AGENTS.md, incl. the KEN §9), both
      campaigns (Vibe Churn, EAT ME/DRINK ME), the results register, the
      recreation working trees (their git form is lines 9–10), and the
      `sandbox/tools/` engine prefix (Ghidra 12.2, JADX 1.5.7, apktool
      3.0.3, Kuna built from pinned source, Rizin et al. — third-party
      engines, installed and run-verified on the estate; their provenance
      is recorded in the lab's ENGINES-TRANCHE-2.md and KUNA-BUILD-REPORT.md
      inside the GAP tree). Lines 7–8 give you REA itself; the lab that
      wields it is a GAP.
24. **REA MCP connector — GAP: NOT A GIT REPO ANYWHERE.**
    - Nothing to clone. The estate connector `custom.rea-local`
      (CONNECTOR.md, connector.yaml, `bin/client.py` with the reviewed
      200-tool allowlist, tools-catalog.json) lives in the unversioned
      custom-connectors tree. When the operator ships it, place it at
      `rea-connector/` in the cleanroom and wire it to the line-8 runtime:
      server command = `node <cleanroom>/rea-runtime/node_modules/rea-agents/scripts/rea.mjs mcp`,
      cwd = the rea-runtime directory. No credential is involved — REA is
      local-only.
25. **Sun Eater — GAP: remote holds only an API seed commit.**
    - GitHub today: `git clone https://github.com/mfspxz/sun-eater.git`
      → `main` @ `4f1081bd8f1405eecdd80edbda452b4dfe15d71b` — that commit
      is only the "estate backup init" seed; 24,855 of 24,861 blobs were
      uploaded but no ref reaches them (the rescue tree could not be
      created: 5 blobs exceed the API route's size wall).
    - 1:1 requires: local `main` @
      `292a12d32eaab18558f3a7777989d07f54162cbf`
      (tree `a5118cc942bf6687b271643b5465a0ab2df6b253`) plus its working
      tree. The verified full copy today is NOT on git — it is the Drive
      split set in §3. Do not treat the git clone as Sun Eater.
26. **Exchange — GAP: DIVERGED.**
    - GitHub today: `git clone https://github.com/mfspxz/lucidota-exchange.git`
      → `master` @ `43283e1bfab8d080f7ec592ebbb1fed146c6e059`
      (tree `6daeb52af63ba5bd7a8c5347cee910bdbdcc056c`).
    - 1:1 requires: branch `pipe/exc-155-177` @
      `06f8401b7865940a464bda79adeccec5b2452b50`
      (tree `ffee4ce8f7cb582a1089aa768e877e5196ba003a`) plus 47 uncommitted
      changes (13 modified, 34 untracked). The working branch does not
      exist on the remote.
27. **SkidZ on the Block — GAP: DIVERGED (remote moved on).**
    - GitHub today: `git clone https://github.com/mfspxz/skidzontheblock.git`
      → `main` @ `4eb3d1af2981262661785f4bd2185e6abdf1582e`
      (tree `ea356cd6abcec2984e52d47e997e425c411244bf`); also branches
      `release-v16` @ `b981e5302f6b81661a4a0c1263a0e26bd0e38c4a` and
      `epic4-fix` @ `af8b252a3f82bebbacca645a4eeab3b1c1443080`.
    - 1:1 with the estate requires: local `main` @
      `6f2a3beeba19c8f84149424c3f16648dc02f05db`
      (tree `dc850eb27869852acbae5da27926387e78181cd0`) plus 189
      uncommitted working-tree changes (186 modified, 3 untracked). Note
      the direction of this divergence: the local HEAD's tree WAS verified
      on the remote earlier on 2026-12-05 (remote commit `521b2dfc`), and
      remote main has since advanced past it — neither side is simply
      "ahead"; record both shas in the map exactly as given here.
28. **Civic OS — GAP: NO GITHUB REPO AT ALL.**
    - Nothing to clone. 1:1 requires the estate tree at `master` @
      `a93e0af59efa509bbe56798973145bb475fae957`
      (tree `768e0fffb742f4756644b76ce9603d79a1d3671e`) plus 26 uncommitted
      changes. Note: Civic OS path-depends on the organelles workspace
      (`../organelles/crates/organelle-host`, `organelle-manifest`), so
      even when carried it cannot build until line 12's gap closes and the
      two trees sit as siblings.
29. **kernel-bench / graphapp — GAP: NO GITHUB REPO AT ALL.**
    - Nothing to clone. 1:1 requires the estate tree at `master` @
      `4d0fa4b002e99b930c28f899287dfd13b865b623`
      (tree `2b0bbc4f89f693028c57d7e334e71a61c9522f9d`) plus 7 uncommitted
      changes. The graphapp engine in this tree is what the dispatcher's
      composition is built from (via guardwire-graph, line 12).

## 3. Non-git payloads (1:1 needs these, git does not carry them)

- **Ledger history data:** `ledger.py` (line 1) expects its data directory
  at `~/ledger/` containing `ledger-*.jsonl` append-only files (~227 MB on
  the estate). These are deliberately not tracked by git. The operator
  must copy them to the PC himself (e.g. from his own backup) if he wants
  the PC's ledger to carry the estate's history; without them the factory
  runs with an empty ledger. No verified off-VM copy was established by
  the census that produced this document — ask the operator, do not go
  hunting for one.
- **Sun Eater full carry (Drive):** the only verified complete copy of
  Sun Eater (line 25) is a 20-part split set on the operator's Google
  Drive (folder `136TpOmpVh4T0o9ev5Hz62xy6GdDcPmul`, 20,236,338,992 B,
  every part MD5-verified against the local reference set), plus the 5
  oversize debug binaries as individual files in the Drive folder
  "Sun Eater — Oversize Binaries, Dec 5". The operator downloads and
  reassembles them himself if he wants Sun Eater in the cleanroom before
  its git gap closes; record the reassembly and its MD5 verification in
  the map.
- **Composed-organism dogfood baseline:** `sun-eater/integration/baseline-receipt.json`
  on the estate VM is the baseline receipt the dispatcher skill was
  generated against. Only needed to reproduce the dogfood verification
  runs; it lives inside the Sun Eater GAP tree. Ask the operator for the
  file if you need it.
- **factory-engine runtime state:** `queue.sqlite` and `worktrees/` are
  live state, not source. A fresh PC setup starts with an empty queue; do
  not try to replicate the estate's queue contents.
- **eventd state:** `state/events.jsonl` in the eventd tree is the live
  event log; a fresh setup starts empty. The systemd unit file ships in
  the tree (`systemd/eventd-supervise.service`) once the eventd gap closes.
- **PRAXIS graph data:** the built PRAXIS graph (`praxis-graph.sqlite` +
  jsonl) lives inside the line-22 GAP tree; there is no separate payload
  route for it.

## 4. Build + smoke-verify sequence

Run in this order. A step that fails stops that component's sequence —
report the failure, do not paper over it. GAP components are skipped
(recorded in the map, not failed). Record every result in the map (§6) as
you go.

1. Toolchain: `rustc --version` must print `rustc 1.99.0`; `cargo --version`
   must print `cargo 1.99.0`.
2. Ledger: `cd ledger && python3 ledger.py --help` runs; run the shipped
   tests (`test_ledger.py`, `tests/test_append_cli.py`) and confirm they
   pass.
3. KEN: `sha256sum ken/SKILL.md` equals the line-6 pin.
4. REA: `cd rea-runtime && node node_modules/rea-agents/scripts/rea.mjs --help`
   loads; once the connector (line 24) is available, its `list-tools`
   smoke returns the tool catalog. Until then record the connector as GAP
   and the runtime as BUILD-ONLY.
5. Organelles (when available): `cd organelles && cargo build --release`
   then `cargo test`. Success = the workspace builds and its test suites
   pass, including the surface test suites (surface-mcp / surface-rest /
   surface-unix) and guardwire-graph's dispatcher tests.
6. Wreck (when available): `cd wreck && cargo build --release && cargo test`.
   The workspace members are wreck-protocol, wreck-graph, wreck-governor,
   wreck-adapters, wreck-demo, wreck-canon, wreck-wasm, wreck-organelles,
   wreck-submit.
7. Dispatch Fabric (when available): `cd dispatch-fabric && cargo build --release && cargo test`.
8. eventd (when available): `cargo build --release` in the eventd tree,
   then follow its shipped `MANUAL.md` for the run/status check (the
   daemon speaks newline-JSON over stdio: status / emit / reload / stop).
9. Trufflepig: `cd trufflepig && cargo build --release`, then
   `trufflepig --root <any cloned repo above> --no-daemon index` followed
   by a `search` for a known symbol — success = ranked hits returned
   within the token budget.
10. Watchtower: `cd watchtower && cargo build --release` (its
    `acceptance.py` and `watchtower.service` ship in the tree).
11. manualforge, ledger-graph: `cargo build --release && cargo test` in
    each.
12. GTA2 rebuild: follow the tree's own closure receipts
    (`receipts/M7-RECEIPT.md`) — its verifiers (m3/m4/m5/m6) are the smoke
    test; success = the differential verifiers green against the tree's
    fixtures. (The original game is NOT in the tree and must never be
    added to it.)
13. canon: `cd canon && cargo build --release && cargo test`.
14. Civic OS (when available AND line 12 has closed): the two trees must
    be siblings (`organelles/` next to `civic-os/`) for its path
    dependencies to resolve; then `cargo build --release && cargo test`.

## 5. Secrets — NAMES ONLY

The operator supplies these himself, on the PC, through his own credential
store / environment. Never ask him to paste values into chat, never write
values into any repo or into the map, and never invent a value.

- **GitHub credential** for the operator's own account — required to clone
  the private repos `lucidota-ledger` and `lucidota-watchtower`.
- **`CF_API_TOKEN`** and **`CF_ACCOUNT_ID`** — read by the Cloudflare
  storage organelle (`ref-cf-storage`) from the environment. (Names
  verified in source.) The Exchange's Cloudflare deployment uses the
  operator's own Cloudflare account credentials the same way.
- **NVIDIA NIM API key** — the factory's live model-call path
  (`ref-model-call-live`) calls NVIDIA NIM endpoints; the key is
  operator-supplied via environment/host configuration. (No hardcoded name
  was found in the crates checked; bind it the way the host config in the
  organelles tree specifies once that tree is available.)
- **REA needs no credential** — local-only, no account, no API key.
- Everything else in the factory runs locally and needs no credential.

## 6. KEEP A MAP

You must create and continuously maintain **`MAP.md` in the cleanroom
root**, from the first step, before the first clone.

For **every** component in §2 (all 29 lines, plus the two
UNRESOLVED-EXCLUDED candidates), the map records:

- component name and §2 line number;
- repo URL (or "no repo" / upstream source);
- local path inside the cleanroom;
- branch checked out;
- checked-out commit sha (or the file hash, for line 6);
- tree sha (`git rev-parse HEAD^{tree}` output) and whether it matches
  the sha this document requires;
- build status (not attempted / building / PASS / FAIL + the failing
  command);
- smoke-verification status (per §4, with the check that was run);
- dependency edges to other components (e.g. Civic OS → organelles
  lines 28→12; canon → proof-ledger 29→15; REA connector → REA runtime
  24→8; dispatcher → kernel-bench graphapp 12→29).

The map also has **one GAP section** listing everything not obtained 1:1 —
every Tier B line, the canon working-tree note, the UNRESOLVED-EXCLUDED
candidates, and any non-git payload not supplied — each with the reason,
taken from this document or from what actually happened.

Rules:

- **Update the map at every step, as you go** — after each clone, each
  checkout, each build, each smoke check. Never reconstruct it at the end
  from memory or shell history.
- The toolchain actually installed (§1) is recorded in the map header,
  with `rustc --version` / `cargo --version` output.
- Any patch you had to apply lives OUTSIDE the cloned trees (§7) and is
  listed in the map with its reason and its location.
- **The final report-back to the operator is the map itself plus the §8
  checklist results.** Nothing else counts as the report.
- **A setup without a current map is not done** — if the map is stale,
  the setup is stale, whatever the trees look like.

## 7. CLEANROOM

The entire factory is assembled in **ONE fresh, isolated root directory**
on this PC (suggested: `~/factory-cleanroom/`), and nowhere else.

- **Sources are closed:** the room is built ONLY from the §2 git grab list
  and the §3 named non-git payloads. Nothing pre-existing on this machine
  is copied in, linked in, or substituted — no local lookalike crate, no
  system package standing in for a component, no file borrowed from
  another project on this PC.
- **GAP means GAP:** anything that cannot be obtained cleanly is recorded
  as a GAP in the map (§6), never silently replaced with a local
  lookalike. An empty directory with a GAP entry is a correct outcome; a
  substituted tree is a failed setup.
- **No edits inside cloned trees during setup.** If a build genuinely
  requires a patch, the patch file lives outside the trees (in a
  `patches/` directory at the cleanroom root), is applied from there, and
  is listed in the map with its reason. A tree you edited in place is no
  longer the tree its sha names.
- **Toolchain per the pin:** the Rust toolchain is installed exactly per
  §1 and recorded in the map; builds run inside the room with that
  toolchain as the default.
- **The room is disposable:** deleting the root and re-running these
  instructions from scratch must reproduce the same map — same shas, same
  build results, same GAP list. If it wouldn't, something outside the
  room leaked in; find it and record it.
- This is what makes the §8 checklist meaningful: every sha and test
  result in it attests to the grabbed sources, not to whatever happened
  to be on the machine.

## 8. Final 1:1 verification checklist — report back against EVERY line

For each component: repo cloned (Y/N), commit checked out (sha),
`git rev-parse HEAD^{tree}` output, build result, test result — as
recorded in the map (§6).

**Map and cleanroom (report FIRST):**
- [ ] MAP.md exists at the cleanroom root, is current through the last step taken, and covers all 29 §2 lines + the 2 UNRESOLVED-EXCLUDED candidates
- [ ] MAP.md GAP section lists every component not obtained 1:1, each with its reason
- [ ] The whole setup lives in ONE cleanroom root; nothing was copied, linked, or substituted from elsewhere on this machine
- [ ] No cloned tree was edited in place; any patches live in `patches/` at the cleanroom root and are listed in the map
- [ ] Toolchain recorded in the map header; deleting the cleanroom root and re-running these instructions would reproduce the same map

**Components:**
- [ ] Toolchain reports rustc 1.99.0 / cargo 1.99.0
- [ ] ledger @ 88eb8c2fd41ddfae4f367d420787fd0cad573a95, tree f0206a1a2140a30033cdbdc6a076e4f19c5c8b45, tests pass
- [ ] trufflepig @ 546dfcdf984110efc18ca658975d8045308da5fe, builds, index+search smoke passes
- [ ] watchtower @ f44d4777e68c7e61152c685f0d8e4439dbdec8e9, tree d1941f31837c38fe3b31d00a5940e2295531c4cb, builds
- [ ] manualforge @ 8fff37be77f3b4d5cd3729c3a18eeaa8253d6441, tree 5fddd2e2c9c99b354e43a11449f582e62ab37315
- [ ] ledger-graph @ 7485cbadc07b8e53ea582fe5c5433fb20ca4de7f, tree 007021a37780165090c61a4d4c6c4ee36d25e9dc
- [ ] ken SKILL.md sha256 == 4a9d2adc538cca361f04f7a7d3f2da619b34b629c3bc59bb94645651128f209e
- [ ] REA upstream @ c6438a886adc347d0d806334b23cbb215a2f65dd checked out
- [ ] REA runtime: rea-agents 7.0.0 installed via npm (not npx cache), entry script loads
- [ ] gta2-rebuild @ d902ccd671f61177ffbe658665bed2fc891c1352, tree 8dc777d90fa3411d2158bd44028f10d34841e74a, closure verifiers green
- [ ] postal2-rebuild @ ac41e54892bf98a1a03ae134bc35ed76ff60f3aa, tree 68a78b7d83185e0b768372ae9e74ea182f7e937a
- [ ] canon @ a16a4520135de914cf686d7b7390943b79efdd0c, tree 407e09049d5654acb35c48e2d3dc65f735d979d7, builds+tests (working-tree GAP note in map)
- [ ] organelles — GAP (needs dc22387c59339e95c270bdeeb722271c03e6a29e + estate working-tree changes) — report GAP unless closed
- [ ] wreck — GAP (needs 7966ea1d694fb2224d4d2b3c2a6ff67933d14302 + 13 untracked files) — report GAP unless closed
- [ ] dispatch-fabric — GAP (needs 13fd2ed34a3bbba5e44256e11fa5a217d837e20c + 1 modified file) — report GAP unless closed
- [ ] proof-ledger — GAP (needs c7cab3185ce3114758fa7db81bf4d17067c743b3 + 15 uncommitted changes) — report GAP unless closed
- [ ] eventd — GAP (no repo; needs acf1fcb890f83256fced167fb8178ccbeecd1862 + 14 uncommitted changes) — report GAP unless closed
- [ ] capability-registry — GAP (no repo; needs 8016a94f5a65652bdf33cf4aa7a1dbac3e78bfb3 + 3 uncommitted changes) — report GAP unless closed
- [ ] factory-engine — GAP (unversioned) — report GAP unless closed
- [ ] ledger-rs — GAP (unversioned) — report GAP unless closed
- [ ] IX / operation-ix — GAP (unversioned) — report GAP unless closed
- [ ] sandbox — GAP (unversioned) — report GAP unless closed
- [ ] PRAXIS × JANITOR — GAP (unversioned) — report GAP unless closed
- [ ] REA lab tree — GAP (unversioned) — report GAP unless closed
- [ ] REA MCP connector — GAP (unversioned) — report GAP unless closed
- [ ] Sun Eater — GAP (git holds seed commit only; needs 292a12d32eaab18558f3a7777989d07f54162cbf or the §3 Drive carry, reassembled + MD5-verified + recorded in the map) — report GAP unless closed
- [ ] Exchange — GAP (needs 06f8401b7865940a464bda79adeccec5b2452b50 + 47 uncommitted changes) — report GAP unless closed
- [ ] SkidZ — GAP (estate state needs 6f2a3beeba19c8f84149424c3f16648dc02f05db + 189 uncommitted changes; remote main @ 4eb3d1af is a different tree — record both) — report GAP unless closed
- [ ] Civic OS — GAP (no repo; needs a93e0af59efa509bbe56798973145bb475fae957 + 26 uncommitted changes) — report GAP unless closed
- [ ] kernel-bench / graphapp — GAP (no repo; needs 4d0fa4b002e99b930c28f899287dfd13b865b623 + 7 uncommitted changes) — report GAP unless closed
- [ ] training-data converter — UNRESOLVED-EXCLUDED (recorded in map GAP section; not part of this setup)
- [ ] PROJECT 2501 / go50-lab — UNRESOLVED-EXCLUDED (recorded in map GAP section; not part of this setup)
- [ ] Ledger history data present at ~/ledger/ledger-*.jsonl (operator-copied) OR explicitly reported absent
- [ ] Secrets present by NAME only (GitHub credential, CF_API_TOKEN, CF_ACCOUNT_ID, NVIDIA NIM key) — report names, never values

**Expected result today: 11 of 29 components VERIFIED, 18 GAP,
2 UNRESOLVED-EXCLUDED.** That is the truth of the estate's git state on
2026-12-05, not a failure of this setup. Closing the gaps is estate-side
work (commit + push the diverged trees, version the unversioned trees);
when the operator says a gap is closed, re-grab that component and
re-check its tree sha against §2.

— Prepared by Muse, 2026-12-05 (v2). Evidence: `CENSUS.md` alongside this
file (~/workspace/factory-1to1/).
