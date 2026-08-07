# M1 — WingRiders USDM treasury execution

Updated: 2026-08-07

Legend: ✅ done · 🟡 active/next · ⏳ queued · ⛔ blocked · ❓ unknown

```mermaid
flowchart LR
  R["✅ Research: liquidity and V2 reclaim semantics"] --> E1["🟡 Epic A: unchanged-contract certification"]
  R --> E2["⏳ Epic B: venue abstraction and WingRiders adapter"]
  E1 --> C["❓ Operator decision: reclaim-key identity and pilot cap"]
  E2 --> C
  C --> P["⏳ Bounded mainnet pilot"]
  P --> A["⏳ Published milestone artifact + outcome audit"]
  A --> M["⛔ Eight-order migration: explicit go required"]
```

Order only; no schedule is implied.

## Current finding

USDM liquidity is concentrated on WingRiders, but WingRiders V2 reclaim checks exactly one pubkey owner. That owner can reclaim at any time and may redirect the value. A script/native multisig owner is rejected by the deployed validator. Therefore this milestone does not claim on-chain equivalence to Sundae's Amaru two-of-four cancellation policy; it bounds and exposes the operational exception.

## Active stop condition

The current run is research/certification only. It ends when Epic A produces an independently accepted `CERTIFICATION-PASS` or `CERTIFICATION-FAILED` on operating against the deployed WingRiders V2 contracts unchanged. No implementation ticket may be dispatched, and no transaction may be signed, submitted, cancelled, or otherwise move value in this run.

A PASS is deliberately narrower than production readiness: it certifies deployed-contract compatibility and the absence of a required Aiken/validator/fork/redeployment change. Live WingRiders agent acceptance remains unproven until a separately authorized bounded pilot.

The eight live Sundae outputs currently contain `209,450.323770 ADA`: `209,424.083770 ADA` is the encoded swap offer and `26.240000 ADA` is eight times the configured `3.28 ADA` per-order overhead.

## Priority

1. Prove the exact deployed contract boundary and treasury settlement datum.
2. Generalize the existing swap builder behind a venue-tagged intent while preserving Sundae behavior.
3. Add quote binding, exposure/deadline gates, inspection, and reclaim.
4. Release the milestone artifact and run an operator-authorized bounded pilot.
5. Only after pilot acceptance, request separate authorization to cancel and migrate the eight pending orders.

## Blockers and unknowns

- ❓ Reclaim owner identity and permitted per-order/aggregate cap require operator approval.
- ❓ WingRiders compensation datum must be proven spendable by the Amaru treasury validator with a negative control.
- ❓ The live WingRiders off-chain agent may decline an otherwise valid request; only a separately authorized pilot can close this operational gap.
- ⛔ Mainnet submission and migration remain blocked until the released artifact passes the live-boundary pilot and the operator says go.
- ⛔ Any design requiring a WingRiders smart-contract change is permanently out of scope.
