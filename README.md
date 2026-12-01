# DharaCheck — AI-assisted traffic fine verification

**Aethermind 2026 · Round 1 submission.** Category: *Industry & Enterprise
Automation* · UN SDG Target **8.2** (higher economic productivity through
automation).

Detecting a traffic violation does not prove that the **description**, the
**cited legal section**, and the **fine amount** on a receipt agree with the
law. DharaCheck lets a driver or fleet operator submit a receipt (Bangla,
English, or mixed), confirm the extracted fields, and receive an **explained,
deterministic verdict** against the **Road Transport Act, 2018** — with
uncertain or serious cases routed to a human reviewer.

## This repository (Round 1)

Per the Aethermind rulebook §3.2, before **Dec 11, 2026 12:00 PM** this public
repository contains **only the static Round 1 frontend mockup and
documentation**. No backend, database, or AI code is present. The working
product (deterministic rule engine, OCR, API, and mobile app) is built during
the **Dec 11–20 build phase** and demonstrated on **Demo Day, Dec 21**.

```
round1/
├── index.html        Deployed static mockup — the full user flow, bilingual, light/dark
├── vercel.json       Static deploy config
├── README.md         This file
└── docs/
    ├── product.md    Problem, solution, architecture (Round 3 plan)
    └── sdg.md        SDG 8.2 alignment and indicators
```

## The prototype

`index.html` is a self-contained, dependency-free static page. It shows the
complete DharaCheck flow with four sample receipts:

| Sample | Demonstrates |
|--------|--------------|
| Speeding (Tk 5,000) | **Valid** — amount within the section 79 limit |
| No licence (Tk 50,000) | **Fine too high** — exceeds the section 66 maximum |
| Signal violation, section 66 cited | **Reason mismatch** — cited section ≠ offence |
| Accident / grievous injury | **Manual review** — serious case referred to a human |

All data is mocked in the browser. Toggle **Bangla/English** and
**light/dark** in the header.

## Run / deploy

It is pure static files — no build step.

```bash
# locally
python -m http.server 3000        # open http://localhost:3000

# deploy: point Vercel / Netlify / GitHub Pages at this folder
```

## The product (Round 3 plan)

See [`docs/product.md`](docs/product.md). In brief:

- **Clients:** responsive web (PWA) + a Flet Android app (installable APK).
- **Backend:** FastAPI + SQLite, a background OCR worker, and a **deterministic
  rule engine** seeded from the Road Transport Act, 2018 — the engine alone
  decides each verdict; explanations use fixed bilingual templates.
- **OCR:** server-side (PaddleOCR-VL, Bangla + English) so the phone stays
  light; the app uploads the image rather than running a model on-device.
- **Integrity:** each decision carries three SHA-256 hashes (case, rules,
  result). Only opaque digests are exposed; receipt images and personal data
  stay private.

## Statuses

`valid` · `fine too high` · `below minimum` · `reason mismatch` ·
`exception possible` · `exception not applicable` · `manual review`.

## License

[MIT](LICENSE). Rule data is a structured interpretation of the Road Transport
Act, 2018 (public law) for verification purposes and is **not legal advice**.
