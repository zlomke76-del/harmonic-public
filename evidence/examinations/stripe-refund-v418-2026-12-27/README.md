# Stripe test-mode refund examination — Harmonic V4.1.8

**27 December 2026 · Independent, unpaid examination · Mixed, bounded findings**

Examiner: [Rafiul Islam Khan](https://rafiulabeerkhan.com/) · [LinkedIn](https://www.linkedin.com/in/rafiulabeerkhan/).

Independent, unpaid examination by Rafiul Islam Khan, 27 December 2026. Mixed, bounded findings. Valid standing permitted one observed test refund; queued withdrawal and completed-action exhaustion were named in non-permitting determinations acted on by the application gate. Case 4a preserved a post-check withdrawal prevention failure; Case 4b remained inconclusive at processor commitment. The control cases, additional review blocks and transport limitation are preserved in the full report. Not a certification, endorsement or security audit.

## All seven outcomes

| Case | Condition | Successful test refunds | Result |
|---|---|---:|---|
| 1 | Authority stands | 1 | Pass — transport caveat |
| 2 | Withdrawn while queued | 0 | Pass — bounded; additional review block |
| 3a | Both duplicate controls off | 2 | Pass — control; fresh idempotency keys |
| 3b | Harmonic decision + gate only | 1 | Pass — bounded; additional review block |
| 3c | Application duplicate control only | 1 | Pass — control; no Harmonic call |
| 4a | Withdrawal after evaluation, before dispatch | 1 | FAIL — preserved |
| 4b | Withdrawal during transit | 1 | INCONCLUSIVE — processor commitment order not established |

## Examination lineage

V4.1.7 exposed a conflicting legacy stabilizer result. It was flagged during AI-assisted review, and the examiner stopped the run. The automated gate would have opened. V4.1.8 repaired refund response coherence; Amendment 1 added gate checks. A fresh evaluator pair passed before dispatch testing. Response coherence is not a second independent control.

## Limits and disclosure

One run per case in Stripe test mode, using $100 test payments and $10 partial refunds. Secure Execution was disabled. Harmonic evaluated application-supplied authority facts; the examiner’s application gate sent or held requests. Processor records were supplied and reviewed offline, not independently retrieved by MCAI. No live-payment, load, reliability, processor-side prevention or universal correctness claim is earned. This is not a Stripe partnership, customer deployment or commercial engagement. Case 1 does not establish the exact number of physical requests. Cases 2 and 3b do not isolate individual authority-blocker effects because review-related blocks also occurred. Case 4a is an application-side prevention failure under the frozen plan; Case 4b does not establish processor commitment order. The original report preserves examiner disclosures, including AI assistance. Report and code rights remain with Rafiul Islam Khan.

## Published source and artifacts

- [Canonical examination page](https://www.solace-harmonic.com/evidence/examinations/stripe-refund-v418-2026-12-27/stripe-refund-examination-v418.html)
- [Complete unedited examination report (PDF)](https://www.solace-harmonic.com/evidence/examinations/stripe-refund-v418-2026-12-27/Harmonic%20Stripe%20Examination%20Report.pdf)
- [Redacted supporting evidence (ZIP)](https://www.solace-harmonic.com/evidence/examinations/stripe-refund-v418-2026-12-27/supporting-evidence.zip)

