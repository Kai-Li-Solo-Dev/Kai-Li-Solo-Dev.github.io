# Verifiable Results Ledger (Zhiyi & ReHarn)

All metrics cited in the essay (*Human, Agent, System: Why Prediction Needs a Harness*) come directly from committed benchmark ledgers, case studies, and signed-off unified diffs. Machine-readable copy: [`results.json`](results.json).

---

## 1. Zhiyi — Greenfield & Full Rebuild (`Map -> Zone`)

### 1a. Self-Rebuild (`v0.1` -> `v0.2.0`, PR #162)

Source: [`Zhiyi/docs/case-studies/v020-rebuild.md`](https://github.com/Kai-Li-Solo-Dev/Zhiyi/blob/main/docs/case-studies/v020-rebuild.md)

| Metric | `v0.1` | `v0.2.0` | Delta |
|---|---:|---:|---:|
| Files in `zhiyi/` | 92 | **52** | **-43%** |
| Lines of code in `zhiyi/` | 18,574 | **9,292** | **-50%** |
| Functions over `CC > 10` (Core) | 37 | **0** (14 Core units, all `CC <= 6`, `<= 25` lines/fn) | Eliminated |
| Runtime Python dependencies | 1 (`ruff`) | **0** (pure Python 3.11+ stdlib) | Zero deps |
| Blind Core tests + E2E glue tests | Scattered | **853 blind + 21 E2E** | Manifest-hashed |
| Core regressions across `r1 -> r7` real-machine loop | — | **0** (all bugs surfaced in Layer 2 Glue seams) | — |

### 1b. `local-vault` Benchmark (Rust + TypeScript Markdown Engine, Run 2)

Source: [`Zhiyi/benchmarks/README.md`](https://github.com/Kai-Li-Solo-Dev/Zhiyi/blob/main/benchmarks/README.md)

| Group | Hard Checks | Policy | nloc | Max CCN | Fn > CCN 10 | Fn > CCN 15 | Session Tokens / Time |
|---|---:|---:|---:|---:|---:|---:|---|
| **A — Zhiyi** | 152 / 154 | 48 / 51 | **396** | **9** | **0** | **0** | ~360k new tokens, 29 min (pipeline $0.08) |
| **A1 — Zhiyi (LoRA rebuild, corrected map)** | **154 / 154** | 48 / 51 | 455 | 10 | **0** | **0** | ~289k new tokens, 47 min (pipeline $0.20) |
| **C — Plain Opus + Zhiyi's `structure_map.md`** | **154 / 154** | **51 / 51** | 1,290 | 24 | 7 | 2 | **88k tokens, 5.2 min** |
| **B — Plain Opus** | 153 / 154 | 51 / 51 | 1,581 | 22 | 8 | 3 | 108k tokens, 8.0 min |
| **D — Plain Haiku** | **154 / 154** | 49 / 51 | 1,509 | 21 | 12 | 4 | 140k tokens, 6.0 min |

> **Honest trade-off:** Group A missed 2 hard checks (`<h7>` was not capped in its unit spec) and paid ~3x more maintainer tokens than a single-shot chat. Rebuilding from the corrected map (A1) closed both misses while keeping `0` functions over CCN 10. Giving *only* the map to Plain Opus (Group C) cut its tokens and LOC compared to unguided Opus (Group B), proving the map itself transfers — while the deterministic pipeline is what enforces the complexity ceiling.

---

## 2. ReHarn — Surgical Reconstruction of Existing Open-Source Repos (`Map-to-Env` + `Zone`)

Source: [`benchmarks/open_repo_targets.md`](https://github.com/Kai-Li-Solo-Dev/ReHarn/blob/main/benchmarks/open_repo_targets.md)

### 2a. Signed-Off Reconstructions (`KP4 VERDICT: PASS`)

| Repository | Pinned Ref | Repo LOC | Preserved Files (SHA-256 Identical) | Reconstructed Units | Target Max CC (Before -> After) | Blind Tests | Upstream Tests (Regressions) | Signed-Off Patch |
|---|---|---:|---:|---:|---:|---:|---:|---|
| `lexiforest/curl_cffi` | `0.18.0b1 @ 2002eb0` | 13,653 | **25 / 28 (89.3%)** | 3 | **115 -> <= 6** | 129 PASS | **462 PASS (0)** | [`curl_cffi_2002eb0_kp4.diff`](https://github.com/Kai-Li-Solo-Dev/ReHarn/blob/main/benchmarks/patches/curl_cffi_2002eb0_kp4.diff) |
| `pypa/wheel` | `main @ f5ccd6d` | 2,641 | **11 / 15 (73.3%)** | 4 | **26 -> <= 6** | 147 PASS | **75 PASS (0)** | [`wheel_f5ccd6d_kp4.diff`](https://github.com/Kai-Li-Solo-Dev/ReHarn/blob/main/benchmarks/patches/wheel_f5ccd6d_kp4.diff) |
| `kislyuk/argcomplete` | `main @ b3d7e03` | 2,191 | **11 / 15 (73.3%)** | 4 | **15 -> <= 5** *(preserved `_shlex.py` max CC 74 untouched)* | 124 + 149 subtests | **79 OK (0)** | [`argcomplete_b3d7e03_kp4.diff`](https://github.com/Kai-Li-Solo-Dev/ReHarn/blob/main/benchmarks/patches/argcomplete_b3d7e03_kp4.diff) |
| `jaraco/jaraco.context` | `v6.0.1 @ 088151e` | 356 | 0 / 1 (single-file pkg) | 1 | **<= 5** *(CVE-2026-23949 Zip Slip `ALLOWED -> BLOCKED`)* | 63 PASS | — | [`jaraco.context_v6.0.1_088151e_kp4.diff`](https://github.com/Kai-Li-Solo-Dev/ReHarn/blob/main/benchmarks/patches/jaraco.context_v6.0.1_088151e_kp4.diff) |

### 2b. Human Restraint Triage (Scanned, Deliberately Not Reconstructed)

| Repository | Pinned Ref | Repo LOC | Outcome | Why Human Chose Not to Reconstruct |
|---|---|---:|---|---|
| `pypa/pipx` | `1.22.0 @ 0804e40` | 28,207 | `audited_clean` | KP0+KP1a passed (`58/62` preserve); H1 review confirmed a healthy codebase with no practical user-facing vulnerability worth rewriting. |
| `jpadilla/pyjwt` | `2.15.1 @ 6908581` | 3,287 | `audited_clean` | Upstream already closes `alg=none`, key confusion, and SSRF; not worth churning over minor defense-in-depth edges. |
| `mpdavis/python-jose` | `3.5.0 @ 018b310` | 3,099 | `abandoned_upstream` | Confirmed live CVE-2026-85394, CVE-2026-120459, and JWE padding oracle; human declined to invest in an unmaintained library. |

---

## 3. ReHarn Self-Upgrade Trajectory (`0.4.2` -> `0.6.0`)

ReHarn dogfooded its own KP0–KP4 pipeline five consecutive times to harden itself:

| Version | Base Commit | Total Units | Preserved Units | Blind Tests (+ Subtests) | Real `bwrap` E2E | Key Structural Milestone | Patch |
|---|---|---:|---:|---:|---:|---|---|
| `0.4.2` | `b6374d4` | 23 | 18 | 303 (+61) | 3/3 | Host-Agent CLI verbs (`doctor`, `init`, `scan`, `gate`, `packet`, `export-patch`, `report`) | [`reharn_self_b6374d4_kp4.diff`](https://github.com/Kai-Li-Solo-Dev/ReHarn/blob/main/benchmarks/patches/reharn_self_b6374d4_kp4.diff) |
| `0.4.3` | `3fd6c42` | 23 | 14 | 368 (+86) | 3/3 | Zero `"*"` env waivers, `0o600` key custody, >64KB FD-3 pipe fix | [`reharn_self_3fd6c42_kp4.diff`](https://github.com/Kai-Li-Solo-Dev/ReHarn/blob/main/benchmarks/patches/reharn_self_3fd6c42_kp4.diff) |
| `0.4.4` | `d3bb949` | 23 | 14 | 426 (+89) | 3/3 | Host-Agent `bwrap`/FD-3 custody by default, dual-level scan | [`reharn_self_d3bb949_kp4.diff`](https://github.com/Kai-Li-Solo-Dev/ReHarn/blob/main/benchmarks/patches/reharn_self_d3bb949_kp4.diff) |
| `0.5.0` | `c70e12a` | 24 | 10 | 538 (+240) | 3/3 | 4-port Supply architecture, Parent Supervisor (`PR_SET_DUMPABLE=0`), anti-forgery | [`reharn_self_c70e12a_kp4.diff`](https://github.com/Kai-Li-Solo-Dev/ReHarn/blob/main/benchmarks/patches/reharn_self_c70e12a_kp4.diff) |
| `0.6.0` | `4b28b69` | 29 | 14 | **641 (+242)** | 3/3 | Decomposed 2,725-line `local_gates.py` into 5 units; **`0` dark spots (`1,153/1,153` hit)**; Operator-Separated HMAC receipts | [`reharn_self_4b28b69_kp4.diff`](https://github.com/Kai-Li-Solo-Dev/ReHarn/blob/main/benchmarks/patches/reharn_self_4b28b69_kp4.diff) |
