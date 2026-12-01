# DharaCheck — product & architecture

## Problem

Every day, drivers and fleet operators in Bangladesh receive traffic-fine
receipts (prosecution slips). A receipt states three things: the **offence**,
the **cited legal section**, and the **fine amount**. Detecting a violation
does not establish that these three agree with the law. Errors happen — a fine
above the statutory maximum, a section that does not match the described
offence, a missed exception — and contesting them is slow and opaque,
especially across Bangla and English paperwork.

For a fleet (logistics, ride-hailing, delivery), checking every receipt by hand
is staff time that scales linearly with the number of vehicles.

## Solution

DharaCheck reads a receipt, lets the user confirm the fields, and runs a
**deterministic rule engine** that checks the offence, cited section, amount,
repeat-offence conditions, and documented exceptions against the **Road
Transport Act, 2018**. It returns an explained status in Bangla or English, and
routes ambiguous, unreadable, or serious cases to a human reviewer.

Separating the three concerns — **reading** the receipt, **verifying** against
the law, and protecting **record integrity** — is what keeps the verdict
trustworthy. The rule engine alone decides; the explanation is built from fixed
bilingual templates, not free-form generation.

## User flow

```
Scan/upload ─▶ Read (OCR) ─▶ Confirm fields ─▶ Verify (rule engine) ─▶ Explain
                                                       │
                                        ambiguous / serious ─▶ Human review queue
```

## Architecture (built in the Dec 11–20 phase)

| Component | Technology | Responsibility |
|-----------|-----------|----------------|
| Mobile | Flet (Python) → Android APK | Capture/select receipt, confirm, view results & history, language/theme |
| Web | Responsive PWA | Upload, split receipt/field review, result history, reviewer queue |
| API & worker | FastAPI + Pydantic | Case ownership, uploads, revisions, job status, results, reviewer actions; background OCR |
| Persistence | SQLite + SQLAlchemy + Alembic | WAL + foreign keys; private receipts on persistent storage |
| OCR | PaddleOCR-VL (Bangla + English), server-side | Read receipts; keep text + coordinates; phone stays light |
| Rule engine | Deterministic Python | Match offence, check section, compare amount to statutory limits, apply repeat/exception rules |
| Integrity | SHA-256 | case / rules / result hashes; only opaque commitments exposed |

**Verdict statuses:** `valid`, `fine too high`, `below minimum`,
`reason mismatch`, `exception possible`, `exception not applicable`,
`manual review`.

## Why server-side OCR

PaddleOCR-VL handles printed Bangla and English with page coordinates but is
too heavy to run on a phone. The app uploads the image and the server does the
reading, so the APK stays small and the same model serves web and mobile.

## Integrity & privacy

Each decision stores a **case hash** (confirmed fields + result), a **dataset
hash** (the exact versioned rules used), and a **result hash** (status +
explanation). Recomputing and comparing against a trusted digest detects
tampering. Receipt images, names, and plate numbers stay private; any optional
blockchain anchoring would hold only the opaque hashes.

## Business model (fleet-first)

- **Per-seat SaaS** for fleet operators: a reviewer dashboard that measures
  **staff minutes saved per receipt** — the core SDG 8.2 productivity metric.
- **Pay-per-check API** for insurers, logistics platforms, and legal-aid NGOs.
- Free individual tier (one-off checks) as the top of the funnel.
