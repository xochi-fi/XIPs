---
xip: 2
title: Split Settlement Execution Controls
description: SDK planning for XIP-1 split trades: per-leg venue routing, diffusion scheduling, gas and slippage budgets
author: DROO (@DROOdotFOO)
discussions-to: https://github.com/xochi-fi/XIPs/issues/7
status: Draft
type: Interface
created: 2026-04-15
requires: 1
---

## Abstract

XIP-1 splits a large trade into N legs but leaves execution to the caller. This XIP specifies the `@xochi/sdk` planning surface for those legs: a settlement venue per leg (public, stealth, shielded), an advisory submission schedule, a gas budget in gas units covering the whole trade, and slippage bounds. All changes are SDK-side except one settlement-server check (Trust boundaries); there are no contract changes. Nothing adapts automatically: every input is fixed at plan time, and the caller re-plans between legs with the same pure functions. The planners ship in `@xochi/sdk` 0.10.0; requirements the shipped code does not meet are marked "Not yet implemented".

## Motivation

XIP-1's `SplitConfig` controls how many legs a trade splits into. It does not control where each leg settles, when it is submitted, or what the trade costs.

1. **Venue selection.** Xochi has three settlement paths: public (L1 transfer), stealth (ERC-5564 on L1), and shielded (Aztec L2). XIP-1 treats every leg the same. Shielded legs hide the amounts and recipients a public leg exposes; stealth hides only the recipient's identity (Privacy Model).
2. **Pacing.** A caller may spread legs over a window, for example to limit price impact. This gives no unlinkability while the registry is used, because every leg's Oracle and registry calls name the subject, and it lengthens the time searchers have to trade against the announced flow (Security Considerations).
3. **Execution cost.** Every leg carries an Oracle compliance submission (about 3.2M gas) and a registry call, and each leg can slip. Callers need a whole-trade gas budget and a bound on total price deviation, not only per-leg checks.

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they appear in all capitals, as shown here.

Code references are to xochi-sdk `81239c6` (`packages/sdk/src/`), ERC-8262 `78eab2c` (`src/`) and xochi `d5ba307` (`packages/worker-lib/src/`); see Reference Implementation.

### Implementation status

| Requirement                                                       | Status              | Where                                                                                       |
| ----------------------------------------------------------------- | ------------------- | ------------------------------------------------------------------------------------------- |
| `planExecution`, `assignVenues`, `scheduleDiffusion`, `provePlan` | Implemented         | `execution-orchestrator.ts`, `venue-router.ts`, `diffusion-scheduler.ts`, `batch-prover.ts` |
| Venue gates from `tiers.ts` (stealth 0, shielded 50)              | Implemented         | `venue-router.ts` `VENUE_MIN_SCORES`                                                        |
| Router never assigns outside `venuePreference`                    | Implemented         | `venue-router.ts` `assignVenues`                                                            |
| Router feasibility reserve                                        | Not yet implemented | `venue-router.ts` is greedy without a reserve                                               |
| `maxGasUnits` (whole-trade gas, overhead included)                | Not yet implemented | shipped field is `maxGasBudget`, venue gas only                                             |
| `VenueConstraints.overheadGas`, `DEFAULT_OVERHEAD_GAS`            | Not yet implemented |                                                                                             |
| Reserve-the-gaps stratified scheduler, index order preserved      | Implemented         | `diffusion-scheduler.ts`                                                                    |
| `diffusionWindow <= MAX_DIFFUSION_WINDOW`                         | Not yet implemented | no upper bound in `validateExecutionConfig`                                                 |
| `maxTotalDeviationBps`, `referenceOut`, `checkTotalDeviation`     | Not yet implemented |                                                                                             |
| `legProofType` and the jurisdiction check                         | Not yet implemented | `proveBatch` and `provePlan` produce no 0x07 or 0x09 legs                                   |
| `settlementRegistry`; no N >= 2 plan without a registry           | Not yet implemented | `SettlementRegistryClient` throws on the zero address                                       |
| `splitConfig.maxSubTrades <= 16` (XIP-1 `MAX_SUB_TRADES`)         | Not yet implemented | `planSplit` accepts 100; the registry reverts above 16                                      |
| Registry ABI of ERC-8262 `78eab2c`; L8 keeper duties (rule 9)     | Not yet implemented | `SettlementRegistryClient` targets the `38dd577` ABI (xochi-sdk #390)                       |
| Per-leg slippage check                                            | Caller-enforced     | SDK validates the range only                                                                |
| Server refuses shielded below score 50                            | Not yet implemented | `quote-settlement-options.ts` only advertises it (see Trust boundaries)                     |

### Overview

```
planExecution()                     execution-orchestrator.ts, synchronous, pure except CSPRNG
  1. planSplit()                    XIP-1: N legs (N == 1 when no split is needed)
  2. assignVenues()                 venue per leg
  3. scheduleDiffusion()            advisory targetTimestamp per leg
then, per leg, by the caller:       prove, submitCompliance, settle on venue, recordSubSettlement
```

This XIP changes no contract. Venue choice is not recorded on-chain.

### ExecutionConfig

Shipped (`execution-orchestrator.ts`):

```typescript
interface ExecutionConfig {
  splitConfig: SplitConfig; // XIP-1, unchanged
  maxGasBudget: bigint; // gas units, venue settlement gas only (0 = unlimited)
  maxSlippagePerSubTrade: number; // basis points per leg
  diffusionWindow: number; // seconds
  venuePreference: VenueId[]; // allowed venues; order is ignored
}

type VenueId = "public" | "stealth" | "shielded";

const DEFAULT_EXECUTION_CONFIG: ExecutionConfig = {
  splitConfig: DEFAULT_SPLIT_CONFIG,
  maxGasBudget: 0n,
  maxSlippagePerSubTrade: 50,
  diffusionWindow: 0,
  venuePreference: ["public"],
};
```

Required changes (Not yet implemented):

```typescript
interface ExecutionConfig {
  // maxGasBudget is renamed and widened:
  maxGasUnits: bigint; // gas units, whole trade including overhead (0 = unlimited)
  maxTotalDeviationBps: number; // bound on cumulative shortfall vs referenceOut
  legProofType: 0x01 | 0x07 | 0x09; // leg compliance proof type
  settlementRegistry: Address; // from deployments/<chainId>.json; zero = not deployed
  // other fields unchanged
}
// DEFAULT_EXECUTION_CONFIG gains maxGasUnits: 0n, maxTotalDeviationBps: 100, settlementRegistry: zeroAddress.
// legProofType defaults to 0x09 in US, SG and UAE, 0x01 elsewhere.
```

| Parameter                  | Default          | Constraint                                                       | Enforced by                                                                    |
| -------------------------- | ---------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `maxGasUnits`              | 0 (unlimited)    | MUST be >= 0                                                     | SDK (`maxGasBudget >= 0` today)                                                |
| `maxSlippagePerSubTrade`   | 50               | MUST be an integer in [1, 10000]                                 | SDK checks the range; integer and NaN not checked                              |
| `maxTotalDeviationBps`     | 100              | MUST be an integer in [1, 10000]                                 | Not yet implemented                                                            |
| `diffusionWindow`          | 0 (immediate)    | MUST be finite, >= 0 and <= `MAX_DIFFUSION_WINDOW`               | SDK (`scheduleDiffusion` for finite and >= 0); upper bound Not yet implemented |
| `venuePreference`          | `["public"]`     | MUST be non-empty, known `VenueId`s only                         | SDK (`assignVenues`)                                                           |
| `legProofType`             | per jurisdiction | MUST be accepted by the jurisdiction (XIP-1 Oracle constraint 6) | Oracle; SDK check Not yet implemented                                          |
| `settlementRegistry`       | zero address     | MUST be non-zero when N >= 2                                     | Not yet implemented                                                            |
| `splitConfig.maxSubTrades` | 10               | MUST be <= 16 (XIP-1 `MAX_SUB_TRADES`)                           | Registry (`InvalidSubTradeCount`); SDK Not yet implemented                     |

`MAX_DIFFUSION_WINDOW = TRADE_TTL - MAX_PROOF_AGE = 604800 - 3600 = 601200` seconds, from `SettlementRegistry.sol` (`TRADE_TTL = 7 days`) and `ERC8262Oracle.sol` (`MAX_PROOF_AGE = 1 hours`). It leaves one hour after the last scheduled leg to record it and to prove, submit and finalize the pattern proof before the unextended `expiresAt`; only `markBlocked` (XIP-1 L8) moves `expiresAt` later.

`planExecution` MUST validate the config before returning a plan, and therefore before any proof is generated. It MUST throw if `config` has a `maxGasBudget` key (a caller still using the old name would otherwise get an unlimited budget), if the jurisdiction refuses `legProofType`, if `splitConfig.maxSubTrades > 16`, or if N >= 2 and `settlementRegistry` is zero.

### Gas model

All gas quantities in this XIP are gas units, not wei. The wei cost is gas units times the gas price the caller pays at submission; gas price is outside this XIP.

Whole-trade estimate for a plan with N legs:

```
N == 1:  total = submitCompliance + venueGas[0]
N >= 2:  total = overhead(N) + sum(venueGas[i])
         overhead(N) = registerTrade + submitPattern + finalizeTradeBase
                     + N * (submitCompliance + recordSubSettlement + finalizeTradePerLeg)
```

`venueGas[i] = constraints.gasEstimates[venue(i)]`, and every `gasEstimates` value MUST be > 0. When `maxGasUnits > 0`, `planExecution` MUST compute `venueBudget = maxGasUnits - overheadFor(N)` (the N == 1 or N >= 2 overhead above) and MUST fail if `venueBudget < N * cheapestQualified` (see VenueRouter). It then passes `venueBudget` to `assignVenues`. It MUST NOT pass a `venueBudget <= 0`, which `assignVenues` would read as unlimited. Not yet implemented: shipped `planExecution` passes `maxGasBudget` to `assignVenues` unchanged, so the budget covers venue gas only.

Overhead defaults (Not yet implemented as `DEFAULT_OVERHEAD_GAS`; callers MUST be able to override them through `VenueConstraints.overheadGas`):

| Field                 | Default                                              | Source (ERC-8262 `78eab2c`)                                                                                |
| --------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `submitCompliance`    | 3,231,000 (0x01), 3,310,000 (0x07), 3,461,000 (0x09) | `Integration.t.sol` real UltraHonk fixtures: 3,230,404, 3,309,014, 3,460,671 (0x09: 2 of 5 signer slots)   |
| `recordSubSettlement` | 186,000                                              | Mean per leg, highest at N = 3 (185,214); 157,252 leg 1, 214,864 leg 2, 183,526 later legs (XIP-1 Gas)     |
| `registerTrade`       | 146,000                                              | 145,251 with an all-non-zero `tradeRef` (144,891 with the fixture `tradeRef`)                              |
| `submitPattern`       | 2,973,000                                            | `GasBenchmark.t.sol` PATTERN fixture: 2,972,966                                                            |
| `finalizeTradeBase`   | 99,000                                               | 120,675 at N = 2, 278,274 at N = 16, linear in N: 120,675 - 2 \* 11,257 = 98,161                           |
| `finalizeTradePerLeg` | 11,300                                               | about 11,257 per leg: a cold read of each leg's `proofHash` and its `isAttestationRevoked` call (XIP-1 C7) |

Each default is whole-transaction gas, rounded up to the next 1,000 (per leg: 100): `gasTotalUsed` from `vm.lastCallGas()` under `forge test --isolate` (each call its own transaction, cold state), which already includes the 21,000 intrinsic and calldata gas. Registry calls use the `SettlementRegistry.t.sol` fixtures against a real Oracle and router. `submitCompliance` uses the figure for `legProofType`; a subject's first submission writes fresh slots, so later legs cost less. `recordSubSettlement` assumes no revocation counter moves during the trade: an `invalidateAttestation` or verifier-version revocation, on any subject, between two legs makes the next leg re-check every earlier leg with a cold `isAttestationRevoked` call (XIP-1 Gas), and the N = 3 default has only 2,358 gas of margin. Callers who need a hard bound SHOULD add per-leg headroom through `overheadGas`. The overhead excludes `markBlocked` and a proof-less `abandonTrade` (XIP-1 Gas), which a trade needs only under a governance block. With these defaults `overhead(N) = 3,218,000 + 3,428,300 * N` for 0x01, `3,218,000 + 3,507,300 * N` for 0x07 and `3,218,000 + 3,658,300 * N` for 0x09.

Venue gas defaults, shipped as `DEFAULT_GAS_ESTIMATES` (`venue-router.ts`):

| Venue    | Gas per leg |
| -------- | ----------- |
| public   | 65,000      |
| stealth  | 150,000     |
| shielded | 400,000     |

These are unmeasured reference values for the venue settlement transaction only. Callers SHOULD pass current estimates in `VenueConstraints.gasEstimates`. At N = 5 with 0x01 the overhead is 20,359,500 gas; venue choice moves the total by at most 5 \* 335,000 = 1,675,000.

### Privacy Model

This XIP adds no obfuscation (no dummy legs, no cover traffic). What each venue hides is limited to the value transfer of a leg:

| Venue    | Gate (`tiers.ts`)                                  | Value transfer of the leg                                                |
| -------- | -------------------------------------------------- | ------------------------------------------------------------------------ |
| public   | score >= 0                                         | amount, recipient and timing visible on L1                               |
| stealth  | score >= 0 (`tiers.ts:199`)                        | amount and timing visible; one-time ERC-5564 recipient, linkable (below) |
| shielded | score >= 50 (`SHIELDED_MIN_SCORE`, `tiers.ts:170`) | amount and recipient hidden on Aztec L2                                  |

On every venue, including shielded, the compliance and registry transactions of a split trade are public L1 transactions sent from the subject's address (the Oracle requires the proof's `submitter == msg.sender`):

- `registerTrade` emits `TradeRegistered(tradeId, subject, jurisdictionId, subTradeCount)` before leg 0, so the leg count is public.
- Each leg's `submitCompliance` emits `ComplianceVerified(subject, jurisdictionId, ..., proofType)` with its block time.
- Each leg's `recordSubSettlement` emits `SubSettlementRecorded(tradeId, index, proofHash)` with its block time.

Leg count, per-leg timing to the block, leg proof types, the subject address and the linkage between legs are therefore public on every venue. No venue hides that a split trade happened or when its legs were recorded. No venue hides trade size either: N and the public split parameters bound it to within one `splitThreshold` (XIP-1, Information leakage from split count). A stealth leg's transfer is linkable to its leg by amount (legs are equal, XIP-1) and by block adjacency to the subject's `recordSubSettlement`, so the N one-time addresses of one trade cluster as one counterparty.

The per-leg compliance proof attests that the subject's aggregate risk score is below the jurisdiction threshold. It does not bind the leg amount, the venue, or the value transfer; the registry stores proof hashes, not transfers. What the XIP-1 pattern proof (0x03) does and does not establish is specified in [XIP-1](./xip-1.md).

### VenueRouter

Shipped signature (`venue-router.ts`):

```typescript
interface VenueAssignment {
  index: number;
  venue: VenueId;
  estimatedGas: bigint; // gas units
}

interface VenueConstraints {
  trustScore: number; // caller-supplied; not bound to anything (see Trust boundaries)
  gasEstimates: Record<VenueId, bigint>;
}

function assignVenues(
  subTrades: SubTrade[],
  venuePreference: VenueId[],
  constraints: VenueConstraints,
  maxGasBudget: bigint, // venue gas budget in gas units; 0 = unlimited
): VenueAssignment[]; // synchronous, sorted by index
```

Required change (Not yet implemented): `VenueConstraints` gains `overheadGas?: OverheadGas`, an object with the six fields of the overhead table (`submitCompliance` keyed by proof type), defaulting to `DEFAULT_OVERHEAD_GAS`.

**Normative constraints:**

1. A leg MUST NOT be assigned a venue whose minimum trust score exceeds `constraints.trustScore`. Minimums are `VENUE_MIN_SCORES`, derived from `tiers.ts`: `public` 0, `stealth` 0, `shielded` 50. Enforced by SDK (advisory; the score is caller-supplied).
2. A leg MUST NOT be assigned a venue outside `venuePreference`. The router MUST NOT fall back to a venue the caller did not list. Enforced by SDK.
3. When `maxGasBudget > 0`, the sum of `estimatedGas` MUST NOT exceed `maxGasBudget`. Enforced by SDK.
4. Every leg MUST receive an assignment, or the call MUST throw. Enforced by SDK.
5. The router MUST throw if and only if no assignment satisfies constraints 1-3: no listed venue qualifies, or `maxGasBudget > 0` and `N * cheapestQualified > maxGasBudget`, where `cheapestQualified` is the lowest `gasEstimates` value among listed venues the score qualifies for. Not yet implemented: the shipped greedy router also throws on some feasible budgets (Test Cases, R4).
6. `assignVenues` MUST be a pure function of its inputs: no hidden state, no network calls. Enforced by SDK.

**Algorithm (normative):**

1. Let `Q` be the venues in `venuePreference` that the score qualifies for, ordered shielded, stealth, public. `venuePreference` order is ignored. If `Q` is empty, throw.
2. Sort legs by amount, descending; ties keep index order (stable sort).
3. If `maxGasBudget == 0`, assign every leg `Q[0]` and return, sorted by index.
4. Let `c = min(gasEstimates[v] for v in Q)`. If `N * c > maxGasBudget`, throw.
5. Walk the sorted legs with `remaining = maxGasBudget`. For the k-th leg (k from 1), with `r = N - k` legs still to place, assign the first `v` in `Q` with `gasEstimates[v] + r * c <= remaining`, then subtract `gasEstimates[v]` from `remaining`. Step 4 guarantees such a `v` exists.
6. Return assignments sorted by index.

Shipped `assignVenues` implements steps 1-3 and 6, and in step 5 picks the first `v` with `gasEstimates[v] <= remaining`, with no reserve and no step 4.

### DiffusionScheduler

Shipped signature and algorithm (`diffusion-scheduler.ts`):

```typescript
interface ScheduledSubTrade extends SubTrade {
  venue: VenueId;
  targetTimestamp: number; // whole seconds after T0
}

function scheduleDiffusion(
  subTrades: SubTrade[],
  venues: VenueId[], // venues[i] belongs to subTrades[i]; attached, not used for timing
  diffusionWindow: number,
): ScheduledSubTrade[]; // synchronous, index order
```

**Algorithm (normative):**

1. If `subTrades` is empty, return `[]`. If `venues.length != subTrades.length`, or `diffusionWindow` is not finite or is negative, throw.
2. If `diffusionWindow == 0`, every `targetTimestamp` is 0. Return.
3. Let `n = subTrades.length` and `minWindow = (n - 1) * 12`. If `diffusionWindow < minWindow`, throw.
4. `slack = floor(diffusionWindow) - minWindow`.
5. Draw `n` 32-bit words `r_i` from `crypto.getRandomValues`; `u_i = r_i / 2^32`, in [0, 1).
6. `targetTimestamp_i = floor((i + u_i) * slack / n) + 12 * i`.

**Normative properties:**

1. Consecutive timestamps MUST differ by at least 12 seconds. Enforced by SDK (by construction: offsets are non-decreasing and the 12 s gaps are reserved).
2. Every timestamp MUST be in `[0, floor(diffusionWindow)]`. Enforced by SDK (by construction).
3. `targetTimestamp` MUST be non-decreasing in leg index, so submitting in schedule order is submitting in index order. Enforced by SDK (by construction). The Oracle's timestamp ratchet depends on this (Execution flow, rule 4).
4. The scheduler MUST throw if and only if step 1 or step 3 fails; every window it accepts can be scheduled. Enforced by SDK.
5. Jitter MUST come from `crypto.getRandomValues` or an equivalent CSPRNG. Enforced by SDK.
6. The schedule is advisory. The SDK MUST NOT sleep, set timers, or block. The caller controls submission time and MAY submit late, but MUST submit legs in index order (Execution flow, rule 4).

### ExecutionOrchestrator

Shipped (`execution-orchestrator.ts`, `batch-prover.ts`):

```typescript
interface ExecutionPlan {
  tradeId: Hex;
  subTrades: ScheduledSubTrade[];
  totalAmount: bigint;
  config: ExecutionConfig; // resolved, defaults applied
}

function planExecution(
  totalAmount: bigint,
  jurisdictionId: JurisdictionId,
  submitter: Address,
  constraints: VenueConstraints,
  config?: Partial<ExecutionConfig>, // splitConfig is merged field by field
): ExecutionPlan; // synchronous

async function provePlan(
  prover: ERC8262Prover,
  plan: ExecutionPlan,
  baseInput: ComplianceInput | RiskScoreInput,
): Promise<BatchProveResult>;
```

`planExecution` runs `planSplit`, `assignVenues`, `scheduleDiffusion` in that order. Required change (Not yet implemented): the signature becomes `planExecution(totalAmount, jurisdictionId, submitter, constraints, config?, referenceOut?)`, and `ExecutionPlan` gains `referenceOut?: bigint`, the caller's quoted output for `totalAmount` at plan time. Without `referenceOut` it is `undefined` and the total-deviation check (rule 6) is disabled.

`provePlan` proves every leg up front, sequentially, with the same `baseInput`. It is valid only when every leg is submitted within `MAX_PROOF_AGE` of its proof timestamp, which in practice means `diffusionWindow == 0`. Callers MUST NOT use `provePlan` when `diffusionWindow > 0`; the SDK does not reject it (Not yet implemented). Legs MUST use a compliance proof type (0x01, 0x07 or 0x09); `provePlan` with a `RiskScoreInput` produces 0x02 proofs that `recordSubSettlement` rejects with `NonComplianceProofType` (registry-enforced). `provePlan` produces no 0x07 or 0x09 legs, so it MUST throw where the jurisdiction refuses 0x01 (US, SG, UAE) (Not yet implemented); the Oracle refuses those legs (`SignedSignalsRequired`).

### Execution flow

**N == 1.** `planSplit` returns one leg when `totalAmount <= splitThreshold` or when no split meets `minSubTradeSize`. The caller MUST NOT call `registerTrade`: the registry requires `subTradeCount` in [2, 16] and reverts `InvalidSubTradeCount(1)` (contract-enforced). The caller proves and submits the single leg directly to its venue, with T0 the time `planExecution` returned. No registry entry exists and this flow needs no pattern proof.

**N >= 2.**

1. Caller calls `planExecution` and records `referenceOut`.
2. Caller calls `tradeId = registry.registerTrade(tradeRef, jurisdictionId, N)`, with `tradeRef` the plan's `tradeId` (XIP-1 R1), and takes the on-chain `tradeId` from the return value or the `TradeRegistered` log. T0 for `targetTimestamp` is the block time of this call. Leg attestations submitted before it revert at record time (`AttestationPredatesTrade`, contract-enforced).
3. For each leg i, in index order, at or after `targetTimestamp_i`:
   1. Pre-leg checks (rules 5, 6, 7 and 9 below). If any fails, take the re-plan, wait or abort path.
   2. Generate the leg's compliance proof now (just in time) in `legProofType` (`prover.proveCompliance`, `proveComplianceSigned` or `proveComplianceMultiSigned`), dated from the chain head (`chainProofTimestamp`). For 0x09, at least the jurisdiction's floor of providers sign the leg's payload first.
   3. `oracle.submitCompliance(jurisdictionId, proofType, proof, publicInputs, providerSetHash)` to obtain `proofHash`.
   4. Settle the leg's value transfer on its assigned venue.
   5. `registry.recordSubSettlement(tradeId, i, proofHash)`.
4. Generate and submit a pattern proof (0x03) per XIP-1 (C1 to C4): bound to `computeSettlementRoot(tradeId)`, at the trade's copied `reportingThreshold`, dated at or after `lastSettledAt`, with `time_window` reaching back to `createdAt`.
5. `registry.finalizeTrade(tradeId, patternProofHash, patternPublicInputs)`.

**Rules:**

1. Every `recordSubSettlement` and the `finalizeTrade` MUST be mined by `expiresAt` (`createdAt + TRADE_TTL` unless `markBlocked` extended it; read it from `getSettlement`); after that they revert `TradeExpiredError` (contract-enforced). `diffusionWindow <= MAX_DIFFUSION_WINDOW` keeps the schedule one hour inside that limit.
2. `submitCompliance` MUST land within `MAX_PROOF_AGE` (3600 s) of the proof's timestamp; the Oracle reverts `ProofTimestampStale` otherwise (Oracle-enforced). When `diffusionWindow > 0`, each leg's proof MUST be generated just before its submission (step 3.2). When `diffusionWindow == 0`, `provePlan` MAY prove all legs up front; re-proving leg k then also requires re-proving every later leg (rule 4). This XIP picks just-in-time proving per leg over bounding `diffusionWindow` by the proof age; see Rationale.
3. A proof timestamp MUST NOT be in the future of the target chain; the Oracle reverts `ProofTimestampInFuture`. `chainProofTimestamp` dates proofs from the chain head.
4. Compliance proof timestamps MUST be non-decreasing in submission order per (subject, jurisdiction); the Oracle ratchets on them and reverts `ProofTimestampNotMonotonic` (Oracle-enforced). Callers MUST therefore submit compliance proofs for one (subject, jurisdiction) in the order they were generated, across all of their trades, and the legs of one trade in index order. Two concurrent split trades by the same subject in the same jurisdiction MUST NOT interleave proving and submission.
5. **Per-leg slippage.** A leg MUST NOT be submitted if its quoted slippage exceeds `maxSlippagePerSubTrade`. The caller MAY wait and re-quote. Caller-enforced; the SDK validates the range only.
6. **Total deviation.** Let `E_i = referenceOut * amount_i / totalAmount` (integer division), `R_i` the output actually received for settled leg i, and `Q_k` the minimum output quoted for leg k. Before leg k the caller MUST check `(sum over i < k of (E_i - R_i) + (E_k - Q_k)) * 10000 <= maxTotalDeviationBps * referenceOut`. If it fails, leg k MUST NOT be submitted and the caller MUST abort the remaining legs. Caller-enforced with `checkTotalDeviation(plan, received, quote)`, where `received` holds `R_0 .. R_(k-1)` and `quote` is `Q_k`; it returns whether leg k passes (Not yet implemented).
7. **Venue and budget.** Before leg k the caller MUST re-check that the current trust score still qualifies the leg's venue and that the remaining venue budget covers the remaining legs at current `gasEstimates`. If not, the caller MUST re-plan or abort; it MUST NOT submit the leg to a venue the score no longer qualifies for.
8. The trade cannot be resized after `registerTrade`: `subTradeCount` is fixed on-chain.
9. **Governance blocks.** Before each leg and before finalizing, the caller MUST read `unprovableCause(tradeId)`. On a non-zero cause, or a `TradeUnprovable` revert, it MUST NOT submit further legs, and it or its keeper MUST perform the XIP-1 L8 keeper duties: call `markBlocked(tradeId)` at once and again after every resume while a cause holds, and after `expiresAt` seal in the first block in which `canAbandon(tradeId)` is open. If the cause lifts by `expiresAt`, the caller resumes at step 3 with the extended `expiresAt` (re-proving legs whose attestations expired). If `canAbandon` opens, the caller calls `abandonTrade(tradeId, 0, "")`. The XIP-1 L8 residuals apply: an unmarked block, or a resume after `expiresAt` before the seal, leaves the trade to expire unclosed.

**Re-plan.** Call `assignVenues(remainingLegs, venuePreference, freshConstraints, remainingVenueBudget)`, where `remainingVenueBudget` is the plan's `venueBudget` minus the venue gas of legs already settled. The result keeps the leg count and amounts, so the registry is unaffected (it does not know venues). Keep the existing `targetTimestamp`s. If `assignVenues` throws, abort. The SDK does not perform this step for the caller.

**Abort.** Stop submitting legs. Settled legs are not reversed. Without an open L7 abandon the trade cannot be closed on the ERC-8262 `78eab2c` registry: after `expiresAt` anyone can call `expireTrade`, which sets `expired`, never `finalized`. A new trade for the unsettled remainder needs a new `tradeRef`.

**Under the XIP-1 target** (Not yet implemented; ERC-8262 #39):

- Pre-leg checks (rule 7) MUST also require `isLegAuthorized(tradeId, i)` (XIP-1 L6).
- Abort with a recorded leg MUST call `abandonTrade(tradeId, patternProofHash, patternPublicInputs)` with a STRUCTURING proof bound to the recorded legs (XIP-1 L2) before `min(expiresAt + RESOLUTION_GRACE, createdAt + 90 days)`. Otherwise the trade blocks the subject (R5, G3) and is then publicly flagged (L3), unless an XIP-1 L7 cause 2 or 3 holds (L9). With no leg recorded the caller MAY abandon or let the trade lapse.

### SDK exports

Shipped in `@xochi/sdk` (`index.ts`):

```typescript
export {
  assignVenues,
  DEFAULT_GAS_ESTIMATES,
  VENUE_MIN_SCORES,
} from "./venue-router.js";
export { scheduleDiffusion } from "./diffusion-scheduler.js";
export {
  planExecution,
  DEFAULT_EXECUTION_CONFIG,
} from "./execution-orchestrator.js";
export { proveBatch, provePlan } from "./batch-prover.js";
export type {
  VenueId,
  VenueAssignment,
  VenueConstraints,
} from "./venue-router.js";
export type { ScheduledSubTrade } from "./diffusion-scheduler.js";
export type {
  ExecutionConfig,
  ExecutionPlan,
} from "./execution-orchestrator.js";
```

Not yet implemented: `DEFAULT_OVERHEAD_GAS`, `type OverheadGas` and `checkTotalDeviation`. No other helper is part of this XIP.

### Trust boundaries

| Requirement                                               | Enforced by                                                                            |
| --------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Venue gate on trust score                                 | SDK, advisory only; server partially (below)                                           |
| Only listed venues; gas budget                            | SDK                                                                                    |
| Feasibility reserve; overhead in the budget               | SDK, Not yet implemented                                                               |
| 12 s spacing, timestamps inside the window, index order   | SDK                                                                                    |
| `diffusionWindow <= MAX_DIFFUSION_WINDOW`                 | Not yet implemented (SDK); registry expiry reverts late legs                           |
| N == 1 skips the registry; N <= 16                        | Contract (`InvalidSubTradeCount`)                                                      |
| No leg recorded while an XIP-1 L7 cause holds             | Contract (`TradeUnprovable`)                                                           |
| Marking and sealing governance blocks (rule 9)            | Caller or keeper (MUST); contract checks continuity                                    |
| Leg proof age, future timestamps, ratchet                 | Oracle (`ProofTimestampStale`, `ProofTimestampInFuture`, `ProofTimestampNotMonotonic`) |
| Leg proof is a compliance type, unused, post-registration | Contract (`recordSubSettlement`)                                                       |
| `provePlan` not used when `diffusionWindow > 0`           | Caller; nothing enforces it                                                            |
| Per-leg slippage, total deviation, re-plan/abort          | Caller; nothing enforces it                                                            |
| Leg proof type accepted by the jurisdiction               | Oracle (`SignedSignalsRequired`, `MultiProviderRequired`); SDK Not yet implemented     |
| No N >= 2 plan without a registry                         | SDK, Not yet implemented; `SettlementRegistryClient` throws on zero                    |

Server enforcement of the venue gate (xochi `d5ba307`): the quote handler resolves the score from its own attestation records and never trusts a client-supplied `trust_score` (`handlers/intents/quote.ts` `resolveQuoteTier`). It refuses every shielded quote while `SHIELDED_SETTLEMENT_LIVE` is off (`settlement-policy.ts` `checkSettlementAllowed`), which is the default in repository configs. With the flag on, refusing a shielded quote for a score below `SHIELDED_MIN_SCORE` is Not yet implemented (xochi#873): the score only sets the advertised `settlement_options` (`handlers/intents/quote-settlement-options.ts`). The settlement server is the component that MUST enforce the gate; the SDK check is advisory.

Caller-supplied inputs and what binds them:

- `trustScore`: nothing in the SDK. The server binds the score it uses to its own attestation records.
- `gasEstimates`, `overheadGas`: nothing; a wrong estimate only mis-sizes the caller's own budget.
- `referenceOut`, quotes `Q_k`, received `R_i`: nothing; the deviation bound protects the caller and is only as good as these values.
- Leg proof timestamp: bound by the proof (public input) and checked by the Oracle.

## Rationale

### Why composition for ExecutionConfig?

`ExecutionConfig` holds a `splitConfig` field rather than extending `SplitConfig`, so XIP-1's `planSplit(totalAmount, jurisdictionId, submitter, config?)` is unchanged and callers without XIP-2 needs keep using it.

### Why gas units, and why rename the field?

A wei budget needs a gas price, and the price changes across the diffusion window while the gas units of each call do not. Gas units are fixed at plan time; the caller prices each transaction when it sends it. The shipped `maxGasBudget` was already compared against gas units, but excluded the Oracle and registry calls, which are over 90% of the cost (91% at N = 5 all shielded, 98% all public). Including them changes the meaning of the number, so the field is renamed to `maxGasUnits` rather than silently reinterpreted: a budget sized for venue gas alone would otherwise start failing.

### Why a feasibility reserve?

The greedy router gives the largest legs the most private venue that fits the remaining budget, and can spend the budget before the last legs are placed. Reserving `r * c` for the `r` legs still to place keeps the cheapest qualifying venue affordable for each of them. If `N * c <= budget` the invariant `remaining >= r * c` holds at every step, so the router never fails on a budget some assignment satisfies; if `N * c > budget` no assignment exists. Largest legs still get first choice.

### Why just-in-time proving rather than a window bound?

The Oracle rejects a compliance proof more than one hour old. Bounding `diffusionWindow` by `MAX_PROOF_AGE` minus proving time would cap diffusion at under an hour and still strand every later leg after any retry, because re-proving a failed leg gives it a newer timestamp than the pre-proved legs after it, which the ratchet then rejects. Proving each leg just before it is submitted keeps every proof fresh, keeps timestamps in submission order, and lets a failed leg be re-proved without touching the others. The cost is proving time between legs, which the advisory schedule absorbs.

### Why advisory scheduling?

XIP-1 keeps delays out of the SDK. The SDK computes a schedule and the caller controls submission: immediate (ignore timestamps), manual pacing, or a separate executor service.

### Why 12-second minimum spacing?

12 seconds is one L1 slot, so the floor puts each leg in its own block. It hides nothing while the registry links the legs. The floor applies to the schedule for every venue.

### Why reserve-the-gaps stratified jitter?

The earlier draft jittered each slot by +/- 50% of the mean spacing, clamped to the window, sorted, then pushed timestamps forward to restore the 12 s gap. That could push past the window for windows its own check accepted, made the error depend on the random draw, and could reorder legs, which breaks the Oracle ratchet. Reserving the `(n - 1) * 12` seconds first and drawing one offset per stratum of the remaining slack keeps every accepted window schedulable, keeps index order, and still spreads offsets across the whole window.

### Why no dummy trades?

Zero-value dummy legs with real compliance proofs were rejected:

1. **Fabricated compliance records.** Each dummy creates a real attestation in the Oracle for activity that never happened.
2. **No privacy gain.** Dummies are cover traffic. Zero amounts are distinguishable at the execution layer on public and stealth venues, and the leg count they would inflate is already public through `TradeRegistered`.
3. **Structuring risk.** Generating phantom transactions to obscure real patterns is hard to distinguish from facilitating structuring.

### Why no venue tag in the SettlementRegistry?

A `venueTag` on `SubSettlement` would couple the registry to the venue taxonomy (a fourth venue would need a registry upgrade) and is not a compliance concern. If auditors need venue data, the SDK caller can keep signed off-chain logs mapping leg indices to venues.

### Why the retitle?

The earlier title was "Adaptive Settlement Controls". Nothing in the shipped code adapts: trust score, gas estimates and prices are inputs fixed at plan time, and no component reacts to feedback. Re-planning between legs is a caller action using the same pure functions. The title now says what the XIP specifies.

## Backwards Compatibility

- No contract changes. The SDK MUST follow the ERC-8262 `78eab2c` registry ABI (XIP-1 Backwards Compatibility).
- XIP-1's `SplitConfig`, `planSplit` and `proveBatch` are unmodified.
- Against shipped `@xochi/sdk` 0.10.0:
  - Renaming `maxGasBudget` to `maxGasUnits` and adding overhead is breaking. Callers MUST raise budgets by `overhead(N)` when migrating.
  - The feasibility reserve only turns some throws into valid plans. For a given venue budget on which the shipped greedy router succeeds, the reserve router returns the same assignment: each greedy choice leaves enough for the remaining legs, so it also passes the reserve check, and no higher-privacy venue passes either check.
  - `maxTotalDeviationBps` and `overheadGas` are additions with defaults; `referenceOut` is a new optional sixth `planExecution` argument. Existing calls keep working.
  - `legProofType` and `settlementRegistry` make `planExecution` throw where the shipped one returns a plan that cannot execute. Callers set `settlementRegistry` from `deployments/<chainId>.json`.
- Against the draft merged in #2: `assignVenues`, `scheduleDiffusion` and `planExecution` signatures now match shipped code (synchronous, `VenueConstraints` instead of a bare `trustScore`); `checkBudget` is removed; `finalizeTrade` takes three arguments; stealth is ungated; the scheduler algorithm is replaced.

## Test Cases

Amounts are in wei. `D = DEFAULT_GAS_ESTIMATES`; overheads use the default overhead table, `overhead(5) = 20,359,500` (EU, `jurisdictionId = 0`, `legProofType = 0x01`). Unless stated, `totalAmount = 450e18 + 3`, default `SplitConfig` (`splitThreshold = 100e18`), so `planSplit` gives N = 5 with amounts `[90e18, 90e18, 90e18, 90e18, 90e18 + 3]` and leg 4 is the largest.

### Venue routing

```
R1  score=60, venuePreference=[shielded, stealth, public], maxGasUnits=0
    -> all 5 shielded                                       (shipped: same)

R2  score=20, venuePreference=[shielded, stealth, public], maxGasUnits=0
    -> all 5 stealth (stealth gate is 0)                    (shipped: same)

R3  score=20, venuePreference=[shielded]
    -> throw: no qualifying venue                           (shipped: same)

R4  score=60, venuePreference=[shielded, public], gasEstimates=D
    maxGasUnits = 20,359,500 + 900,000 = 21,259,500 -> venueBudget = 900,000
    -> leg 4 shielded, legs 0-3 public; venue gas 400,000 + 4*65,000 = 660,000
       total estimate 21,019,500
    (shipped, assignVenues(legs, [shielded, public], {60, D}, 900_000n):
       legs 4 and 0 shielded, leg 1 public spend 865,000; leg 2 throws)

R5  as R4 with maxGasUnits = 20,359,500 + 325,000 = 20,684,500
    -> all 5 public (5 * 65,000 = 325,000 fits exactly)

R6  as R4 with maxGasUnits = 20,359,500 + 324,999 = 20,684,499
    -> throw: budget insufficient (5 * 65,000 > 324,999)

R7  as R4 with maxGasUnits = 20,359,499 (below overhead)
    -> throw: budget insufficient
```

### Diffusion scheduling

Bounds hold for every random draw; the low bound is all `r_i = 0`, the high bound all `r_i = 2^32 - 1`.

```
S1  n=5, window=300  -> slack=252; targetTimestamp_i in [lo_i, hi_i]
    lo = [0, 62, 124, 187, 249]   hi = [50, 112, 175, 237, 299]
S2  n=5, window=48   -> slack=0; exactly [0, 12, 24, 36, 48]
S3  n=5, window=47   -> throw: window < 48
S4  n=10, window=100 -> throw: window < 108
S5  n=10, window=108 -> exactly [0, 12, 24, ..., 108]
S6  n=5, window=0    -> all 0
S7  n=1, window=300  -> targetTimestamp_0 in [0, 299]
S8  n=5, window=601,201 -> throw: above MAX_DIFFUSION_WINDOW (Not yet implemented)
```

### Total deviation

```
referenceOut = 1,350,000,000,000 (USDC, 6 decimals), maxTotalDeviationBps = 100
E = [269,999,999,999 x4, 270,000,000,000]
allowance = referenceOut * 100 / 10000 = 13,500,000,000

leg 0 received 264,999,999,999 (shortfall 5,000,000,000)
leg 1 received 263,999,999,999 (shortfall 6,000,000,000)
leg 2 quote    266,999,999,999 -> cumulative 14,000,000,000 > 13,500,000,000
    -> leg 2 MUST NOT be submitted; abort legs 2-4 (Abort)
leg 2 quote    267,499,999,999 -> cumulative 13,500,000,000 <= 13,500,000,000
    -> check passes; leg 2 is submitted
```

### No split

```
totalAmount = 100e18 (== splitThreshold) -> N = 1, one leg of 100e18
-> caller does not call registerTrade (it would revert InvalidSubTradeCount(1))
-> gas estimate: 3,231,000 + venue gas
```

### Plan validation

```
P1  jurisdictionId = 1 (US), legProofType = 0x01 -> throw: jurisdiction refuses 0x01
P2  jurisdictionId = 1 (US), legProofType unset -> 0x09; overhead(5) = 3,218,000 + 5 * 3,658,300 = 21,509,500
P3  settlementRegistry = zero address, N = 5    -> throw: no registry
P4  config.maxGasBudget = 1,000,000             -> throw: renamed to maxGasUnits
```

### End to end

```
1. Alice: totalAmount = 450e18 + 3, score = 60, venuePreference = [shielded, stealth],
   maxGasUnits = 0, diffusionWindow = 600, diffusionWindow <= 601,200
2. planSplit: N = 5, amounts as above
3. assignVenues: all 5 shielded; gas estimate 20,359,500 + 5 * 400,000 = 22,359,500
4. scheduleDiffusion: slack = 552; lo = [0, 122, 244, 367, 489], hi = [110, 232, 355, 477, 599]
5. tradeId = registerTrade(tradeRef, jurisdictionId, 5)
6. For i = 0..4 at targetTimestamp_i: re-check score, budget, slippage, deviation;
   prove leg i; submitCompliance; settle on Aztec; recordSubSettlement(tradeId, i, proofHash)
7. Prove and submit pattern proof (0x03) over computeSettlementRoot(tradeId)
8. finalizeTrade(tradeId, patternProofHash, patternPublicInputs)
9. Observer on L1 sees: TradeRegistered(tradeId, Alice, jurisdictionId, 5),
   5 Oracle attestations and 5 SubSettlementRecorded events from Alice with block times,
   the pattern attestation and TradeFinalized. Leg amounts and recipients are not on L1.
```

## Reference Implementation

- [`execution-orchestrator.ts`](https://github.com/xochi-fi/xochi-sdk/blob/81239c615403561facd0635879df9537abe60b24/packages/sdk/src/execution-orchestrator.ts), [`venue-router.ts`](https://github.com/xochi-fi/xochi-sdk/blob/81239c615403561facd0635879df9537abe60b24/packages/sdk/src/venue-router.ts), [`diffusion-scheduler.ts`](https://github.com/xochi-fi/xochi-sdk/blob/81239c615403561facd0635879df9537abe60b24/packages/sdk/src/diffusion-scheduler.ts), [`batch-prover.ts`](https://github.com/xochi-fi/xochi-sdk/blob/81239c615403561facd0635879df9537abe60b24/packages/sdk/src/batch-prover.ts), [`tiers.ts`](https://github.com/xochi-fi/xochi-sdk/blob/81239c615403561facd0635879df9537abe60b24/packages/sdk/src/tiers.ts) in xochi-sdk `81239c6`.
- Contracts used unmodified: [`SettlementRegistry.sol`](https://github.com/xochi-fi/ERC-8262/blob/78eab2c7e217637aea9b8d54bc73d2efe60a3b48/src/SettlementRegistry.sol), [`ERC8262Oracle.sol`](https://github.com/xochi-fi/ERC-8262/blob/78eab2c7e217637aea9b8d54bc73d2efe60a3b48/src/ERC8262Oracle.sol) in ERC-8262 `78eab2c`.
- Server gating: [`quote.ts`](https://github.com/xochi-fi/xochi/blob/d5ba3078ee8aa4a4f602fec6c3be3fe61f21f1f4/packages/worker-lib/src/handlers/intents/quote.ts), [`quote-settlement-options.ts`](https://github.com/xochi-fi/xochi/blob/d5ba3078ee8aa4a4f602fec6c3be3fe61f21f1f4/packages/worker-lib/src/handlers/intents/quote-settlement-options.ts), [`settlement-policy.ts`](https://github.com/xochi-fi/xochi/blob/d5ba3078ee8aa4a4f602fec6c3be3fe61f21f1f4/packages/worker-lib/src/settlement-policy.ts) in xochi `d5ba307`.

Items marked Not yet implemented are open in xochi-sdk and xochi.

## Security Considerations

### Leg count, timing and linkage are public

See Privacy Model. Shielded settlement hides leg amounts and recipients, not the existence, count or timing of legs, because the compliance and registry calls are L1 transactions from the subject. Diffusion jitter does not hide timing from an observer of those calls; it only spreads the value transfers.

### Announced flow invites front-running

`TradeRegistered` publishes the subject and leg count before leg 0. Once leg 0 settles on a venue where amounts are visible, the remaining flow (about `(N - 1)` times leg 0 from a known address) is predictable for up to `MAX_DIFFUSION_WINDOW`. A longer diffusion window gives searchers more time to position against it. The total deviation bound (rule 6) caps the caller's loss and forces an abort rather than continued execution into a moved price. Registry-level mitigations belong to XIP-1.

### Caller-supplied trust score

`VenueConstraints.trustScore` is whatever the caller passes. The SDK gate prevents honest mistakes only. The settlement server is the trust boundary: it resolves the score from its own attestation records and refuses shielded while the rail is off. Refusing a shielded quote for a score below 50 while the rail is live is Not yet implemented server-side; until it is, the score gate on shielded is not enforced anywhere.

### Venue reveals a trust score lower bound

A leg routed to shielded reveals that the subject's score is at least 50. Public and stealth reveal nothing, as both are open to score 0. This is the same inference available for any shielded user without XIP-2.

### Structuring

Diffusion spreads one trade's legs over time, which is the shape of structuring. XIP-2 changes neither the number nor the size of legs and adds no enforcement of its own; the registry links only legs the caller registers, and N == 1 trades never touch it. What the pattern proof establishes, and its limits, are in XIP-1.

### Front-running a leg submission

Each compliance proof binds `submitter`, and the Oracle requires `submitter == msg.sender`, so a mempool observer cannot submit a leg's proof from another address. Diffusion does not change this.

### Self-inflicted ratchet failures

Interleaving the legs of two trades by the same subject and jurisdiction, or re-proving one leg while older pre-proved legs wait, makes later submissions revert `ProofTimestampNotMonotonic`. Rule 4 and just-in-time proving prevent it.

## Failure Modes

### Router cannot assign

No listed venue qualifies (score 20, `venuePreference = [shielded]`), or the budget is below `overhead(N) + N * cheapestQualified`. `planExecution` throws before any proof or transaction. The router MUST NOT silently downgrade to an unlisted venue; the caller widens `venuePreference` or raises the budget.

### Venue unavailable mid-execution

The assigned venue becomes unreachable at step 3.4 of leg k. The caller re-plans the remaining legs, leg k included, onto another listed venue (the registry does not know venues), or waits. Leg k's compliance attestation is already submitted; the proof is venue-agnostic, so the same `proofHash` stays valid for `recordSubSettlement` after settling on the new venue, until the attestation's `expiresAt` (`AttestationExpired`, contract-enforced). No re-proving is needed unless that attestation expires first, in which case leg k is re-proved and resubmitted under rule 4. Waiting is bounded by `expiresAt`; after that the caller takes the Abort path.

### Stale or out-of-order proof

`submitCompliance` reverts `ProofTimestampStale` or `ProofTimestampNotMonotonic`. Nothing is recorded for that leg; re-prove it and resubmit. Earlier legs are unaffected.

### Diffusion window too short or too long

`diffusionWindow < (N - 1) * 12`: `scheduleDiffusion` throws; increase the window or the `splitThreshold`. `diffusionWindow > MAX_DIFFUSION_WINDOW`: MUST be rejected at plan time (Not yet implemented); without that check, late legs revert `TradeExpiredError` after earlier legs settled.

### Trust score or gas estimates change mid-window

Rule 7 re-checks before each leg. A dropped score or higher venue gas leads to re-plan through `assignVenues` with the remaining venue budget, or abort. Gas price spikes do not change gas units; they change what each transaction costs in wei, which the caller controls per transaction.

### Price moves against the trade

Rule 6 stops further legs once the cumulative shortfall would exceed `maxTotalDeviationBps`. Settled legs stay settled and the caller takes the Abort path; the caller sees a partial fill, not an unbounded loss.

### Registering an unsplit trade

`registerTrade(..., 1)` reverts `InvalidSubTradeCount(1)`. The N == 1 path skips the registry.

### No registry on the chain

`settlementRegistry` is zero on mainnet and on any chain with `deploySettlementRegistry` off. `planExecution` MUST throw for N >= 2 (Not yet implemented); today the plan succeeds and `SettlementRegistryClient` throws at construction, before value moves. The caller raises `splitThreshold` to settle unsplit, or uses a chain with a registry.

### Jurisdiction refuses the leg type, or signers are unavailable

In US, SG and UAE only 0x09 legs are accepted (XIP-1 Oracle constraint 6). `planExecution` MUST throw for another `legProofType` (Not yet implemented); today leg 0 reverts in the Oracle. Each 0x09 leg needs at least 2 provider signatures over its payload within `MAX_PROOF_AGE` before submission, at every `targetTimestamp` of a window up to 601,200 s. If signers are unavailable, the leg waits; past `expiresAt` the caller takes the Abort path.

## History

- 2026-11-12: Merged as Draft (#2).
- 2026-12-08: Resynced to shipped xochi-sdk, ERC-8262 and xochi on review; type Protocol -> Interface; retitled from "Adaptive Settlement Controls"; `discussions-to` fixed to #7; status stays Draft. PR #9.
- 2026-12-14: Resynced to ERC-8262 `78eab2c`: `registerTrade(tradeRef, ...)`, 16-leg cap, governance-block rule 9 (XIP-1 L8 keeper duties), overhead table and test vectors re-measured at `78eab2c`. PR #10.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
