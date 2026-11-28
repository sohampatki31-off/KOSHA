# Technical Stack Options — KOSHA for AIthon (no x402, no payments)

**Status: EXPLORATION DOCUMENT — pick one combination per row, mark it DECIDED at the bottom.**

This replaces the x402/Algorand-specific stack in the old KOSHA docs (Hono, `@x402-avm/*`, AlgoKit, GoPlausible facilitator — all dropped, none of it applies without payments). The AIthon template's Technical Approach slide (slide 3) explicitly asks for: Frontend & Backend frameworks, AI/ML libraries & models, Cloud & deployment tools, Version control & CI/CD — so this file is organized to map 1:1 onto that slide.

---

## Frontend

| Option | Notes |
|---|---|
| **React + Vite** (web) | Reuses the exact choice from the old KOSHA docs; fast, familiar, PWA-capable, good for a judge-facing live web demo |
| **React Native / Flutter** (mobile) | Worth it only if wearable/health-sensor integration (Google Fit, Apple HealthKit) is part of the live demo — those SDKs are mobile-first. Higher build cost. |
| **Next.js** | If you want SSR/easy deployment (e.g. Vercel) with minimal config; similar dev experience to React+Vite |

**Recommendation:** React + Vite for a web-only demo (matches team's existing familiarity from the AlgoVerse build); only go mobile if a real wearable integration is in scope for the demo.

## Backend

| Option | Notes |
|---|---|
| **FastAPI (Python)** | Best fit if the AI/ML layer (anomaly detection, symptom scoring) lives in the same language — avoids a cross-language boundary; also what the old docs used for the AI services layer |
| **Node/Express** | Fine if the team is more comfortable in JS/TS end-to-end; slightly more friction wiring in Python-only ML libraries |
| **Hono** | Was used for the old x402 resource servers *because* of x402 middleware support — no reason to keep it now that there's no payment middleware requirement; only keep if the team just likes it |

**Recommendation:** FastAPI — health signal processing and any ML/anomaly detection is much more likely to be Python-native (scikit-learn, pandas, etc.), so keeping backend and ML in one language removes a whole integration surface.

## AI / ML layer

| Component | Options |
|---|---|
| Conversational / hypothesis-forming agent | Claude or GPT-family API (hosted) — reuse the same "need hypothesis, never diagnosis" discipline from the old Companion Agent design |
| Anomaly/pattern detection on vitals | scikit-learn (simple thresholds/isolation forest) for a hackathon-scale demo; don't over-engineer a custom model in 10 days |
| Symptom/severity classification | Rule-based scoring first (deterministic, explainable, matches the "safety must not be probabilistic" principle carried over from the old KOSHA safety rules) — an ML classifier can be a "future work" line, not a must-build |
| Speech/voice input (if in scope) | Whisper API or browser-native Web Speech API for a cheap demo |

**Important carryover principle from the old safety architecture:** keep the **escalation/severity decision deterministic and rule-based**, not an LLM call — same reasoning as "never let an LLM authorise money" in the old docs, just applied to "never let an LLM alone decide someone isn't in danger." This is a strong, easy-to-explain answer if a judge asks about safety.

## Database

| Option | Notes |
|---|---|
| **PostgreSQL** | Good default; relational fits user/readings/consent/tier data well; easy to demo an ERD |
| **Firebase / Firestore** | Fastest to stand up for a hackathon if the team wants to skip backend-hosting entirely; less clean for the "isolated planes" privacy story since it's one shared project |
| **MongoDB** | Fine if readings are naturally document-shaped (varied signal types); slightly weaker for enforcing the "no member reference in the aggregate table" privacy pattern from the old design |

**Recommendation:** PostgreSQL if the team wants the privacy architecture (separate schemas/credentials per plane) to be demonstrably real; Firebase if speed-to-demo matters more than that architectural purity.

## Cloud & deployment

| Layer | Options |
|---|---|
| Frontend hosting | Vercel / Netlify (React/Next.js) |
| Backend hosting | Render / Railway / Fly.io (fast, free-tier friendly, good for a hackathon-lifespan deployment) |
| Database hosting | Supabase (Postgres) / Neon (Postgres) / Firebase |
| Wearable/health data (roadmap, not built) | ~~Google Fit API~~ — **correction per market research:** Google Fit is being retired (new sign-ups closed 1 May 2024, API fully off by end of 2026) and the Fitbit Web API is reported turning down Sept 2026. Use **Health Connect** (Android, on-device) or the account-based **Google Health API**, plus **Apple HealthKit** (iOS). Note: both Health Connect and HealthKit require a native mobile app — a React web app cannot read them directly, which is itself a reason the hackathon demo uses manual/simulated input, not live wearable data. |

**Recommendation:** Render/Railway + Supabase — free tiers, minutes to deploy, no infra work competing with build time for the actual product.

## Version control & CI/CD

| Option | Notes |
|---|---|
| GitHub + GitHub Actions | Standard, judges will expect to see a repo link; Actions can run a basic lint/test on push, which is enough to check the "CI/CD" box on the template honestly |
| GitHub only, no CI | Acceptable for hackathon scope if time is tight — just don't claim CI/CD on the slide if it doesn't exist (same "state it plainly" discipline the old KOSHA deck used for its own gaps) |

---

## Suggested full stack (one coherent recommendation)

```
Frontend:        React + Vite
Backend:         FastAPI (Python)
AI/ML:           Claude/GPT API (companion agent) + rule-based severity engine
                 + scikit-learn anomaly detection (optional, if time allows)
Database:        PostgreSQL (via Supabase)
Cloud:           Render/Railway (backend) + Vercel (frontend) + Supabase (DB)
Version control: GitHub (+ GitHub Actions if time allows)
Auth:            Supabase Auth / Firebase Auth
```

This is a direct, buildable-in-days stack with no payment dependencies, no blockchain dependencies, and a clean story for every box the AIthon Technical Approach slide asks about.

---

## Decision

**Status:** ✅ **DECIDED** — the recommended stack above (React + Vite · FastAPI · Claude/GPT companion + NEWS2-modelled rule-based severity engine · PostgreSQL/Supabase · Render/Vercel/Supabase · GitHub), with the Google Fit correction applied. See `02-system-architecture-options.md` for how this stack supports one integrated app rather than five separate ones.
