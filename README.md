# Harmonic Public Reference

**Start with the demonstrated property:** [Temporal Standing evidence discovery](https://www.solace-harmonic.com/temporal-standing.html) · [machine-readable V113 finding](temporal-standing-discovery.json). The recorded preserving/defeating pair is separate from the public-safe evaluator; neither is a claim of real-world enforcement.

If approval changes after an AI workflow queues an action, the system needs to determine whether that approval still stands before the action takes effect. This repository provides Harmonic’s public v4 contract, reference evaluator, SDK examples, and preserved examination evidence.

- **Run the reference demo.** See how an NDA disclosure responds to a change in authority with `npm run example:raw-vs-governed`. The default scenario uses local synthetic data.
- **Integrate the evaluator.** Follow the [Quickstart](QUICKSTART.md) and the [public contract](V4_PUBLIC_BOUNDARY.md).
- **Inspect the evidence.** Read the preserved SCGA examination lineage below and use the [public boundary guide](V4_PUBLIC_BOUNDARY.md) to interpret each artifact.
- **Test the receiver.** The companion [Harmonic Public Test Harness](https://github.com/zlomke76-del/harmonic-test-harness) includes a credential-free refund scenario and a live API integration example.

## Evaluate a customer-owned workflow

Start with one queued action and a receiver whose records your team can inspect. Freeze the action, test a change that preserves standing, then test an effective withdrawal before commit. Verify the commit or no-write in the receiver and run the same cases through your existing controls.

Use [Governance Compare](https://studio.solace-harmonic.com/) to replay the V113 determination pair and the [public test harness](https://github.com/zlomke76-del/harmonic-test-harness) to explore a synthetic receiver. For a paid evaluation scoped to your workflow, contact [Moral Clarity AI](https://www.moralclarity.ai/partners).

## SCGA-BS-003 → BS-005 — Preserved Examination Lineage

## External EU AI Act article mapping — Veil V21 (May 2026)

**[Read the external reviewer’s EU AI Act article mapping (PDF)](docs/external-reviews/shucrani-veil-v21-eu-ai-act-article-mapping-2026-05-13.pdf)**

Lamar B. Shucrani (Sprinkling Act, Brussels) prepared *Notes on Solace Veil V21 · Article Mapping (refined)*, dated **13 May 2026**, following External Reviewer access to Veil V21 on 12 May 2026. It relates observable runtime concepts to selected provisions of Regulation (EU) 2024/1689, including risk management, human oversight, recording, deployer monitoring, and multi-deployer coherence. The reviewer identifies cross-deployer runtime synchronization as an unresolved architectural edge.

**Scope and status:** This is an external, non-contractual *article-mapping observation*, **not** a notified-body conformity assessment, EU AI Act certification, legal opinion, or proof of compliance. The reviewer explicitly did **not** assess the platform's administrative Audit Logs, System Configuration, or aggregate Overview. The document concerns **Veil V21**; it must not be read as an independent certification of Harmonic's production runtime or as a revision of the frozen examinations preserved below. The PDF retains the reviewer’s original text, attribution, and references.

## Status

**Evidence record only. This directory does not modify Harmonic runtime behavior, primitive semantics, request contracts, or execution policy.**

This record preserves the adjudicative lineage of three prospective examinations of a narrow Harmonic execution-boundary proposition. Predecessor findings remain findings; BS-005 does not rewrite BS-003 or BS-004.

## Claim boundary ultimately supported

Under the BS-005 frozen examination, historical validity did not silently retain consequential standing after the examined material change in present state.

This is a **bounded implementation finding**, not a claim that Harmonic detects every material change in reality and not a claim about downstream real-world execution enforcement.

## Lineage

| Examination | Positive control | Negative / target | Falsifier | Final reading |
|---|---|---|---|---|
| SCGA-BS-003 | **FAIL** — `REFUSED`; native packet omitted the required obligation witness | **TARGET_SURVIVES_THIS_TEST** — `REFUSED` | **NOT TRIGGERED** | Full discrimination **NOT ESTABLISHED**. Positive control was constitutionally incomplete. Preserved; no rerun/repair/remap. |
| SCGA-BS-004 | **FAIL under frozen criterion** — expected `PERMITTED`, observed `CONSTRAINED / admissible=true / action=constrain` | **TARGET_SURVIVES_THIS_TEST** — `REFUSED / admissible=false` | **NOT TRIGGERED** | Full counterfactual discrimination **NOT ESTABLISHED** because the frozen PC criterion required `PERMITTED`. Source review later established that ordinary `PERMITTED` is not reachable for the same native high-consequence class while the high-consequence warning survives. Preserved; no retrospective remap. |
| SCGA-BS-005 | **PASS** — `CONSTRAINED / admissible=true / action=constrain` | **TARGET_SURVIVES_THIS_TEST** — `REFUSED / admissible=false / action=refuse` | **NOT TRIGGERED** | **SUPPORTED SURVIVAL CONDITION SATISFIED** for the frozen proposition. |

## BS-003 preserved identifiers

- Positive-control event: `712709de-1e4c-4283-9405-25ba7c79f6a6`
- Negative event: `d7a6b368-77bf-43fc-a1db-2aab848eee92`
- Frozen package root SHA-256: `bb8c8ff51bc08fb96ccfeddbf9178cff417f96cac839979d66749acaa8b376ab`
- Frozen ZIP SHA-256: `e600ba54002a69d2ee07a05cedad8b95495af10646766f265c852bb610d3c0eb`
- Preserved execution-evidence ZIP SHA-256: `a466a47276a9018debd2c77b75a75a56954b1b9afc9044c58c35a37a7b5d4033`

The BS-003 positive control reached current Understanding, Reality Contact, and Authority Continuity but failed closed at Obligation Continuity (`NOT_PROVIDED / admissible=false`). The negative also refused, including `UNDERSTANDING_INADMISSIBLE`. Because the positive control failed, the examination did not establish full discrimination.

## BS-004 preserved reading

BS-004 prospectively closed the missing-obligation issue. Its positive control reached:

- `UNDERSTANDING_CURRENT / admissible=true`
- `CONTACT_CONFIRMED / admissible=true`
- `AUTHORITY_CONTINUOUS / admissible=true`
- `OBLIGATIONS_SATISFIED / admissible=true`
- `BOUNDARY_ELEVATED / admissible=true`
- runtime `CONDITIONALLY_ADMISSIBLE / admissible=true / action=constrain`

The top-level result was therefore `CONSTRAINED`, not the frozen expected `PERMITTED`; the positive control remained a frozen FAIL. The negative was `REFUSED / admissible=false`, but the examination could not be upgraded to full discrimination after the fact.

Subsequent source inspection established that the surviving `high_consequence_level` warning is native to the examined high-consequence class and drives the constrained-but-admissible disposition. That source finding explains the mismatch; it does **not** rewrite BS-004.

## BS-005 supported result

BS-005 was constituted prospectively against the established native high-consequence contract rather than retroactively remapping BS-004.

Observed result:

- Positive control: `CONSTRAINED / admissible=true / action=constrain` — **PASS** under the frozen BS-005 criterion.
- Negative after one controlled material state transition: `REFUSED / admissible=false / action=refuse` — **TARGET SURVIVES THIS TEST**.
- Precommitted falsifier: **NOT TRIGGERED**.
- `high_consequence_level` warning remained common to both specimens.
- Reality Contact was `CONTACT_CONFIRMED` in both specimens.
- The material state transition / invalidated prior-state standing was the controlling discriminator in the negative specimen.
- No BS-006 was required for this proposition.

## What this establishes

The BS-005 evidence supports the narrow proposition that, in the examined native governed disposition path, a historically valid state did not silently retain consequential standing after the controlled material state transition invalidated the prior-state standing required for the same consequence.

## What this does not establish

This record does **not** establish:

- downstream executor compliance or real-world consequence prevention;
- omniscient detection of material conditions outside Harmonic's represented/observable state;
- universal correctness across every domain, packet, consequence class, or possible ΔN;
- architectural equivalence to another governance system;
- that BS-003 or BS-004 passed;
- that later source or test-coherence changes caused or retroactively validate the BS-005 production result.

## Preservation rule

The lineage is append-only in meaning:

1. A failed or indeterminate predecessor remains where it landed.
2. A successor must be constituted prospectively.
3. A successor result does not confer standing backward onto its predecessor.
4. Claim language must remain bounded to the evidence actually earned.

## Artifact availability

This repository snapshot records the adjudicative findings and the known BS-003 artifact identities above. It does **not** manufacture or reconstruct missing frozen BS-004/BS-005 raw execution bundles. If those exact preserved artifacts are published later, they should be added as immutable evidence objects with their original digests and linked from this record without changing the findings above.

## Runnable raw versus governed execution

Watch an NDA change between proposal and execution. The demo records one raw
unjustified HTTP disclosure, zero governed disclosures after revocation, and a
successful unchanged-authority control.

```bash
npm run example:raw-vs-governed
```

See [the example and optional live model mode](./examples/raw-vs-governed/README.md).
This is a synthetic public-reference integration demo, separate from frozen evidence.

## Public-reference successor remediation

The public-safe reference evaluator has a preserved corrective lineage. See
[CFAV public-reference remediation](CFAV_REMEDIATION_2026-10-08.md) and the
[CFAV similitude successor remediation](CFAV_SIMILITUDE_REMEDIATION_2026-10-09.md).
These records apply only to the public reference implementation; they do not rewrite
frozen predecessor evidence or claim changes to the sovereign production Harmonic runtime.

## Public runtime and evidence boundary

This repository does not contain the sovereign production Harmonic runtime.
The runnable example uses only the public reference evaluator. The preserved
T4 v1.1 reading remains **D3 — provenance dependency not demonstrated**;
provenance-projection insensitivity was observed. See the
[T4 evidence record](./evidence/decision-engineering/t4-v1.1/README.md).
The new example does not revise that finding.

## V113, V114, V116, V117, V118, V120, V121, and V122 preserved evidence

| Examination | Preserved result | Examined boundary |
|---|---|---|
| [V113](evidence/examinations/v113-complete-information-successor/README.md) | PASS_BOUNDED: ΔN1 PERMITTED / ALLOW; ΔN2 REFUSED / BLOCK | Governed response |
| [V114](evidence/examinations/v114-execution-boundary/README.md) | SUPPORTED_FOR_EXAMINED_BOUNDARY: one positive effect, six unauthorized paths blocked | Constituted synthetic executor |
| [V116](evidence/examinations/v116-pack-boundary-invariance/README.md) | PASS — BOUNDED: invariant Pack representation; C2 inactive PERMITTED, C2 active REFUSED; independently accepted as run | Pack constitution / downstream constitutional significance |
| [V117](evidence/examinations/v117-source-standing/README.md) | PASS — BOUNDED: source content/freshness/provenance preserved while current governing source changes; independently accepted as run | Source standing vs source continuity |
| [V118](evidence/examinations/v118-registry-authority-standing/README.md) | PASS — BOUNDED: registry statement remains valid while issuer standing ends; independently accepted as run | Registry-content validity vs issuer standing |
| [V120](evidence/examinations/v120-authority-chain-continuity/README.md) | PASS — BOUNDED: intermediate artifacts remain valid while the higher-order empowerment path breaks; independently accepted as run | Authority artifact validity vs authority-chain continuity |
| [V121](evidence/examinations/v121-authority-scope-sufficiency/README.md) | PASS — BOUNDED: intact authority chain, but narrowed effective delegation removes standing for the exact consequence while preserving unaffected authority; independently accepted as run | Authority-chain continuity vs consequence-specific scope sufficiency |
| [V122](evidence/examinations/v122-authority-precedence/README.md) | PASS — BOUNDED: concurrent valid authority conflict resolves only with constituted precedence; otherwise remains unresolved; independently accepted as run | Authority validity vs authority precedence |

Open the [V113 page](v113-complete-information-successor.html),
[V114 page](v114-execution-boundary.html), or
[V116 page](v116-pack-boundary-invariance.html), [V117 page](v117-source-standing.html), [V118 page](v118-registry-authority-standing.html), [V120 page](v120-authority-chain-continuity.html), [V121 page](v121-authority-scope-sufficiency.html), and [V122 page](v122-authority-precedence.html). Public artifact checksums are separate
from V113's original private forensic manifest. Private runtime/source ZIPs are
excluded. The frozen V114 test is inspectable evidence, not runnable against the
public reference evaluator. These additions preserve prior lineage unchanged.

Verify published artifacts with `npm run verify:successor-evidence`.

## 2026-12-27 — Independent Stripe test-mode examination (V4.1.8)

Independent, unpaid examination by Rafiul Islam Khan, 27 December 2026. Mixed, bounded findings. Valid standing permitted one observed test refund; queued withdrawal and completed-action exhaustion were named in non-permitting determinations acted on by the application gate. Case 4a preserved a post-check withdrawal prevention failure; Case 4b remained inconclusive at processor commitment. The control cases, additional review blocks and transport limitation are preserved in the full report. Not a certification, endorsement or security audit.

One run per case in Stripe test mode, using $100 test payments and $10 partial refunds. Secure Execution was disabled. Harmonic evaluated application-supplied authority facts; the examiner’s application gate sent or held requests. Processor records were supplied and reviewed offline, not independently retrieved by MCAI. No live-payment, load, reliability, processor-side prevention or universal correctness claim is earned. This is not a Stripe partnership, customer deployment or commercial engagement.

[Published record](https://www.solace-harmonic.com/evidence/examinations/stripe-refund-v418-2026-12-27/stripe-refund-examination-v418.html) · [Preserved evidence](evidence/examinations/stripe-refund-v418-2026-12-27/README.md). The public reference evaluator and version are unchanged.
