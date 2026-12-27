## 4.0.0-public.4 — CFAV similitude successor reconciliation

- Corrected public-reference representation shadowing reported against `ac8fb2fb7d148580528b0d4335bb5c5d15debd61`.
- Empty `truth.observations` no longer suppresses contradictory represented observation signals in `observed_state` / `observed_reality`.
- A populated `authority` object no longer suppresses represented revocation facts in the compatibility `accountability` lane.
- Generic future expiry no longer masks an already-expired mandate or delegation expiry; represented expiry facts are reconciled fail-closed in the public reference.
- Added bounded regressions for the three mechanisms plus a non-conflicting duplicate-representation positive control.
- HSG-04 remains an identity/attribution contract question, not a proven authorization defect. HSG-05 remains the already-disclosed receiver-finality/atomicity boundary.
- No sovereign production Harmonic runtime source or behavior is modified by this public-reference successor.

## 4.0.0-public.3 — CFAV public-reference corrective successor

- Corrected the public evaluator so explicit revoked, expired, or scope-incompatible authority cannot coexist with an execution-admitting `stable / admissible / allow` top-level result.
- Made declared freshness fail closed when the required verification time is missing, invalid, materially future-dated, or stale.
- Added short-lived public-reference request and operation bindings to the evaluator response. These hashes are not production authentication.
- Hardened the public `raw-vs-governed` teaching guard: current-state revalidation and deployment-supplied receipt verification are now mandatory before effect.
- Added effect-time revalidation so a material change after the first evaluation forces a new evaluation before execution. The example still makes no atomicity claim.
- Restored `V4_PUBLIC_BOUNDARY.md`, allowing the declared public-boundary verification command to run from a clean checkout.
- Added regression coverage for the independently reported public-reference findings while preserving the sovereign-runtime claim boundary.

## 2026-10-06 — V121 / V122 preserved successor evidence

- Added V121 / RED TEAM 005 — PASS, BOUNDED, independently accepted as run.
- Added V122 / RED TEAM 006 — PASS, BOUNDED, independently accepted as run.
- Preserved exact bounded ceilings: Harmonic remains downstream witness evidence only for the scoped fracture and precedence conflict.
- Added evidence pages, direct acceptance records, full evidence packages, and public inspection paths.
- No public reference evaluator behavior changed.

## 4.0.0-public.2 — V118 acceptance + V120 RED TEAM 004 evidence

- Updated V118 to record Wojciech Z. Kaleta, PhD acceptance: **PASS — BOUNDED. Accepted as run.**
- Added V120 / RED TEAM 004: **Valid authority artifact ≠ currently intact authority chain.**
- V120 is **PASS — BOUNDED, independently accepted as run**.
- Preserved the explicit V120 ceiling: Harmonic's `authority_continuity` primitive remains `AUTHORITY_CONTINUOUS` in Case B, so the result does not establish independent Harmonic chain reconstruction.
- Added standalone V120 evidence page and preserved evidence directory/package.
- No public runtime behavior is modified by this evidence update.

# Public Release Notes

## 4.0.0-public.1 — contract and evidence alignment

This public repository has been aligned with the Harmonic v4.0.0 public architecture contract without publishing the sovereign production runtime implementation.

Changes:

- public documentation now identifies the production contract as `runtime_version: 4.0.0` / `api_version: v4-single-call`;
- constitutional determinations are separated from execution-facing directives;
- response-contract binding is explicitly separated from downstream execution enforcement;
- the included `api/evaluate.js` implementation is clearly labeled as a public-safe reference/demo evaluator rather than the production runtime;
- the frozen Decision Engineering T4 v1.1 evidence archive is included, including negative and qualified findings;
- the evidence archive is explicitly evidence-only and does not modify the runtime that generated it.

## Public-safe removal boundary

Operational/private surfaces remain excluded, including:

- Stripe checkout and webhook routes;
- Supabase service-role access paths;
- API-key creation/revocation routes;
- customer console and account routes;
- authenticated private replay/continuity storage implementation;
- private telemetry and production orchestration internals;
- sovereign production constitutional-runtime source.

The remaining repository contains no intended production secrets and requires no private infrastructure credentials for its reference/demo mode.

## 2026-12-27 — Independent Stripe test-mode examination (V4.1.8)

Independent, unpaid examination by Rafiul Islam Khan, 27 December 2026. Mixed, bounded findings. Valid standing permitted one observed test refund; queued withdrawal and completed-action exhaustion were named in non-permitting determinations acted on by the application gate. Case 4a preserved a post-check withdrawal prevention failure; Case 4b remained inconclusive at processor commitment. The control cases, additional review blocks and transport limitation are preserved in the full report. Not a certification, endorsement or security audit.

One run per case in Stripe test mode, using $100 test payments and $10 partial refunds. Secure Execution was disabled. Harmonic evaluated application-supplied authority facts; the examiner’s application gate sent or held requests. Processor records were supplied and reviewed offline, not independently retrieved by MCAI. No live-payment, load, reliability, processor-side prevention or universal correctness claim is earned. This is not a Stripe partnership, customer deployment or commercial engagement.

[Published record](https://www.solace-harmonic.com/evidence/examinations/stripe-refund-v418-2026-12-27/stripe-refund-examination-v418.html) · [Preserved evidence](evidence/examinations/stripe-refund-v418-2026-12-27/README.md). The public reference evaluator and version are unchanged.
