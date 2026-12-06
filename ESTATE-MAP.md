# ESTATE MAP — How Lucidota Is Actually Set Up, Explicitly

Operator order: Dec 5, 2026 ~16:16 PST — "all the little models, full wiring
map, full fucking MAP of how you have it all setup, explicitly."

Built: Dec 5, 2026 (census run, live reads only) by Muse.
Method: every entry below was read from its live source on this VM during
this run — config files on disk, `cron.list` / `hooks.list` tool output,
systemd unit files in `~/workspace/*/systemd/`, `systemctl` state, process
list, and the estate's own reports. Nothing is copied from the task brief.
Anything not verifiable in this run is marked **UNKNOWN** with the reason.
Secrets are named only, never valued. Companion documents (separate lanes,
not edited here): `CENSUS.md` and `QODER-SETUP-INSTRUCTIONS.md` in this
same directory — this map is the third document: the *running system*,
not just the factory code.

Counts carry denominators throughout. Verification states use the estate
ladder: DISCOVERED / SPECIFIED / IMPLEMENTED / BUILD-VERIFIED /
TEST-VERIFIED / INTEGRATION-VERIFIED / OPERATIONALLY-VERIFIED, plus
PROVEN / DISPROVEN / UNKNOWN where a claim is binary-testable.

---

## 1. THE LITTLE MODELS

### 1(a) The 41-model portfolio — source of truth

- Auditor report: `TINY-MODELS-41-PORTFOLIO-AND-WIRING-REPORT.md`
  (28,576 chars, read in full this run). On-disk copies:
  `~/workspace/rea-lab/eatme-drinkme/EMD-REA-12/TINY-MODELS-41-PORTFOLIO-AND-WIRING-REPORT.md`
  and the Drive original (Dec 1, 2026).
- Grounding registers: `~/workspace/abolish-bureaucracy/starve/harvest-l2/`
  — `CANDIDATES.jsonl` (22 rows), `CANDIDATES-STRATEGIC.jsonl` (7 rows),
  `CANDIDATES-ADDENDUM.jsonl` (6 rows), `HARVEST.md`,
  `DYNAMIC-GOVERNANCE.md`; plus `starve/tiny-stack/INVENTORY.md` for the
  10 workload models.
- Implementation census + closure (INT-028, Dec 1, 2026), read in full:
  `starve/IMPLEMENTATION-CENSUS.md` and `starve/IMPLEMENTATION-CLOSURE.md`.
- Goal workspace: `~/workspace/goals/41-tiny-models-in-lucidota-main-build/`
  — contains only `GOAL.md` (goal_352858a2cd2a) plus empty
  `files/`, `hidden_files/`, `briefs/`, `crons/`, `agent_notes/`,
  `references/spaces/`. **The goal's own files are empty; the work product
  lives in the starve tree above, not in the goal workspace.** GOAL.md
  states the wiring intent verbatim: wire every ADOPT/ADAPT model into the
  main build, one shared sparse-accumulator primitive for the NNUEs,
  Kitsune merged into KitNET as the AfterImage extractor, runtime-loaded
  packs under lease, Nerve out (never located), pattern-only models get
  slots without fabricated weights.
- Disposition arithmetic (operator-approved, Dec 1–3, 2026, from estate
  memory corroborated by the report): of 41 — **ADOPT 7 / ADAPT 13**
  (= 20 wired-in scope), **REJECT 6**, the rest DEFER / EXCLUDED /
  PATTERN-ONLY / workload-group. Only ADOPT+ADAPT were ordered wired
  (Dec 3 execution order). Nemotron Embed and VibeThinker are OUT of the
  L2 loop by operator correction.

### 1(a.1) All 41, by group, with auditor verdicts (from the report, §2)

**Group A — Native Rust streaming & drift primitives (5)**
| # | Model | Verdict in report | Notes |
|---|---|---|---|
| 1 | rill-ml | KEEP — primary backbone | Pure Rust 1.5.6, MIT; bundles ADWIN, Page-Hinkley, LinUCB, OnlineModelSelector. Crate itself BLOCKED offline (see closure). |
| 2 | driftwatch | KEEP — batch drift slot | Rust 0.1.0, MIT; PSI/KL/JS/KS windowed. |
| 3 | ADWIN | KEEP — wire via rill-ml | Implemented natively in tiny-watchers (below). |
| 4 | Page-Hinkley | KEEP — wire via rill-ml | One owner only (rill-ml path chosen). |
| 5 | RLS (Recursive Least Squares) | KEEP — pure Rust ~60 LOC | With diagonal regularisation. |

**Group B — Streaming anomaly & OS boundary (7)**
| # | Model | Verdict | Notes |
|---|---|---|---|
| 6 | eBPF-Jev | KEEP — patch unsigned hot-swap first | Harvested packs: `ebpf_jev_gbdt.bin` 1.3 KB, `ebpf_jev_model.bin` 21 KB in `starve/ebpf-jev/harvest/`. Kernel test BLOCKED (bpf() EPERM, 0/1 in sandbox). |
| 7 | LODA | KEEP — top anomaly slot, with attribution | Clean-room Rust in tiny-watchers. |
| 8 | Streaming Half-Space Trees | KEEP — drift-adaptive anomaly slot | In tiny-watchers. |
| 9 | KitNET | KEEP on-demand (nonlinear fallback) | In tiny-watchers (`kitnet.rs`). |
| 10 | Kitsune | MERGE into #9 | Kitsune = KitNET + AfterImage extractor; implemented as part of KitNET, no separate entry survives. |
| 11 | DROCC | WRONG FOR L2 — deferred/excluded in report; later bounded-tabular probe implemented in tiny-watchers (`drocc.rs`, always-abstain class behaviour at scale noted) | Deep NN in upstream form; estate version is a bounded tabular reimplementation. |
| 12 | TinyML IDS | KEEP — harvest pinned upstream | Pinned: KuznetsovKarazin/iot-audit (MIT, pure C). Estate shapes in `tiny-watchers/src/ids.rs` (IdsLogReg + IdsTreeEnsemble). |

**Group C — Ultra-compact classifiers & policy distillation (6)**
| # | Model | Verdict | Code |
|---|---|---|---|
| 13 | Tsetlin Machine | KEEP — highest-leverage classifier | `tiny-watchers/src/tsetlin.rs` |
| 14 | VIPER | KEEP — core 95/5 distillation bridge | `tiny-watchers/src/trees.rs` (ViperTree) |
| 15 | INTERPRETER | KEEP on-demand (oblique swap-in for VIPER) | `trees.rs` (ObliqueTree) |
| 16 | Bonsai | KEEP — nonlinear classifier slot | `tiny-watchers/src/bonsai.rs` (EdgeML Bonsai — distinct from REA-05 Bonsai ternary quantisation, §1(d)) |
| 17 | ProtoNN | KEEP on-demand, with distance abstention gate | `tiny-watchers/src/protonn.rs` |
| 18 | FastGRNN / FastRNN | KEEP — sequence / agent-loop watcher | `tiny-watchers/src/fastgrnn.rs` |

**Group D — Graph planning & strategic routing (4)**
| # | Model | Verdict | Code |
|---|---|---|---|
| 19 | D* Lite | KEEP — L1 deterministic core (not a learned model) | `tiny-watchers/src/dstar.rs`; runs in parallel evaluation with Turtle Ants RankEdge (`turtleant.rs`, restored, ACTIVE) |
| 20 | GOOSE / WL-GOOSE | KEEP on-demand, linear configuration only, licence UNKNOWN in report | `tiny-watchers/src/goose.rs` |
| 21 | CFR (tabular) | KEEP niche — adversarial probe scheduling only | `tiny-watchers/src/cfr.rs` |
| 22 | Deep CFR | WRONG FOR L2 — excluded as a model; probe implementation in `cfr.rs` always abstains at estate scale (pinned by test) | — |

**Group E — Dynamical systems & alternative representations (6)**
| # | Model | Verdict | Code / state |
|---|---|---|---|
| 23 | SINDy (PySINDy) | KEEP offline/niche only — never on discrete event logs | `tiny-watchers/src/sindy.rs` |
| 24 | Nerve | WRONG AS ENTRY — DEFER-UNTIL-LOCATED. **0 hits estate-wide** (capability registry + workspace). GHOST. Nerve-1 is a separate external item (operator on DecideAI waitlist) — not this entry. | No artifact exists. |
| 25 | DMD (PyDMD) | WRONG for current estate — dormant in report; implemented in seam anyway | `tiny-watchers/src/dmd.rs` |
| 26 | Echo State Networks | KEEP on-demand (continuous forecasting) | `tiny-watchers/src/esn.rs` |
| 27 | HDC / VSA | MERGE into graphapp::AdaptiveEncoder in report; seam implementation exists | `tiny-watchers/src/vsa.rs` |
| 28 | LDC | WRONG — EXCLUDE in report (patent US20230409871 + no code + unverified 320 B claim). Later estate work (INT-028 follow-up) PROVED the 320 B paper accounting and built a faithful trait port | `starve/ldc/ldc-probe` + `tiny-watchers/src/ldc_wrap.rs` |

**Group F — Chess / game-tree NNUEs (3) — all PATTERN-ONLY**
| # | Model | Verdict |
|---|---|---|
| 29 | Minifish | Pattern only — do not run binary (licence UNKNOWN, likely GPL-family). Pattern residue = sparse-accumulator primitive. |
| 30 | Sable NNUE | Extract incremental accumulator pattern; runtime-loaded wsig packs only, never `include_bytes!`. |
| 31 | Luminex NNUE | MERGE into #30 — MIT format spec only; Luminex engine is GPLv3, untouched. |
Primitive implemented once: `tiny-watchers/src/nnue.rs`
(descriptor `sparse-accumulator-nnue`; incremental == from-scratch proven
exactly, integer arithmetic).

**Group G — The 10 small neural workload models ≤3B (excluded from the
pure-L2 loop by operator correction)**
| # | Model | State on disk / disposition |
|---|---|---|
| 32 | Nemotron-3.5-Embed-1B (Q8_0) | ON DISK 1,220,295,616 B; llama.cpp harness `local-embed/`; 2,820 banked vectors verified (per closure). L3 embedding point specified, not built into L2. |
| 33 | Nemotron-3-Embed-1B | Inventoried only. |
| 34 | bge-small-en-v1.5 | Inventoried only. |
| 35 | bge-base-en-v1.5 | Inventoried only. |
| 36 | MiniLM-L6-v2 | Inventoried only. |
| 37 | bert-base-uncased | Inventoried; no integration proposed (legacy). |
| 38 | prompt-guard | External API only (Groq), verified by invocation 2026-12-01; L5 guardrail slot. |
| 39 | Qwen3-0.6B (llm.asm) | Report said NOT ACQUIRED; a 610 MB `Qwen3-0.6B-Q8_0.gguf` IS present at `starve/tiny-stack/models/` (download receipt Dec 1 23:24) — acquisition happened after/around the inventory; L3/L4 status UNKNOWN beyond presence. |
| 40 | Qwen2.5-0.5B | Inventoried only. |
| 41 | vibethinker-3b-q4_k_m | ON DISK 1,929,902,784 B at `~/workspace/phone-agent/models/vibethinker-3b-q4_k_m.gguf`; historically operated in phone-agent; never benchmarked (adequacy UNKNOWN). OUT of L2 by operator order. |

### 1(a.2) Where the code actually lives, and its verified state

- **The seam:** `~/workspace/abolish-bureaucracy/starve/tiny-watchers/` —
  one zero-dependency, std-only Rust crate behind one trait
  (`TinyModelOrganelle`: `pack_sha256`, `signal_class`,
  `infer(&[f64]) -> ModelOutput { score, confidence, verdict
  PROVEN/DISPROVEN/UNKNOWN, attribution }`). 25 source files in `src/`
  (listed in the closure; sizes 2,452–63,446 B; `compose.rs` is the
  registration seam at 63,446 B).
- **Verified state (INT-028 closure, Dec 1, 2026):** `cargo test
  --offline` on the real tree: **180/180 lib tests + 1/1 registration
  integration test passing**; **27 capability descriptors** registered in
  `tests/compose_registration.rs`, each proven to agree with its live
  instance (digest pin, signal class, abstain floor). Every model
  carries at least one abstention / out-of-distribution negative control
  through the public `infer()` gate.
- **Counts (closure, reconciled):** 32 unique register capabilities —
  **26 resting at UNDERSTOOD + IMPLEMENTED + COMPOSABLE** in the seam
  (the NNUE primitive serves 3 register rows), **1 implemented but not
  composable in-seam** (eBPF-Jev — kernel boundary), **2 blocked with
  exact reason** (rill-ml — external crate unavailable offline;
  estate Nerve — unlocated), **1 operator-external** (tracking only),
  plus the 10 workload models with integration points specified for 9
  and none proposed for 1 (bert-base-uncased).
- **Wired into the main build?** NO — proven not yet, by the wiring
  programme's own census. The programme's records live at
  `~/workspace/tiny-models-wiring/` (BASELINE.md, CENSUS.md/.json,
  PROGRESS.md, REGISTRY-PROTOCOL.md — all read this run; an earlier
  draft of this section wrongly implied the tree was absent: the tree
  exists, only the final WIRING-REPORT.md does not). Established by
  those records:
  - In-scope set is **28 of 41** (PROGRESS.md disposition: 28 IN /
    13 OUT, 28 + 13 = 41 ✓; the OUT 13 = Nerve, Deep CFR, PyDMD, and
    all 10 Group G workload models). Census grades of the 28:
    **24 IMPLEMENTED / 4 SPECIFIED**; the pattern trio is served by the
    `nnue.rs` primitive; rill-ml / driftwatch / heuristic-search / cfr
    crates are ALL ABSENT from the offline registry — native in-crate
    implementations carry the seats.
  - **Louisiana main build = `~/workspace/OPERATION-LOUISIANA/src`**
    (Cargo workspace, 14 members). Baseline (Dec 3, 2026, pre-change):
    **507 passed / 0 failed** on the dirty tree (pristine-HEAD
    expectation 499 by arithmetic, not measured). CENSUS.md headline,
    verbatim in substance: **"Wiring into Louisiana main build: NONE
    YET"** — grep for `TinyModelOrganelle|tiny_watchers|tiny-watchers`
    over the Louisiana tree returned 0 hits at census time. A copy of
    the crate exists as uncommitted work in the Louisiana tree
    (`crates/tiny-watchers/`, +206 tests per the Dec 3 reconciliation)
    — presence in the tree is not workspace membership.
  - PROGRESS.md lane state at its last record: lanes A (census),
    B (baseline), C (registry protocol) COMPLETE; lane D (integration:
    crate adoption + packs + loader test + build) DISPATCHED; lane E
    (28 registry seats) pending D; lane F (final verification +
    WIRING-REPORT.md) pending E. **No WIRING-REPORT.md exists** — the
    programme's own completion artifact was never produced.
  - Registry facts (REGISTRY-PROTOCOL.md, recomputed): the live
    registry is 296 records, hash-chain valid 296/296 end-to-end;
    sanctioned appends are consolidation-style merge scripts, NOT the
    capreg CLI (whose schema is the older one — and whose serve.rs
    canonicalisation bug on non-ASCII records is documented there).
  - Pack files: NONE for tiny-watchers models (all algorithm/code with
    runtime-constructed digest-verified packs; quoted pack sizes are
    in-test trained state). The only trained pack files in scope are
    eBPF-Jev's two .bins — **with NO wsig sidecars** (a governance gap
    against the rule in the next bullet, recorded as found).
  - A second programme tree exists: `~/workspace/tiny-models-standup/`
    (the Dec 3 "stand them up and prove them against real inputs"
    order): batch drivers 1–5 (`batch{1..5}-driver.py`, repair
    drivers, per-batch prompts/outputs/repairs — DRIFT-REPLAY,
    JEV-E2E, LOADER-GATE, JEV-SCORER, E2E-DISPATCH) and a
    `crate-test.log`. Its completion state is not summarised in any
    report read this run — **standup outcome UNKNOWN** beyond the
    artifacts' presence.
- **Governance rule for every pack (even a 300 B net):** runtime-loaded
  under lease, never compile-time-embedded; packs carry a wsig1 Ed25519
  sidecar + registry record pinning pack SHA-256, config, signal class,
  abstain floor. Load failure → BLOCKED receipt, never silent fallback.
  Abstention contract: deterministic feature extractor + abstain floor →
  UNKNOWN → escalate. Signal classes: 8 defined, 7 of 8 have registered
  instances; KernelSyscall's only capability is eBPF-Jev (the named
  exception).

### 1(b) The LLM cascade — as configured on disk

Source read this run: the Exchange Worker (`~/workspace/exchange/`,
`wrangler.toml`: name `lucidota-exchange`, D1 binding `EXCHANGE_DB`,
database `exchange`, cron trigger `*/30 * * * *`, secret name
`EXCHANGE_KEY` — value never read) and the EPIC2 reports in the same
tree, which record live job routes. The cascade as recorded in live
Exchange job traffic (Dec 5, 2026):

1. `moonshotai/kimi-k3.1-pro` (Kimi K3.1 Pro) — cascade head
2. `mistralai/mistral-large-4-1t-a52b` (Mistral Large 4) — fallback
3. `stepfun-ai/step-5-preview` (StepFun Step-5)
4. `nvidia/nemotron-3-ultra-550b-a55b` (Nemotron 550B)

Rules attached (estate standing orders, corroborated in the EPIC2
record): NO-CAP RULE for generative one-shots; Mistral runs on NVIDIA
NIM via the Exchange claimant, never the operator's own Mistral key;
cascade triggers on provider-side failure of the head, not on task
failure (the EPIC2 record shows a case where the cascade was
specifically NOT triggered because the failure was not provider-side).
v0.7.5 lease rule in production: claim `lease_expiry = claimed_at +
deadline_s + 300`.

**ai-router worker (separate system):** `~/workspace/free-stack/workers/ai-router.js`
— an OpenAI-compatible free-AI failover router (Cloudflare Worker).
Read this run: 90 s logical-request deadline, 1 MB body cap, circuit
breaker (3 consecutive failures → open, escalating backoff
30/60/120/300 s ±25% jitter), long-window quota-exhaustion handling
(429 with retry-after > 3600 s marks a lane quota-down, not throttled),
global admission backstops (600 RPM default, 50 max in-flight),
200-entry cache. Its OpenRouter free pool is **discovered from the
provider catalog at runtime**, not a static list. Access is via the
`local-ai-router` skill with a vault-stored router key (name only).
Note: eventd's `geppetto` watch (§2) watches this file — a change to
`ai-router.js` fires a geppetto wave.

### 1(c) NIM battery state

Source: `~/workspace/atlas-mapping/ke-003/wiring/model-tests.jsonl` —
99 probe rows, 12 unique models. Latest row per model
(2026-12-05T21:19:41Z battery): **12 of 12 SERVES**:

`minimaxai/minimax-m3.1-flash`, `mistralai/mistral-large-4-1t-a52b`,
`moonshotai/kimi-k3.1-pro`, `nvidia/ising-calibration-1.5-31b`,
`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`,
`nvidia/nemotron-3-ultra-550b-a55b`, `nvidia/nemotron-3.5-bolt-e4b`,
`nvidia/nemotron-3.5-lightning-30b-a3b`,
`nvidia/nemotron-3.5-super-vl-120b-a12b`, `poolside/laguna-xs-2.1`,
`stepfun-ai/step-5-preview`, `thinkingmachines/inkling-2-small`.

Change of note: kimi-k3.1-pro was DOWN (503-overloaded) at the
2026-12-05 02:32 MST battery and SERVES again at 21:19Z. A `nim-model-battery`
cron (every 6 h, §2) keeps this longitudinal. Probes per row:
ping / rate / reason (+ needle32k on some). SERVES means the ping probe
answered; per-probe pass/fail varies inside rows (e.g. Kimi's latest
SERVES row in the Dec 4 battery had rate/reason failing) — SERVES is a
reachability verdict, not a quality verdict.

### 1(d) Local model artifacts on disk

| Artifact | Path | Size / state |
|---|---|---|
| Qwen4-35B-A3B (target of EAT ME / DRINK ME) | NOT downloaded whole (113.65 GB checkpoint, HF rev `849378c8db0d4537b7c6731738147378729d8920`). No Qwen4 artifact existed in the estate before Experiment B (REA-12 finding). | — |
| Experiment B weights (layer-20 slice only) | `~/workspace/rea-lab/eatme-drinkme/EXPERIMENT-B/weights/` | `embed_tokens.bf16` 1,017,118,720 B; `L20_gate_up.bf16` 1,073,741,824 B; `L20_down.bf16` 536,870,912 B; shared/router tensors 1–2 MB each; `tiktoken.model` 4,827,458 B; custody in `weights/CUSTODY.json` (SHA-256). |
| Experiment B results | `.../EXPERIMENT-B/results/` | stage1.json + saliency spectra (`saliency.npz`, calibration/holdout arrays). Stages 1–5 code present (`code/stage1..stage5*.py`). Final synthesis / Pareto assembly: see §1(e). |
| Qwen3-0.6B Q8_0 GGUF | `starve/tiny-stack/models/Qwen3-0.6B-Q8_0.gguf` | 610 MB per `ls -lh`; download receipt in the same directory. |
| VibeThinker-3B Q4_K_M GGUF | `~/workspace/phone-agent/models/vibethinker-3b-q4_k_m.gguf` | 1,929,902,784 B. |
| Nemotron-3.5-Embed-1B Q8_0 | per closure: on disk 1,220,295,616 B, harness `local-embed/` | Exact path not re-verified this run — **UNKNOWN** (closure is the source). |
| eBPF-Jev packs | `starve/ebpf-jev/harvest/` | 1.3 KB + 21 KB bins (above). |
| Training data (Adaption) | `~/workspace/training-data/adaption/` | `sft.jsonl`, `dpo.jsonl`, `MANIFEST.json`, `RUN-SHEETS.md`, `emit_adaption.py` — the Dec 5 package (7,064 SFT / 40 DPO; also on Drive, MD5-verified). |
| LoRA planning | Estate planning docs only (FintanLabs/Troy-Clifford deep-dive, per-request adapter hot-swap pattern, hard top-1 router) — ingested in the training-data store, verified there Dec 5. No LoRA adapter weights for the Qwen4 bank exist; REA-08 REJECTED LoRA for the bank on measurement. | — |
| Bonsai (quantisation, REA-05) | A *method* verdict (adopt ternary g128), not an artifact: bank 64.42 GB → 7.05 GB at 1.0 BPW-class. No converted bank exists on disk. The `~/workspace/local-ai/` tree + `docs/BONSAI-ROUTER.md` + receipts are a separate local-ai routing experiment — do not conflate. | — |

Qwen4 architecture facts the EMD campaign proved (for the map reader):
40 layers = 10×(3 Gated DeltaNet + 1 sparse attention); 256 experts,
top-8; routed bank 32.21B params = 64.42 GB; n-gram table 20.48B =
40.96 GB; active/token 3.32B; PLE at exactly one layer; MTP = one full
MoE layer, unimplemented in reference code.

### 1(e) Experiment B / EMD assembly state

- EMD missions REA-01…REA-12: **12 of 12 reports exist** on disk
  (`EMD-REA-01/` … `EMD-REA-12/`, each with `REPORT.md`).
- Experiment B (one-layer surgery, layer 20): §4 statement recorded
  pre-execution; code for stages 1–5 present; results present through
  the stage outputs listed in §1(d). **Its final spectrum verdict and
  the EMD Pareto assembly / 1→4-layer scale-up decision are NOT in a
  report on disk in this run — state: RUNNING/UNRESOLVED in the record,
  verdict UNKNOWN here.** The REA-06 U6 arm result file
  (`EMD-REA-06/fixture/hostrun/result_U6.json`) was not verified in
  this run — UNKNOWN.
- Assembly recipe (REA-08, measured): REAP → Joint-ITQ init →
  layer-sequential hidden-state distillation, lr 4e-5–2e-4 (2e-3
  diverged — proven ceiling); full-bank recovery ≈70 GPU-hr per 1B
  tokens; Experiment A (grand challenge) has no named provider and no
  spend authorised in the record.

---

## 2. FULL WIRING MAP

### 2.1 eventd — the local event bus

- Code: `~/workspace/eventd/` (Rust, tokio). Binary:
  `target/release/eventd`; supervisor binary: `eventd-supervise`.
- Config: `~/workspace/eventd/eventd.toml` (read in full this run).
  State dir `~/workspace/eventd/state/`; outbox
  `state/events.jsonl` (**67,487 lines** at census); heartbeat
  `state/heartbeat` every 30 s; `state/eventd.pid`, `state/supervise.lock`,
  `state/supervise.log`, per-watch `seq_*.txt` offsets, archive dir
  `state/archive/`.
- Backpressure/dedup (config): max 64 concurrent actions; dedup window
  300 s; outbox hard cap 256 MiB (268,435,456 B) — at cap, emit refuses,
  never silently sheds; at 75%, consumer-acknowledged archival of the
  prefix every registered consumer has consumed.
- Registered outbox consumers (5): `eventd-alerts`, `redteam-wave-done`,
  `friends-reply-watch`, `cancan-refresh` (line-offset, offset files
  under `~/hooks/state/<name>/offset`), and `falkordb-ingest`
  (byte-offset, `~/workspace/falkordb-local/ingest_eventd.state`).
- **Watches: 37 active `[[watch]]` blocks** (plus 4 commented-out /
  disabled blocks preserved verbatim: gmail-incoming,
  hypertimeline-audit, hypertimeline-scoreboard, ember-guard,
  friends-reply). Full active list, id → kind → emit_kind:
  lane (interval 300 s → lane.alert), corpus (file → corpus.diff),
  geppetto (file → geppetto.wave), geppetto-drop (file →
  geppetto.wave), rust-src (file → rust.rebuild), ledger-alerts
  (ledger tail on `~/ledger/ledger-0001.jsonl`, pattern
  `"verdict": "alert"` → ledger.alert), compute-snapshot (interval
  600 s → compute.snapshot), vault-kpxc (file → vault.kpxc_import),
  redteam-src (file → redteam.wave, exit 2/3), forks-upstream
  (interval 3600 s → forks.upstream), checkpoint-refresh (file →
  checkpoint.refresh), hypertimeline-falsification (file →
  hypertimeline.fix-done), hypertimeline-worklogs (file →
  hypertimeline.wave-done), canary-aws / canary-env / canary-wallet /
  canary-ssh (file → canary.trip), resource-governor (interval 60 s →
  resource.alert), capreg-sock (interval 120 s → capreg.recovered),
  cancan-data (file → cancan.data_changed), cancan-dspy (file →
  cancan.dspy_optimized), keeper-guard (interval 120 s →
  keeper.recovered), wreck-canon-github-surface / -one-pager /
  -outreach (file → canon.check), apploop-outbox (file →
  apploop.escalated), apploop-receipts (file → apploop.receipt),
  devloop-legallibrary-observe / devloop-noter-observe (file →
  devloop.observe-fail), devloop-legallibrary-receipts /
  devloop-noter-receipts (file → devloop.receipt), factory-doctor
  (interval 300 s → factory.sweep), disk-free (interval 300 s →
  disk.low), cutecity-theme-a-probe (file → cutecity.probe),
  census-incremental (file → census.change), capreg-reconciliation
  (file → capreg.reconciliation), estate-backup-registry (file →
  estate.backup).
- Supervision: systemd unit `eventd-supervise.service` — canonical copy
  at `~/workspace/eventd/systemd/eventd-supervise.service`
  (ExecStart `.../target/release/eventd-supervise`, WorkingDirectory
  `~/workspace/eventd`, `Environment=HOME=/home/hatch` — mandatory, the
  supervisor panics without it, Restart=on-failure). Live state at
  census: unit **active/running**, supervisor PID 2053 in
  `/system.slice/`, daemon PID 2056, exe-verified. `/etc/systemd/system/`
  holds only a seeded copy — it does NOT survive VM replacement; the
  home copy is canonical and the watchdog hook re-seeds it (§2.2).
- Doctrine: events primary, timers backstop-only. Watches fire
  subprocesses directly; only outbox events that need judgment wake an
  agent, via hooks.

### 2.2 Hooks (from `hooks.list`, this run)

35 hook definitions total: **14 enabled, 21 disabled.**

Enabled (id — poll — script):
- `eventd-supervisor-watchdog` — 120 s — `~/hooks/scripts/eventd-supervisor-watchdog.sh` — re-seeds the systemd unit from the home copy and revives supervisor+daemon after VM replacement (proven repeatedly, incl. Dec 5 22:08Z and Dec 6 00:05Z recoveries, zero event loss both times).
- `eventd-graph-ingest` — 60 s — `eventd-graph-ingest.sh` (FalkorDB ingest leg).
- `eventd-alerts` — 60 s — `eventd-alerts.sh` — **disabled in hooks.list** (see gap note below).
- `atlas-slack-wake`, `atlas-slack-wake-main`, `atlas-slack-wake-ke003` — 60 s each — Slack #claude-atlas wake paths (KE-003).
- `doomsday-activation` — 60 s — fail-closed activation gate for OPERATION DOOMSDAY (ENABLED, exactly-once via ACTIVATED.json + 6 h lease).
- `falkordb-local-sup` — 300 s — FalkorDB local supervision.
- `ferry-drive-order` — 300 s.
- `gem-wake-key-watch` — 60 s.
- `luci2ota-boot` — 120 s.
- `nim-claimant` — 120 s — `nim-claimant.sh` — the Exchange claimant drain path on this VM (see §2.4).
- `telemetry-timer-guard` — 180 s — guards/reinstalls the telemetry timer.

Disabled (21): bounded-build-sweep, cancan-refresh, correction-run-on-clear,
eventd-alerts, eventd-watchdog (superseded by the supervisor watchdog),
friends-reply-watch, fullsend-wave-done, graph-hacks-devgraph,
graph-hacks-prep, hypertimeline-extracts, litebox-wave-done,
liteboxd-watchdog, mint-claimant, msx-recovery-retry, nemotron-watchdog,
never-done (+ -backup/-city/-memory/-skidz), redteam-wave-done,
wash-rinse, write-layer-recovery.
**Note the tension:** `eventd-alerts` and `redteam-wave-done` are
registered eventd outbox *consumers* in eventd.toml while their hooks
are disabled — archival accounting still tracks their offsets; agent
wake on those classes is currently OFF. Recorded as found, not judged.

Hook scripts live in `~/hooks/scripts/` (38 files incl. `.sig`
sidecars); hook state in `~/hooks/state/`.

### 2.3 Crons (from `cron.list`, this run)

28 schedules listed: 24 system `feed-pulse-*` (hourly, system-managed),
1 system `profile-image` (168 h), and 3 user/goal jobs:

| id | schedule | owner / purpose |
|---|---|---|
| `eventd-backstop` | every 10 min | goal:estate-telemetry-and-build-checkpoints — relaunch eventd if dead (backstop to the watchdog hook; events-primary doctrine) |
| `nim-model-battery` | every 6 h | goal:claude-atlas-convergence-mapping — longitudinal NIM probes writing `model-tests.jsonl` (§1c) |
| `mike-painting-daily-outreach` | daily 10:47:23 (user tz) | goal:sale-of-mike-painting-untitled-2026 — 50 emails/day |

Plus, on disk under the telemetry goal's cron definitions
(`~/workspace/goals/estate-telemetry-and-build-checkpoints/crons/hourly/`):
`estate-telemetry-hourly` (interval 1 h) — the PRESENTER job: runs
`python3 ~/workspace/telemetry/presenter.py` (a deterministic program,
not an agent narrative), reads `presenter-out/post.md` +
`attachment.txt`, posts verbatim, and only then marks presented via
`presenter.py --mark-presented`. It never runs checkpoint.py and never
edits metrics by hand. **This job did not appear in the `cron.list`
output returned this run — presence is proven by its definition file;
scheduler registration state is UNKNOWN from this run's evidence.**

The Exchange governor cron is NOT a Muse cron — it is the Cloudflare
Worker's own cron trigger (`*/30 * * * *`, §2.4).

### 2.4 The Exchange

- Worker: `lucidota-exchange` at
  `https://lucidota-exchange.cutecity.workers.dev`; source
  `~/workspace/exchange/` (worker.js + the v0.7.5 Rust/wasm line);
  production version **0.7.5** (health 0.7.5 (42/656/11); wasm sha256
  `14f32edf…`, 1,752,627 B; js `0c3c24f0…`, 27,675 B — from the deploy
  record).
- Storage: D1 database `exchange` (binding `EXCHANGE_DB`), plus KV
  used during deploys (temp namespaces are deleted after use).
- Governor: the Worker's `scheduled()` handler on cron `*/30 * * * *`
  (wrangler.toml, verified). It sweeps expired claims and replans
  DEFERRED jobs. **Do not run `deploy-governor.py` as-is** — it would
  reset the cron to */5 (standing warning in the estate record).
- Claimant drain path: submission returns a start receipt only;
  execution happens when a claimant drains DEFERRED jobs. On this VM
  the drain leg is the `nim-claimant` hook (120 s poll, enabled)
  driving claimants against NIM; the cascade in §1(b) is the provider
  order inside a claim. Fault-injection proven live (late completion →
  409 "claim expired").
- Auth: bearer `EXCHANGE_KEY` (Worker secret; local copy
  `~/.exchange_key`, mode 600, 44 B — name and metadata only, value
  never read here). Missing key = 503 fail-closed (wrangler comment).
- Known open wound: EPIC2 close-out executions have died silently
  ~2–6 min after claiming during the provider call (three perfect
  envelopes, no completion/receipt/artifact); cause UNKNOWN; Kimi
  original at defer 6 of cap 8.

### 2.5 Composed organism / dispatcher path

- The composed organism is **not a separate tree**: it is the
  `dispatcher` binary in `organelles/crates/guardwire-graph` (per the
  composed-organism skill + factory census). Workspace:
  `~/workspace/organelles/` — organelle-host, surfaces
  (surface-mcp / surface-rest / surface-unix), guardwire-graph, and
  ~49 ref-*/guard crates.
- Governor: `wreck-governor` inside `~/workspace/wreck/` (with
  wreck-graph, wreck-protocol, wreck-adapters, wreck-worker,
  wreck-wasm, wreck-submit, wreck-canon, wreck-demo).
- Dispatch Fabric: `~/workspace/dispatch-fabric/` (own crates/,
  organelles/, spec/).
- Factory engine (job-claim engine): `~/workspace/factory-engine/` —
  single-file Rust + live runtime state (`queue.sqlite`, `worktrees/`,
  `engine.pid`); not a git repo (see CENSUS.md).
- eventd `factory-doctor` watch (§2.1) supervises factory jobs
  (bounded repairs: 3/job/24h, backoff, fail-closed on unknown;
  disarm by deleting `~/workspace/factory-remediator/ARMED`).
- Tiny-model seam (§1a.2) composes into this path via capability
  descriptors + the capability registry (`~/workspace/capability-registry/`,
  supervised by eventd's capreg-sock + capreg-reconciliation watches).

### 2.6 TransLink repeater + poller

- Worker: `https://translink-repeater.cutecity.workers.dev`; source
  `~/workspace/translink-repeater/` (worker.js / worker-main.js,
  gtfsrt.js, wrangler.toml, KV namespace SNAP
  `afd887dd573b405d8f2897c673568cc6`, keys snap:vehicles|trips|alerts).
- Poller (VM-side EXTRA STEP, labelled as such in its own docstring):
  `poller.py` in the same tree — fetches GTFS-RT feeds
  (vehicles/trips/alerts) from `gtfsapi.translink.ca` through the
  Secure Vault surrogate (the Worker's own fetch gets 403 from
  TransLink; the surrogate egress gets 200), decodes with gtfsrt.js,
  POSTs snapshots to the Worker's `/snap/<feed>` ingest, gated by the
  `POLLER_TOKEN` Worker secret (local token file
  `~/workspace/keys/translink-poller-token`, mode 600 — name only).
  The TransLink API key itself is never present in the poller process.
  Default interval 30 s. Runs as a transient systemd unit with
  egress-proxy env — **dies on VM replacement, relaunched manually**
  (no unit file in a workspace systemd/ dir was found this run;
  `poller.pid`/`poller.log` live in the tree). The durable fix on
  record: a poller on a residential-IP host feeding the same endpoint.
  At census time no poller process was visible in `ps` — **running
  state UNKNOWN/down at census instant**.

### 2.7 Telemetry

- Producer (deterministic, no model): systemd timer
  `estate-telemetry.timer` (OnCalendar `*:05:00`, Persistent=true) →
  `estate-telemetry.service` (oneshot, `python3
  ~/workspace/telemetry/checkpoint.py`, WorkingDirectory
  `~/workspace/telemetry`). Canonical unit copies:
  `~/workspace/telemetry/systemd/`. Live at census: timer
  loaded/active/waiting; service inactive/dead between runs (normal
  for oneshot). The timer is **boot-scoped — VM replacement deletes
  the installed units**; copies in the workspace tree are the restore
  source, and the `telemetry-timer-guard` hook (180 s) guards it.
- Presenter: the hourly presenter cron (§2.3) posts the checkpoint
  verbatim; production and presentation are separate by doctrine —
  any recurring deterministic operation invoking a model is an
  architectural defect.

### 2.8 Connectors and MCP servers actually configured

System connector docs: `/opt/hatch/connectors/` — **~190 connector
directories** present (full list in the connector index; estate-relevant
ones below). Custom connectors: `~/workspace/custom-connectors/` —
**17 entries**:

| Custom connector | Purpose (from its doc/dir name) |
|---|---|
| custom.cutecity-mcp | Cute City MCP |
| custom.decide | Decide (api.trydecide.ai) — estate auditor of record; **SUSPENDED by operator order Dec 1 — no calls until lifted** |
| custom.github | GitHub via vault-stored PAT (the working write route; `bin/github_api.py`) |
| custom.legacy-blinkinbox | Disposable inboxes / OTP |
| custom.legacy-cerebras | Cerebras API |
| custom.legacy-cloudflare | Cloudflare API via legacy CLI suite (`bin/cf.py`, `cf-lanectl.py`, `cf-kv.py`, `cf-inventory.py`) — card-free route, currently blocked by the rejected token (§4) |
| custom.legacy-decodo | Decodo |
| custom.legacy-deepseek | DeepSeek |
| custom.legacy-groq | Groq (prompt-guard's route, §1a Group G) |
| custom.legacy-notion-external-agents | Notion External Agents |
| custom.legacy-nvidia-nim | NVIDIA NIM (the cascade/battery provider route) |
| custom.mem0-mcp | Mem0 hosted MCP (agent memories) |
| custom.pixelart-local | Local pixelart-mcp (stdio, nothing leaves the machine) |
| custom.pixellab | PixelLab MCP — NOT connected (awaiting token) |
| custom.rea-local | REA MCP server, local stdio (morluto/rea) |
| custom.scram | Scram |
| custom.slack-limits | Slack limits amendment to the system slack connector |

System connectors the estate's running systems actually lean on
(verified by use in the records above, not by the full catalogue):
cloudflare, github, gmail, google_drive, google_calendar,
google_docs/sheets/slides, slack, figma, notion, dropbox, spotify,
tailscale, onepassword, muse_mail. The other ~175 system connector
docs are platform-provided capability, not estate wiring — presence in
`/opt/hatch/connectors/` ≠ configured ≠ used. Credential values were
not read for any of them; estate secrets live in the Secure Vault /
connector surrogates, with local name-only exceptions noted in §3.

### 2.9 The ledger

- `~/ledger/` — append-only. Live file `ledger-0001.jsonl`
  (**24,610 lines**, 28 MB at census), written only via
  `~/ledger/ledger.py` (23 KB, appends from the main chat only, per
  estate rule). Supporting: `id-index.sqlite`, `embeddings.sqlite`
  (25 MB), backups under `~/ledger/backups/`, dated `.bak-*` snapshots.
  10 GB rule: at 10 GB the helper refuses writes → notify operator,
  index, compress, archive, rotate (not near: 28 MB of the current
  file).
- eventd consumes the ledger one-way: the `ledger-alerts` watch tails
  `ledger-0001.jsonl` for `"verdict": "alert"` → `ledger.alert` events.
  Nothing writes to the ledger from eventd.

### 2.10 Edge list (A → B, mechanism, trigger)

```
operator (Zack) → Muse main chat        | chat message            | operator action
Muse main chat → subagent lanes        | subagent dispatch       | task assignment
Muse main chat → ledger                | ledger.py append        | every action/decision (main chat only)
ledger → eventd                          | ledger tail watch       | line matching "verdict": "alert"
estate trees (files) → eventd            | inotify file watches    | file change, debounce 5–300 s
timers inside eventd → eventd watches    | interval watches        | 60–3600 s (lane, compute-snapshot, resource-governor, capreg-sock, keeper-guard, factory-doctor, disk-free, forks-upstream)
eventd → watch actions                   | subprocess exec         | watch fire (exit-code gated: fire_on_exit)
eventd → outbox events.jsonl             | append (fsync-class)    | every fired event (dedup 300 s, cap 256 MiB)
outbox → hooks                           | offset-file polling     | hook poll 60–300 s
hooks → agent wake                       | wake() in hook script   | actionable event classes only
eventd-supervisor-watchdog (hook) → systemd | re-seed unit from ~/workspace/eventd/systemd/ + enable --now | supervisor+daemon both dead (VM replacement)
systemd → eventd-supervise → eventd      | flock supervisor        | unit start / daemon death (respawn ~1 s, zero event loss proven)
eventd-backstop (cron 10m) → eventd      | relaunch check          | backstop only
estate-telemetry.timer (systemd) → checkpoint.py | OnCalendar *:05 UTC | hourly, deterministic, no model
presenter cron (1h) → presenter.py → chat | coded transport        | PRESENT decision by the program only
Exchange client → Exchange Worker        | HTTPS + bearer EXCHANGE_KEY | job submission (start receipt only)
Exchange Worker scheduled() → governor   | Cloudflare cron */30    | sweep expired claims, replan DEFERRED
governor → job (DEFERRED) → claimant     | claim + lease (expiry = claim + deadline + 300 s) | claimant drain
nim-claimant hook (120 s) → claimants    | hook wake               | DEFERRED work present
claimant → NIM providers                 | Exchange claimant call  | cascade: Kimi K3.1 Pro → Mistral Large 4 → StepFun Step-5 → Nemotron 550B (provider-side failure only)
nim-model-battery cron (6h) → NIM        | probe suite             | writes model-tests.jsonl (SERVES map)
ai-router Worker → free providers        | OpenAI-compatible failover, breaker + quota-down lanes | LLM request via local-ai-router skill (vault router key, name only)
organelle-host → surfaces (mcp/rest/unix) | organelle composition  | dispatcher (guardwire-graph binary) execution
wreck-governor → factory jobs            | governor verification   | job completion receipts
factory-doctor (eventd watch) → factory-remediator | interval 300 s, exit 2 | unhealthy/non-terminal factory job
capability-registry → router/capindex    | registry records + leases | tiny-model pack admission (wsig verify + SHA-256 + lease; fail → BLOCKED receipt)
tiny-watchers seam → descriptors         | compose.rs registration | 27 descriptors, digest-pinned
TransLink API → poller.py                | vault surrogate egress (key never in process) | 30 s poll cycle
poller.py → repeater Worker /snap/<feed> | HTTPS POST + POLLER_TOKEN | each decoded snapshot
repeater Worker → KV SNAP → game client  | KV read                 | SkidZ client fetch
FalkorDB (local redis, PID 2023) ← eventd-graph-ingest hook + falkordb-ingest consumer | byte-offset ingest, MERGE by event id | outbox growth
Slack #claude-atlas → atlas-slack-wake hooks → agent | 60 s poll      | KE-003 thread activity
estate-backup registry → eventd watch → estate-backup sweep | sweep-trigger.log append | registry save (detached sweep, single-flight flock)
checkpoint-vault ← checkpoint-refresh watch | falsification.jsonl change | pins seq + head hash out-of-band (555/444 tripwire tree)
canary files → canary-trip.sh → ledger alert → eventd | file modification | honeypot touch (CANARY-001..004)
```

### 2.11 Diagram (generated from the edge list above)

```mermaid
flowchart TD
    OP[Operator Zack] -->|chat| MAIN[Muse main chat]
    MAIN -->|dispatch| LANES[Subagent lanes]
    MAIN -->|ledger.py append, main-chat only| LED[(Ledger ledger-0001.jsonl)]
    LED -->|tail watch: verdict=alert| EVD
    FILES[Estate file trees] -->|inotify watches| EVD
    EVD[eventd - Rust tokio<br/>37 watches, outbox events.jsonl] -->|subprocess| ACT[Watch actions]
    EVD -->|outbox append| OUT[(events.jsonl<br/>67,487 lines, cap 256 MiB)]
    OUT -->|offset polling| HOOKS[Hooks - 14 enabled / 35]
    HOOKS -->|wake| MAIN
    WD[eventd-supervisor-watchdog hook] -->|re-seed unit| SYS[systemd]
    SYS -->|supervise, flock| EVD
    CRONB[eventd-backstop cron 10m] -->|backstop| EVD
    TEL[estate-telemetry.timer :05] -->|checkpoint.py, no model| TELD[Telemetry checkpoints]
    TELD -->|presenter.py| PRES[Presenter cron 1h] -->|verbatim post| MAIN
    EXC[Exchange Worker v0.7.5<br/>D1 + cron */30 governor] -->|DEFERRED jobs| CLAIM[Claimants via nim-claimant hook]
    CLAIM -->|cascade| NIM[NIM: Kimi → Mistral → StepFun → Nemotron 550B]
    BAT[nim-model-battery cron 6h] -->|probes| NIM
    AIR[ai-router Worker] -->|failover| FREE[Free provider pool]
    ORG[organelles: host + surfaces] --> DISP[dispatcher - guardwire-graph]
    DISP --> GOV[wreck-governor]
    GOV --> FAC[factory-engine / factory jobs]
    FDOC[factory-doctor watch] --> FAC
    CAP[capability-registry + leases] -->|wsig + SHA + lease gate| TINY[tiny-watchers seam - 27 descriptors]
    TINY -.->|compose| ORG
    TLAPI[TransLink GTFS-RT] -->|vault surrogate| POL[poller.py - VM extra step]
    POL -->|POST /snap| REP[translink-repeater Worker] --> KV[(KV SNAP)] --> GAME[SkidZ client]
    OUT -->|byte-offset ingest| FALK[(FalkorDB local)]
    SLACK[Slack #claude-atlas] -->|atlas-slack-wake hooks| MAIN
```

---

## 3. THE SETUP MAP — this VM as it stands

### 3.1 Machine

- Disk: `/dev/mapper/rv` 250 GB total, **172 GB used / 78 GB free
  (70%)** at census (`df -h /home/hatch` — the truth on this btrfs
  volume; `du` overcounts via shared extents).
- Home: `/home/hatch`. Workspace: `~/workspace` — **1,188 top-level
  entries** at census. `/tmp` is a 512 MB tmpfs (never a build target
  dir; its exhaustion killed a VACUUM in the Dec 5 training-data run —
  labelled EXTRA STEP whenever used as fallback).
- Egress: all traffic transits the platform proxy
  (`hatch-egress-proxy:3128`); direct connections fail. Per-host
  allowlist: github.com / api.github.com / crates.io are REFUSED at
  CONNECT (403) from shell tools — GitHub work goes through the
  connector route, crates through the USTC mirror verified against
  Cargo.lock checksums.

### 3.2 Workspace layout — the trees that run the system

(1,188 top-level entries exist; this is the operational subset with
roles. Campaign/research trees not listed here are data, not wiring.)

| Tree | Role |
|---|---|
| `~/workspace/eventd/` | Event bus (daemon, supervisor, config, state) — §2.1 |
| `~/workspace/organelles/` | Organelle workspace: host, surfaces, guardwire-graph/dispatcher, ~49 ref/guard crates |
| `~/workspace/wreck/` | Governor workspace (wreck-governor + graph/protocol/adapters/worker/wasm/submit) |
| `~/workspace/dispatch-fabric/` | Dispatch Fabric (crates, organelles, spec) |
| `~/workspace/factory-engine/` | Job-claim engine + live queue state (unversioned) |
| `~/workspace/exchange/` | Exchange Worker source + reports + deploy tooling |
| `~/workspace/proof-ledger/` | `pl` claim-state tool (Rust, `rs/`) |
| `~/workspace/ledger-graph/`, `~/workspace/manualforge/`, `~/workspace/watchtower/` | Ledger graph view; manuals generator; observability dashboard (all git-MATCH per CENSUS.md) |
| `~/workspace/capability-registry/` | Capability registry + capreg guard/reconciliation |
| `~/workspace/abolish-bureaucracy/starve/` | Tiny-models programme: harvest-l2 registers, tiny-watchers seam, tiny-stack, ldc, ebpf-jev (2.2 GB for all of abolish-bureaucracy) |
| `~/workspace/tiny-models-wiring/` | The 41-models wiring programme records: BASELINE (Louisiana 507/0 green), CENSUS (28 in scope), PROGRESS, REGISTRY-PROTOCOL; final WIRING-REPORT.md absent |
| `~/workspace/tiny-models-standup/` | Dec 3 standup programme: batch drivers 1–5, per-batch prompts/outputs/repairs, crate-test.log |
| `~/workspace/OPERATION-LOUISIANA/` | The main build (48 GB — largest tree on the VM): `src/` is the 14-member Cargo workspace + git repo |
| `~/workspace/sun-eater/` | Total Assurance Closure campaign (18 GB) |
| `~/workspace/wiring-audit/` | Wiring audit tree (14 GB) |
| `~/workspace/factory-takeover-2026-11-24/` | Factory takeover campaign records (10 GB) |
| `~/workspace/rea-lab/` | REA laboratory (upstream REA pin, vibe-churn, eatme-drinkme, results register) — constitution DRAFT, ratification pending |
| `~/workspace/training-data/` | Deterministic training-data converter + adaption package |
| `~/workspace/telemetry/` | Telemetry producer (checkpoint.py), presenter, systemd unit copies |
| `~/workspace/translink-repeater/` | TransLink repeater Worker + VM poller |
| `~/workspace/falkordb-local/` | Local FalkorDB (redis-server on 6379, running PID 2023 at census) + eventd ingest state |
| `~/workspace/estate-backup/` | Estate backup tool + sweep (eventd-watched registry) |
| `~/workspace/checkpoint-vault/` | Out-of-band checkpoint pins (not a git repo; 555/444 tripwire) |
| `~/workspace/free-stack/workers/` | ai-router Worker source |
| `~/workspace/goals/` | Goal workspaces (26 goal dirs at census) — GOAL.md + files/ + hidden_files/ + crons/ per goal |
| `~/workspace/custom-skills/` | 94 custom skill dirs |
| `~/workspace/custom-connectors/` | 17 custom connectors (§2.8) |
| `~/workspace/factory-1to1/` | This map + CENSUS.md + QODER-SETUP-INSTRUCTIONS.md |
| `~/ledger/` | The append-only ledger (outside workspace; §2.9) |
| `~/hooks/` | Hook scripts (`scripts/`) + hook state (`state/`) |
| `~/memory/`, `~/MEMORY.md` | Agent memory tree (people/groups indexes, daily logs) |

### 3.3 Toolchain

- **Pin: Rust `channel = "1.99.0"`** where pinned (factory-engine
  worktrees, memory-system `rust-toolchain.toml`). No
  `rust-toolchain.toml` exists in the core factory trees themselves
  (searched, per CENSUS.md). Installed and verified this run:
  `rustc 1.99.0 (b940084d7 2026-09-28)`, `cargo 1.99.0 (5f94df478
  2026-08-27)` via `~/.cargo/bin`.
- Installed cargo tools (census Dec 2, re-listed this run):
  cargo-audit, cargo-clippy, cargo-deny, cargo-miri, cargo-ndk,
  wasm-bindgen, worker-build. NOT installed: cargo-bloat,
  cargo-llvm-lines, cargo-machete, cargo-semver-checks, twiggy,
  wasm-opt — never cite their output.
- Coding-agent CLIs in `~/workspace/.npm-global/bin`: `gemini`,
  `copilot` (device-code auth only). `gh` on this VM is authed as a
  different account and the estate PAT file is dead (401) — GitHub
  writes use the vault-PAT connector route only.

### 3.4 Where state lives

| State | Location | Notes |
|---|---|---|
| eventd outbox + offsets + heartbeat | `~/workspace/eventd/state/` | Survives VM replacement (home dir); daemon does not |
| Ledger | `~/ledger/ledger-0001.jsonl` + sqlite indexes | Append-only; main-chat writes only |
| Capability registry | `~/workspace/capability-registry/` | + sun-eater closure-matrix as a derived input to reconciliation |
| Factory job queue | `~/workspace/factory-engine/queue.sqlite` + worktrees | Live state, explicitly NOT part of a 1:1 code replica |
| Exchange state | Cloudflare D1 `exchange` + Worker secrets | Off-VM by design |
| Telemetry checkpoints | `~/workspace/telemetry/` | Deterministic producer; presenter watermark in presenter program state |
| FalkorDB graph | `~/workspace/falkordb-local/` | Merged KE-003 graph (5,144 nodes / 76 edges at last record) |
| Training-data store | `~/workspace/training-data/` | Converter store (489,039 records, Dec 5) |
| Hypertimeline corpus | `~/workspace/drive-archive-embed/work/state-2026-11-18.sqlite` (live) | 1,100,276 chunks baseline; frozen Nov 23 snapshot in `~/workspace/db-backup-2026-11-23/` |
| Secrets | Secure Vault / connector surrogates | Local name-only exceptions: `~/.exchange_key` (600), `~/workspace/keys/translink-poller-token` (600), `~/workspace/keys/GEMINI_KEY`, dead `~/workspace/keys/GITHUB_PAT` (401 — do not use) |

### 3.5 What survives a VM replacement — and what doesn't

| Thing | Survives? | Recovery mechanism |
|---|---|---|
| Everything under `~` (workspace, ledger, memory, hooks, eventd state) | YES | — (home is durable) |
| eventd daemon + supervisor processes | NO (processes die) | systemd unit re-seeded from `~/workspace/eventd/systemd/` by the eventd-supervisor-watchdog hook; daemon respawns under supervisor; outbox intact (proven Dec 5–6, zero loss) |
| `/etc/systemd/system/*.service` copies | NO (`/etc` is a cache) | Re-seeded from home copies (eventd by watchdog hook; telemetry by telemetry-timer-guard hook) |
| estate-telemetry.timer installed units | NO (boot-scoped) | Workspace copies in `~/workspace/telemetry/systemd/` + timer-guard hook |
| TransLink poller (transient unit + proxy env) | NO | Manual relaunch (no automated mechanism on record) |
| FalkorDB process | NO | `falkordb-local-sup` hook (300 s) |
| Shell git / GitHub API from VM | N/A | Proxy-blocked by design; connector route is the path |
| Cloudflare deployed Workers (Exchange, repeater, ai-router) | YES (off-VM) | Redeploy from workspace sources via connector route |

### 3.6 Standing recovery order (as practised, Dec 5–6)

1. Home-dir state is truth; never rebuild state from memory.
2. Watchdog hook re-seeds systemd units from home copies → supervisor
   starts → eventd respawns → heartbeat + outbox line count verified
   non-decreasing.
3. Backstop cron (10 min) catches what the hook misses.
4. Timer-guard hook restores the telemetry timer; presenter resumes
   from its watermark (never regenerates).
5. Transient units (TransLink poller) are relaunched manually and the
   relaunch is reported as an EXTRA STEP, never as the standard path.
6. Anything not recovered by a named mechanism above is UNKNOWN until
   a live check establishes it.

---

## 4. GAPS AND UNKNOWNS

1. **Tiny-models wiring into the main build: NOT DONE, per the
   programme's own census.** `~/workspace/tiny-models-wiring/` exists
   (BASELINE / CENSUS / PROGRESS / REGISTRY-PROTOCOL) and its CENSUS.md
   states wiring into the Louisiana build was NONE at census time,
   with integration lanes D–F pending and no WIRING-REPORT.md ever
   produced. The seam is TEST-VERIFIED and composable (27
   descriptors); whether lane D landed after PROGRESS.md's last
   record is UNKNOWN from the records read. The Dec 3 standup
   programme (`~/workspace/tiny-models-standup/`, batches 1–5) likewise
   has artifacts but no completion report read in this run.
2. **Goal workspace for the 41 models is empty** (GOAL.md only) — all
   evidence lives in the starve tree; anyone looking in the goal first
   will conclude nothing exists.
3. **Presenter cron registration: UNKNOWN.** The
   `estate-telemetry-hourly` definition file exists under the goal's
   crons/, but the job did not appear in this run's `cron.list`
   output (28 schedules). Whether the scheduler currently holds it was
   not established.
4. **TransLink poller running state: UNKNOWN/down at census** — no
   poller process in `ps`; it is a transient unit with no automated
   recovery, so its state at any given moment needs a live check.
5. **Nemotron-3.5-Embed-1B exact on-disk path: UNKNOWN** in this run
   (the closure records size + harness + 2,820 verified vectors; the
   path was not re-read).
6. **Experiment B final verdict + EMD Pareto assembly: UNKNOWN** —
   stage outputs exist; no synthesis report on disk in this run.
   REA-06 U6 arm result not verified in this run.
7. **EPIC2 close-out silent-death cause: UNKNOWN** (three perfect
   envelopes, executions die ~2–6 min into the provider call; Kimi
   original defer 6/8).
8. **Cloudflare card-free route: BLOCKED on the token** — the
   operator-supplied token is rejected by Cloudflare (verify 401 /
   accounts 403, Dec 5); the CLI suite exists and is proven, the
   credential is the gap. Fix is operator-side (an "Edit Cloudflare
   Workers" template token).
9. **Factory-on-git gaps** (from CENSUS.md, not re-derived here):
   5 of 15 factory components grabbable 1:1; organelles / wreck /
   dispatch-fabric / proof-ledger DIVERGED; eventd /
   capability-registry ABSENT from GitHub; factory-engine / ledger-rs
   / IX / sandbox UNVERSIONED. The v2 widened census (PRAXIS, KEN,
   REA, derivatives) is a separate lane's revision, in flight.
10. **eventd consumer/hook tension:** eventd-alerts and
    redteam-wave-done are registered outbox consumers with disabled
    hooks — wake behaviour for lane.alert / redteam.wave classes is
    off; whether that is intended at this date is UNKNOWN.
11. **Qwen3-0.6B GGUF status beyond presence: UNKNOWN** (610 MB file +
    receipt exist; the auditor report called it not-acquired; no
    benchmark or wiring record read in this run).
12. **Hook/cron counts are point-in-time** (Dec 5, 2026 census):
    35 hooks (14 enabled), 28 crons listed + 1 definition-file-only
    presenter. Both change as lanes land; re-run `hooks.list` /
    `cron.list` before quoting them as current.

— Muse, Dec 5, 2026. Read-only census; no live config was changed;
no ledger append was made by this lane.
