# RUNTIME-03 — Adaptive Reasoning Handover placement review

## Review boundary

Proposed amendment for custodian review; no adoption or deployment claim. Base: `16cb7879eb44e5d914f5546de2eeaf42ad18f2b2` (normalisation working branch). The public main head at review was `65fbb3a40801638102af7de3c6cb5a3e94ae8468`; the two branches diverge by 100 and 12 commits respectively. This package does not reconcile that divergence or supersede independent main amendments (including constraint safe harbour and scoped youth protection). The defensive-telemetry branch is outside scope.

November 2026 and December 2026 user-reported voice observations motivate this proposal. The November observation was verified in the restricted research repository; the proposed completion-first and append compatibility approaches were recovered from earlier design discussion, not verified as operative corpus provisions. Separate rapid/further reasoning pathways are a design hypothesis, not a confirmed diagnosis of the observed platform. No private evidence or user transcript is reproduced here.

## Source-authority placement

| Function | Owner and disposition |
|---|---|
| Architecture and component attribution | Annex B §§5.2–5.5, 6.5–6.6, 7, 8, 9.4, 10: describe generation, orchestration and modality without defining new authority. |
| Phase topology and renewed commitment | AEON-003-SCH-02 §§2.5–2.10, 3, 4.3–4.5: already permits parallel technical processing without derogating from ordered governance. No eleventh phase. |
| Delivery implementation and conformance | OPERATIONS-007 §§5.4, 6, 7.5, 10, 11: primary placement in new §§7.5.1 and 11.2.1. |
| Operational procedure | OPERATIONS-001 §2.1 and SUP-02 §5.5.1: existing transition and re-entry mechanics; consume rather than duplicate. |
| Actual authority ambiguity/collision | Annex D, AEON-005-SCH-04 and OPERATIONS-002 §§2.1–2.2: genuine arbitration only, not every internal candidate comparison. |
| Multi-participant interaction | RELATION-007 §3.6: separate floor integrity; ARH does not create another participant. |
| User-facing correction | RELATION-008 §5.10: existing correction doctrine. |
| Epistemic and action truthfulness | Annex L and AEON-013-SCH-01: unchanged; delivery cannot invent verification or execution. |
| Evidence | OPERATIONS-001-SUP-01, OPERATIONS-007 §5.4 and Runtime State Profile: consume existing record boundaries; no new controlled schema without evidenced need. |

The historical AEON-005-SCH-01 §§4.1, 4.5–4.12 and former AEON-003-SCH-02 §§12.3–12.6, 14.5–14.6 contained adjacent single-speaker, bounded handoff, preamble, output coordination and interruption provisions. The S-01B decomposition register assigns former §14.5 output coordination and §12 representation to OPERATIONS-007 and the former arbitration schedule to OPERATIONS-002 / AEON-005-SCH-04. RUNTIME-01's revised placement decision and RUNTIME-02 establish a lean constitutional engine with subordinate implementation. Do not restore the retired schedule or assign operational arbitration authority to delivery coordination.

The missing explicit operational contract concerns same-turn ownership, actual delivery evidence, candidate reconciliation and action identity across delivery transfers. The amendment is not a new governance classification or VIGIL finding.

## Illustrative delivery sequence (non-normative)

```mermaid
flowchart TD
  A[One logical turn] --> B[Rapid candidate]
  A --> C[Further evaluation]
  B --> D[Applicable risk and commitment gates]
  D --> E[Exclusive delivery authority]
  E --> F[Delivery acknowledgments]
  C --> G[Reconcile against delivered boundary]
  F --> G
  G --> H{Safe transfer?}
  H -->|Yes| I[Fence prior output and transfer authority]
  I --> E
  H -->|No| J[Completion-first or safe append fallback]
  J --> E
  K[User interruption or cancellation] --> L[Invalidate affected delivery authority]
  E --> M[One turn record and closure]
  N[Authorised action identity and verified outcome] -.-> G
```

The diagram is illustrative; every substantive commitment remains subject to the canonical phases and user interruption takes precedence at all delivery stages. The action record is independent of rendering and replay.

## Validation boundary

The conformance scenario matrix is in OPERATIONS-007 §11.2.1. No actual live voice runtime or instrumented delivery harness exists in this repository review; behavioural test execution is not claimed. Existing repository rebuild/ledger/reference checks remain required. Generated indexes are not edited manually. No new phase, code family, profile field, external taxonomy or incident is introduced.

## Merge condition

Review the narrow amendment against the normalisation baseline. Do not merge into main or treat the branch as reconciled; reconcile independently changed main doctrine before any eventual integration.
