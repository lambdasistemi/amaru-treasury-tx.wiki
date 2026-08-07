# M1 — WingRiders USDM treasury execution

Updated: 2026-08-07

Legend: ✅ done · 🟡 active/next · ⏳ queued · ⛔ blocked · ❓ unknown

```mermaid
flowchart LR
  R["✅ Research: liquidity and V2 reclaim semantics"] --> E1["✅ Epic A: no-Aiken certification"]
  E1 --> Q["🟡 #492: executable quotes + unbatched requests"]
  Q --> E2["⏳ Epic B: venue abstraction and WingRiders adapter"]
  E1 --> C["❓ Operator decision: reclaim-key identity and pilot cap"]
  E2 --> C
  C --> P["⏳ Bounded mainnet pilot"]
  P --> A["⏳ Published milestone artifact + outcome audit"]
  A --> M["⛔ Eight-order migration: explicit go required"]
```

Order only; no schedule is implied.

## Current finding

Epic A is accepted: **`NO-AIKEN-CERTIFIED; LIVE OPERATION UNPROVEN PENDING PILOT`**. The deployed
WingRiders V2 contracts can settle a datum-carrying output that the unchanged deployed Amaru treasury
validator can spend. The accepted evidence is signed and preserved on remote branch
`491-wingriders-certification@4a01c343`.

The operator has reopened read-only research as ticket #492 because today's WingRiders reserves yield
about **37,263 USDM** for the full **209,424 ADA** swap offer, below the existing orders' **40,000
USDM** minimum. Reaching 40,000 through that pool would require about **17,316 additional ADA**.
Executable venue economics and the reason real script-beneficiary requests expired unbatched now
precede any adapter build or pilot.

WingRiders V2 reclaim still checks exactly one pubkey owner. That owner can reclaim at any time and
may redirect the value. A script/native multisig owner is rejected by the deployed validator.
Therefore this milestone does not claim on-chain equivalence to Sundae's Amaru two-of-four
cancellation policy; it bounds and exposes the operational exception.

## Active stop condition

The certification run ended with independently accepted `CERTIFICATION-PASS`. The operator then
commissioned exactly one read-only continuation: cross-venue executable quotes, explicitly including Danogo, and the
unbatched-script-beneficiary investigation in #492. No implementation, pilot, signing, submission,
cancellation, or value movement is authorized.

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
- ✅ The WingRiders compensation datum was proven spendable by the unchanged deployed Amaru treasury validator, with a rejecting diversion control.
- ❓ The live WingRiders off-chain agent may decline an otherwise valid request; only a separately authorized pilot can close this operational gap.
- ❓ Holder-address APIs did not enumerate venues reliably: the observed Blockfrost endpoint is not quantity-ordered, and the Koios result cap covered only about 16% of USDM supply with no visible pool script. Ticket #492 must use venue-specific or aggregator executable-quote instruments rather than infer absence from those incomplete lists.
- ⛔ Mainnet submission and migration remain blocked until the released artifact passes the live-boundary pilot and the operator says go.
- ⛔ Any design requiring a WingRiders smart-contract change is permanently out of scope.
- ⛔ The immutable evidence branch is CI-red at format-check and must not be merged as-is; reformatting its four manifest-bound harness files would invalidate the accepted snapshot.
