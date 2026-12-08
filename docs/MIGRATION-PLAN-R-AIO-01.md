# AIO core-language migration plan (R-AIO-01)

- **Status:** proposed, needs Bino approval
- **Row:** R-AIO-01, core-language migration plan
- **Repo:** `cryptonomicsed-byte/AIO`
- **Baseline:** `main` at `a9eb6f77cd2617705b382f32ee7288c3a7becbb5` (2026-05-25)
- **Prepared by:** Repo · AIO (P2 · OSOVM)
- **Date:** 2026-12-07
- **Review path:** independent agent review, then Bino approval. This document does not approve itself.

## 1. Summary

AIO keeps Move as its core language. The token economy, receipts, escrow, mode gating, oracle bond and treasury rules are Sui Move, because AIO is the Ṣàngó home for reputation, receipts, tokenomics and Sui contracts.

The repository is a Phase-1 skeleton, not an implementation. It has 8 Move modules in 147 non-blank code lines, 4 operator shell scripts in 59 lines, and 2 TypeScript service stubs in 21 lines. It has no tests, no CI, and no agent birth. A full byte-identical copy of the Move package also sits inside Vantage at `backend/routers/aio/`, which must be consolidated so there is one source of truth.

The plan is five staged steps. Every stage has a parity test. No code changes happen in R-AIO-01. R-AIO-02, R-AIO-03 and R-AIO-04 stay unstarted until Bino approves this plan.

```mermaid
flowchart LR
  subgraph today["Today: two copies, no parity"]
    A1["AIO/sources (8 Move modules)"]
    V1["Vantage/backend/routers/aio/sources<br/>byte-identical copy"]
  end
  subgraph target["Target: one Move home, thin edges"]
    M["AIO Move core<br/>economic state of record"]
    S["Shell<br/>operator runbooks only"]
    T["TypeScript<br/>read-only observers"]
    G["Go bridge (later, R-AIO-04)<br/>Ọya, settlement transport"]
    M --- S
    M --- T
    G --> M
  end
  V1 -. "S1: delete duplicate" .-> M
```

## 2. Measured baseline

ECC's `eco.json` records `Move 65%, Shell 26%, TypeScript 9%` from a tokei scan on 2026-11-10. A re-count on the baseline commit gives the same ratio:

| Layer | Files | Non-blank, non-comment lines | Share | Role today |
|---|---:|---:|---:|---|
| Move | 8 | 147 | 64.8% | Core economic modules, Phase-1 skeleton |
| Shell | 4 | 59 | 26.0% | Operator runbooks for publish, init, mode, oracle, root |
| TypeScript | 2 | 21 | 9.3% | Event indexer stub, oracle stub |
| **Code total** | **14** | **227** | **100%** | |

The counts exclude 11 extensionless design-document dumps at the repository root. Those files hold 50,138 lines of prose and are not source code. tokei ignores them, but they dominate the checkout (2.2 MB) and obscure what the repository actually contains.

## 3. What is actually in the repo

### 3.1 Move modules

| Module | What it does | State of record | Gap |
|---|---|---|---|
| `config.move` | Shared `Config` with elder set, one-time init | Elders | No rotation, no removal, no timelock |
| `governance.move` | `require_elder` assertion helper | None | Helper only, no proposal or vote path |
| `mode.move` | Normal/Degraded/Halted, elder-gated setters | Mode | Single elder signature is enough |
| `escrow.move` | Generic coin escrow, client release or refund, emits receipt event | Escrow balance | `create` is declared as an `entry` function that returns `Escrow<T>` and never transfers the object |
| `receipts.move` | Elder-gated `ActiveRoot` sealing | Active root | No verification, no history, no linkage to escrow |
| `oracle.move` | Bonded operator registration in SUI | Operator bond | No slashing, no withdrawal, no quorum |
| `events.move` | `WorkReceiptEvent` for escrow release | Event schema | Amount is recorded, but no tithe field |
| `treasury.move` | One calculator: `inflows_90d * 70 / 100` | None | Legacy 70% UBI cap, predates locked R1 and R2 |

### 3.2 Shell

Four scripts: `deploy.sh`, `set_mode.sh`, `register_oracle.sh`, `submit_root.sh`. They use `set -euo pipefail` and environment variables, and they call the Sui CLI. They contain no economic policy. They are operator glue, not a core language.

### 3.3 TypeScript

- `services/indexer/src/index.ts` subscribes to package events and prints them. Read-only.
- `services/oracle/src/index.ts` logs a ready line and does nothing else. It has no signing path today.

### 3.4 Findings

| ID | Severity | Finding | Evidence |
|---|---|---|---|
| F1 | P0 | No agent birth. The 8 modules create objects, not citizens. | `sources/*.move`, no birth module; matches `eco.json` P0 |
| F2 | P0 | A full duplicate Move package lives in Vantage. | `Vantage@0f8fa4f:backend/routers/aio/`, 8/8 modules and all scripts byte-identical |
| F3 | P1 | The package likely does not compile. `escrow::create` is an `entry` function with a return value, and the returned `Escrow` is never transferred. Sui entry functions must return unit. Separately, the modules use Move 2024 `public struct` syntax while `Move.toml` declares no edition. | `sources/escrow.move:21-24`, `Move.toml`, `sources/*.move` |
| F4 | P1 | No tests and no CI. There is no parity harness to prove a migration safe. | no `tests/`, no workflow files |
| F5 | P1 | Legacy economics drift. The only treasury rule is a 70% UBI cap with no approved basis in R1 or R2, and no module implements the 3.69% Èṣù tithe. | `sources/treasury.move:3` |
| F6 | P2 | `deployment/testnet.json` is not valid JSON. It contains literal `\n` bytes instead of line breaks. | `deployment/testnet.json` |
| F7 | P2 | Sui dependencies are pinned to `rev = "main"`, so builds are not reproducible. | `Move.toml:5-6` |
| F8 | P3 | 11 extensionless design dumps at the root hold 50,138 lines and are mistaken for code or docs structure. | root listing in Appendix A |
| F9 | P3 | License is BSL 1.1 with production use prohibited until the change date (2028-03-22) or a separate agreement. `eco.json` reports `NOASSERTION`. | `LICENSE`, `README.md` badge |

F3 is a static finding. No Sui toolchain is installed in this workspace, so no build was executed. Verifying or fixing it belongs to R-AIO-03, not this row.

## 4. Target architecture

### 4.1 Move stays the core

Move owns every state-changing economic operation:

- escrow creation, release and refund
- work receipts and active-root sealing
- mode, elder configuration and governance checks
- oracle registration and bond custody
- the 3.69% Èṣù tithe calculation
- future agent birth and citizenship records (R-AIO-02)

The reason is the polyglot map: Ṣàngó is Move and owns reputation, receipts, tokenomics and Sui contracts, with `AIO` named as a Ṣàngó home. Economic state must be atomic and verifiable on Sui, not held in a Python router or a TypeScript process.

The core must be real code. Today it is thin and partly stub. The answer is to grow the Move package under R-AIO-02 and R-AIO-03, not to wrap a TypeScript or Python implementation and call it Move.

### 4.2 Shell stays operator-only

Shell is acceptable for local operator runbooks: publish, init, set mode, register oracle, submit root. It must not become a service, hold policy, or run unattended with live keys. Its 26.0% share is high only because the Move core is tiny. That share falls as Move grows, so no shell rewrite is needed.

Later hardening, outside this row: idempotent init, argument validation, no `publish.out` left in the tree, pinned Sui CLI version.

### 4.3 TypeScript stays read-only

Under the polyglot map TypeScript is the Human interface. It presents and receives. It must not own economic state, sign economic transactions, or reach private memory.

- Keep the event indexer as a read-only client for Phase 1.
- Keep the oracle service as a stub only. It must never become the oracle signer. Oracle submission belongs to the gated settlement path.
- Add no economic rules to TypeScript.

### 4.4 Go owns the future bridge

The `OSOVM/Vantage -> AIO` gRPC settlement bridge is Ọya work (Go), proposed as P6 and A3. It is R-AIO-04 and is not started. In the target, Go carries settlement requests and never owns policy or keys. AIO Move remains the state of record.

### 4.5 Prohibited shapes

- No second Move package, and no second copy of this one.
- No Move business logic embedded in Vantage's Python backend.
- No economic state of record in TypeScript.
- No off-chain signer that bypasses the Èṣù gate.

## 5. Consolidating the Vantage duplicate

### 5.1 Evidence

`Vantage@0f8fa4f` contains a vendored copy at `backend/routers/aio/`:

- `Move.toml`, `README.md`, `LICENSE`, `deployment/testnet.json`, `docker-compose.yml`
- all 4 shell scripts
- both TypeScript services with `package.json` and `tsconfig.json`
- all 8 Move modules

All shared files are byte-identical to AIO `main`. The only AIO files absent from the Vantage copy are the 11 extensionless root prose dumps. The Vantage copy is therefore a complete duplicate of the code package, not a fork with local changes.

A path scan of the Vantage tree finds no router module named `aio` outside the vendored directory and no file outside it under `backend/routers/`. The directory is a vendored package with no entry point of its own. Import strings live inside Python files, so the Vantage PR must confirm with `git grep` that nothing loads this path dynamically.

### 5.2 Consolidation steps

1. **Freeze the manifest.** Record the per-file SHA-256 values in Appendix B against both repos.
2. **Open one Vantage PR, owned by the Vantage steward.** Delete `backend/routers/aio/` in full. Do not replace it with a submodule; a submodule still vendors source and can drift. Add one line to Vantage's docs pointing to `https://github.com/cryptonomicsed-byte/AIO` at the pinned SHA.
3. **Check callers before deletion.** `git grep -n "routers/aio"` and a search for `aio/sources` must return no live code reference. If a caller exists, stop and port the caller first; do not keep a second copy.
4. **Change nothing in AIO for this step.** AIO is already the canonical copy.
5. **Record the result.** The Vantage PR link and merge SHA go on the R-AIO-01 evidence trail.

### 5.3 Parity test for consolidation

| Check | Pass condition |
|---|---|
| Manifest | All 8 Move modules, 4 scripts and 2 services match the frozen SHA-256 values before deletion |
| References | `git grep` in Vantage returns zero live references to `backend/routers/aio` |
| Package count | Exactly one `Move.toml` with `name = "aio"` across AIO and Vantage |
| AIO build | `sui move build` in AIO still resolves the same module set (run when a Sui toolchain is available; F3 may block until R-AIO-03) |
| Vantage tests | The Vantage backend test suite passes after deletion |
| No loss | Any Vantage-only file found during the diff is ported to AIO first, with its own test |

## 6. Staged migration

| Stage | Repo | Change | Gate | Parity test |
|---|---|---|---|---|
| S0 Baseline | AIO | This document only | Bino approves the plan | `git diff --stat` shows only `docs/MIGRATION-PLAN-R-AIO-01.md`; no source file changes |
| S1 Consolidate | Vantage | Delete `backend/routers/aio/`, add pointer | Vantage owner review, then Bino | Frozen hash manifest matches; zero live references; one `aio` package |
| S2 Hygiene | AIO | Move 11 root prose dumps under `docs/archive/design/`, add doc index | Plan approved | `git diff -M --summary` reports 100% renames; content SHA-256 unchanged; root has no extensionless files |
| S3 Move core | AIO | Fix non-building escrow, add Move tests, add birth, reconcile tithe (R-AIO-02 + R-AIO-03) | Bino approves this plan, then those rows separately | Full Move test matrix in 6.3, every public function has success and failure cases |
| S4 Boundary | AIO + OSOVM/Vantage | Shell stays operator-only; TS stays read-only; Go bridge (R-AIO-04) | Bino approves this plan, then R-AIO-04 separately | Golden settlement fixture decoded by TS and Go matches the Move event field for field; negative cases reject |
| S5 Plan close-out | AIO | Record the independent review and Bino's approval of this document | Independent agent review, then Bino | Plan diff reviewed by a different agent; approval recorded; no source files changed |

S1 to S4 may not start before Bino approves this document. S1 and S2 are cleanup stages after that approval. S3 and S4 are later rows and need their own approvals too. S5 is the close-out for this plan row and does not wait for S1 to S4.

### 6.1 S0 parity

Documentation-only change. The test is a clean tree plus a one-file diff. The baseline SHA in this document must match the commit the review branch was cut from.

### 6.2 S1 parity

Consolidation removes code from Vantage. Parity means no code was lost and no caller broke. Use the manifest in Appendix B, the reference grep, the package count, the AIO build and the Vantage test suite. If any check cannot run, record it as unverified and do not close the stage.

### 6.3 S3 parity matrix

The Move suite must cover, at minimum:

| Module | Success cases | Failure cases |
|---|---|---|
| `config` | init with unique and duplicate elders; `is_elder` true | non-elder returns false |
| `governance` | elder passes | non-elder aborts `9101` |
| `mode` | elder sets normal, degraded, halted | non-elder aborts `9001`; invalid state rejected |
| `escrow` | create, release, refund; event amount equals released amount | non-client release aborts `2004`; double release `2002`; non-client refund `2005`; double refund `2003`; client equals worker `2001` |
| `oracle` | bond at minimum accepted; bond above minimum accepted and stored | bond below minimum aborts `9201`; zero bond rejected |
| `receipts` | elder submits root, fields preserved | non-elder aborts `9101`; malformed root length rejected |
| `tithe` | calculation matches the ruling Bino records in D1 | rounding and remainder match the same D1 ruling; no formula is chosen before it |
| `treasury` | behavior matches the ruling Bino records in D2: remove the 70% calculator, or replace it with a tithe-only helper | behavior matches the same D2 ruling; no treasury formula is chosen before it |
| birth (R-AIO-02 only) | one non-human citizen with one human sponsor; sponsor record bound to a Nostr passkey | duplicate citizen; missing sponsor; any World ID field rejected |

The tithe formula, rounding and remainder are not specified by R1. They are open decision D1 and must not be chosen in this plan or guessed in code.

Parity for refactors means the same inputs produce the same public outputs and events before and after. Parity for new behavior means the locked rules and the named test vectors are the oracle. Passing tests on a stub that does nothing is not parity.

### 6.4 S4 parity

Build one golden fixture: a settlement intent with client, worker, amount, receipt id and mode. Run it through the off-chain decoder and through the Go bridge. Both must produce exactly the Move event fields, including amount and tithe, with an empty diff. Negative cases: halted mode rejects, non-elder rejects, and no agent-owned Àṣẹ balance or object exists after settlement. The exact payout routing under R3 and R4 is open decision D3.

### 6.5 S5 plan close-out

S5 records the evidence for this plan row: the plan diff, the independent review, the frozen manifest and Bino's decision on this document. It is not a gate for later execution and it does not wait for S1 to S4. When the review passes and Bino approves this document, S5 closes R-AIO-01. S1 and S2 then become available, and R-AIO-02, R-AIO-03 and R-AIO-04 may be dispatched as their own rows. This document's approval does not approve their work.

## 7. Locked constraints for later rows

These are constraints, not work for this row. No implementation here.

- **R1, the only tax.** AIO's only tax is the 3.69% Èṣù universal tithe to the Èṣù AIO treasury. No other fee, spread or platform cut may be added.
- **R2, not AIO.** The 50/25/15/10 split and the 1440 inheritance wallets apply only to TechgnØŞ.EXE, never to AIO.
- **R3, human sponsor.** Every non-human citizen (AI, robot, IoT) has a human sponsor bound by a Nostr passkey. World ID is out.
- **R4, no agent-held Àṣẹ.** Agents never hold Àṣẹ. No module may create an agent-owned Àṣẹ balance or object.
- **R6 and R7, gate order.** Birth and act are gated, think is not. The gate order is Èṣù, the 7 hermetic principles, Jev, the no-harm floor, the Council of 12, then the human 13th. Later gates only narrow.
- **R9, no agent money movement.** No money movement, trading, orders or on-chain writes by agents.
- **One package.** No second Move package and no duplicate copy of this one.

## 8. Polyglot compliance

| Rule from START-HERE | How this plan complies |
|---|---|
| Each repo's core language matches its niche | Move stays core because AIO is the Ṣàngó token-economy home |
| The core must be real code, not a cosmetic stub or a wrapper | S3 grows the Move modules and adds tests; no Python or TS wrapper is accepted as core |
| Migration is staged, each stage has a parity test | Five stages, each with a named pass condition |
| Do not invent a second Move package | S1 deletes the Vantage duplicate; one package remains |
| TypeScript presents and receives only | TS stays a read-only client; no signing or economic state |
| Ọya Go owns APIs and gRPC bridges, not policy | S4 puts the settlement transport in Go, with Move as state of record |

## 9. Acceptance

R-AIO-01 is complete when:

1. This plan is on branch `plan/R-AIO-01` with a reviewable link, or the local path and commit SHA are recorded if push fails.
2. A different agent has reviewed it against the polyglot rules and the review passes.
3. Bino approves this document.

R-AIO-01 closes on that review and approval. It does not wait for S1 to S4. The same approval releases S1 and S2 and allows R-AIO-02, R-AIO-03 and R-AIO-04 to be dispatched, but it does not approve their work.

The row does not close on merge of the document alone. Bino's approval is separate and is not granted by this document or by the author.

## 10. Out of scope for this row

- No birth, escrow, oracle or gRPC bridge implementation.
- No Move module added or edited.
- No merge, no force-push, no push to `main`.
- No tick in `NEXT-BUILDS-CHECKLIST.md`.
- No change to `agent-layer/ecc-gate/src/integration.rs` or `writes.rs`.
- No deploy, service restart, `/etc` edit, secret access, money movement, trading or on-chain write.
- No approval of this plan by its author.

## 11. Open decisions for Bino

| ID | Decision | Why it matters |
|---|---|---|
| D1 | Tithe rounding and where the remainder goes | R1 fixes 3.69% but not rounding; the test vector must not guess |
| D2 | Fate of `treasury.move` | The 70% UBI calculator has no approved basis in R1 or R2; remove it, or replace it with a tithe-only helper |
| D3 | Settlement payout routing under R3 and R4 | Agents cannot hold Àṣẹ; the sponsor or human account path needs a ruling before S4 |
| D4 | Long-term home of the event indexer | Keep TypeScript as a read-only client, or move it to Go with the bridge |
| D5 | Destination and naming for the 11 root design dumps | Archive under `docs/archive/design/` or keep only the parts still authoritative |
| D6 | Production license path | BSL 1.1 blocks production use until 2028-03-22 or a separate agreement |

## Appendix A: baseline file inventory

Raw line counts, including blanks and comments. Section 2 uses non-blank, non-comment counts.

| File | Lines | Kind |
|---|---:|---|
| `sources/config.move` | 31 | Move |
| `sources/escrow.move` | 46 | Move |
| `sources/events.move` | 15 | Move |
| `sources/governance.move` | 9 | Move |
| `sources/mode.move` | 29 | Move |
| `sources/oracle.move` | 26 | Move |
| `sources/receipts.move` | 21 | Move |
| `sources/treasury.move` | 4 | Move |
| `scripts/deploy.sh` | 27 | Shell |
| `scripts/register_oracle.sh` | 19 | Shell |
| `scripts/set_mode.sh` | 19 | Shell |
| `scripts/submit_root.sh` | 13 | Shell |
| `services/indexer/src/index.ts` | 16 | TypeScript |
| `services/oracle/src/index.ts` | 10 | TypeScript |
| `369 SIM` | 176 | Prose dump, root |
| `Agent 2` | 5,839 | Prose dump, root |
| `Agents` | 10,943 | Prose dump, root |
| `Constitution` | 1,031 | Prose dump, root |
| `First Citizen` | 2,296 | Prose dump, root |
| `Mission` | 654 | Prose dump, root |
| `Read first` | 3,595 | Prose dump, root |
| `Read first 1` | 6,706 | Prose dump, root |
| `SIMS` | 11,806 | Prose dump, root |
| `Techgnosis Ọ̀ṢỌ́VM` | 3,675 | Prose dump, root |
| `What we're building` | 3,417 | Prose dump, root |

## Appendix B: duplicate manifest

Frozen on 2026-12-07 against AIO `a9eb6f7` and Vantage `0f8fa4f`.

| File | SHA-256 |
|---|---|
| `sources/config.move` | `1878c7ffb9e2b7b77a7b89102d394d7b8b448115c706a538d4aa3a5dbcc02b1a` |
| `sources/escrow.move` | `912d4d892848c5eb38edfdf0037eaa0c3bee27065eb3f9507adde02a95ae747d` |
| `sources/events.move` | `4b84888f73ebfa19ec89c93c12ba7e9d587a3c30647b86a27bcd4cf34b086ddf` |
| `sources/governance.move` | `955c9c2c2bbe792d3c1ba51e235359d93a5c5abbf431e6c38e43826005f86ecd` |
| `sources/mode.move` | `f575c4b758ebc4b4011d6b321dfce442ec8c9bf0e7521a2e126fcfa2b0b3d8b4` |
| `sources/oracle.move` | `c52ea769aca16915fcedd54e319c5cebf3de6cb199e611ef27c6be253af86209` |
| `sources/receipts.move` | `653a0af78baa03c6614699c7d5927a70914fced74b97ca1d71108893efe21240` |
| `sources/treasury.move` | `bb5563b0e05cb17b99857a82a69568c7965f9e300e8f9b8b0c5e33457b899922` |
| `scripts/deploy.sh` | `e34c58dd3955da88553f2eaba0508378a181d103aa281b94126bcca69df3da36` |
| `scripts/register_oracle.sh` | `c04ab171b958f295e8f328813f17e858e20b7a15a99167dc935fc0b77e16eac9` |
| `scripts/set_mode.sh` | `89f898308da2a278a2c5be6738ca84d0ca56333f738b69c8cecf2e00c120bab4` |
| `scripts/submit_root.sh` | `b71d656fb5a13ae85b34182d0be386cc0219539c5d4ccece293928efb253de18` |
| `services/indexer/src/index.ts` | `08df239e7a426b425e3eea4a98b9c9a6b8d2b1a2c0835f79d31b90d75b642f10` |
| `services/oracle/src/index.ts` | `28ffb661e81116e27bfd4b4b30d7246822966931b7cce10e7ecaa708a0ae6821` |
