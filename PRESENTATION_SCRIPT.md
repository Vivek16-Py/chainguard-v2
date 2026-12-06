# ChainGuard v2 — Technical Seminar Presentation Script (10 min + 5 min Q&A)

- **Presenter:** Vivek Rathod, Roll No. B49, Third Year CSE, NMIET
- **Guide:** Miss. Sakshi Ambadkar
- **Live demo:** https://chainguard-v2-ten.vercel.app
- **Local demo:** http://127.0.0.1:5173/ (`cd "E:\Project\My seminar"` → `npm run dev`)
- **Report:** `ChainGuard_v2_Technical_Seminar_Report.pdf` (24 pages, Chapters 1–9 + References)

Total: **15 minutes = 10 min explanation + 5 min questions.**

## Timing plan
| Time | Part |
|---|---|
| 0:00–1:00 | Title + problem |
| 1:00–2:00 | Objectives + literature gap |
| 2:00–3:00 | Architecture + state machine |
| 3:00–7:00 | Live demo |
| 7:00–8:00 | Algorithm + case study |
| 8:00–9:00 | Advantages vs limitations |
| 9:00–10:00 | Future scope + conclusion |
| 10:00–15:00 | Questions & answers |

## Script

### 0:00 — Title & problem
"Respected guide and examiners, I am **Vivek Rathod, Roll No. B49**. My topic is *ChainGuard v2 — A Tamper-Evident Last-Mile Logistics Control Plane for Sealed Dispatch, Customer-Authorised Custody Breaks, and Unit-Exact Shrinkage Reconciliation*.
A warehouse dispatches 50 units plus 10 buffer units. The truck returns and the count fails. Where did the units go? Theft, damage, or a genuine breakdown? Usually there is **no proof**, because custody in transit was never recorded. The count exists, but has no authority. ChainGuard closes this custody gap."

### 1:00 — Objectives & literature gap
"My objectives: bind each consignment to a seal, driver, route and declared buffer; break the seal only with customer authorisation; freeze the expected return *before* dispatch; and lock settlement on any variance.
In the literature, Olsson and Mangiaracina map last-mile systems, Boysen covers warehouse counting accuracy, Kshetri and Azzi discuss blockchain traceability, and NIST SP 800-207 defines zero-trust authorisation. Each covers one fragment. **None integrates them into one custody plane for buffer stock — that is my gap and contribution.**"

### 2:00 — Architecture & state machine (Fig. 3.1 + 3.2)
"Four role planes — vendor, driver, customer, audit — share **one dispatch record** in a single Zustand store, so reconciliation compares fields within one record, not four systems. Custody follows a guarded state machine: `EN_ROUTE_SEALED → AWAITING_RETURN → RECONCILED / FRAUD_FLAGGED`. The seal can break only through a single-use customer token."

### 3:00 — Live demo (pre-open Vendor tab; reset demo data once)
"Vendor: **Sample load → Generate Seal & Dispatch**. Note the seal ID and *En Route · Sealed* status.
Driver: log a **breakdown** — time and GPS anchor are captured, so a genuine delay protects the driver. Back to *On Route*.
Customer: received intact, **2 damaged swapped**, note added — mandatory for swaps. **Authorize Seal Break**. Token issued; expected return frozen: *(10 − 2) + 2 = 10 units must return*.
Audit: **Simulate 2-unit shortfall → Complete check-in** → *CRITICAL SHRINKAGE DETECTED*, payout locked. Note DSP-1036 in the fleet is cleanly reconciled — the system rewards honest custody."

### 7:00 — Algorithm & case study
"Three rules: the return invariant above; unit-exact variance — shortage *or* surplus flags; and driver trust score **100 − 22 per missing unit − 4 per incident − 3 per deviation**, valued at ₹1,200 per unit. Seeded case **DSP-1030** shows the full fraud path and ₹2,400 exposure stopped."

### 8:00 — Advantages & limitations
"Advantages: one record, consent before break, disputes become data. Honest limitations: the trust boundary today is the **browser**, identifiers are not cryptographic signatures, telemetry is simulated, and settlement is a flag — not a payment. That is why I claim *tamper-evident workflow for a single fleet*, not tamper-proof production security. Blockchain is deliberately avoided here — Kshetri and Azzi show its trust-anchor and cost problems at pilot scale."

### 9:00 — Future scope & conclusion
"Future scope: server-side custody service, signed tokens and hardware e-seals, hash-chained evidence log, settlement integration, and EPCIS for inter-company traceability.
In one line, the pattern is: **one active seal, consent before break, buffer as expected return, variance as settlement gate.** Thank you — I welcome your questions."

## Demo fallback
If the demo fails: "The seeded fleet already shows this exact case — DSP-1030 is flagged in the audit table — so let me walk you through that record, and here is the screenshot of the live modal."

## Q&A bank (10:00–15:00, ~30-second answers)
1. **Why no backend?** Prototype scope; the browser store proves the custody workflow. Production needs a server-side custody service — future scope, honestly stated.
2. **Is the seal tamper-proof?** No — tamper-*evident* workflow. Check digit today; digital signature / hardware seal in production.
3. **Why trust-score weights 22/4/3?** Transparent policy parameters — a missing unit costs far more than a reported incident; management can tune them.
4. **How is GPS verified if simulated?** Production: device GPS + timestamps. Here the *anchoring concept* is demonstrated.
5. **Why not blockchain?** Trust-anchor and cost problems for a single fleet (Kshetri/Azzi); ChainGuard keeps the evidence model without the overhead.
6. **What stops the driver editing counts?** Cargo hold is read-only for drivers; counts are attested by customer at delivery and warehouse at return — within one record.
7. **Scalability / multi-user?** Single Zustand store + localStorage today; server service with per-request authorisation (NIST zero trust) is the scaling path.

## Rehearsal tip
Practice only the demo clicks 3 times with a timer — if you hit 7:00 on the shrinkage modal, you are on schedule.
