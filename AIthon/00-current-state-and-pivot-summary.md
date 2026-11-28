# KOSHA for AIthon 2.0 — Pivot Summary & Current State

**Status: EXPLORATION DOCUMENT — decisions here are proposals, not final. Edit freely.**

**Deadline:** PPT submission before **4 October 2026**.
**Event:** AIthon 2.0 (different competition from AlgoVerse — no x402/Algorand requirement).
**Track/domain:** Medical, Healthcare & AI.
**Team:** Slothdevs (same team as the AlgoVerse/KOSHA and SIH/DHRUVA submissions).

---

## 1. What changes from the AlgoVerse version of KOSHA

The original KOSHA (see `../KOSHA-master-project-document (1).md`, `../KOSHA-system-architecture (3).md`, `../kosha-x402-wellbeing-business-design (1).md`) was a **wellbeing settlement layer** — the entire thesis was built around x402 micropayments on Algorand settling sub-₹50 wellbeing transactions. That thesis does not apply here. AIthon has no payments requirement and no blockchain requirement — it's a healthcare/AI track judged on the standard template: Idea, Technical Approach, Feasibility & Viability, Impact & Benefits, Research & References.

| Keep | Drop | Reframe |
|---|---|---|
| Companion/agent concept that understands a person's state and responds | x402, Algorand, USDC ASA, facilitator, all settlement/blockchain plumbing | "Settlement layer" → **"AI health monitoring & response agent"** |
| Safety-first architecture: a deterministic gate that can never be blocked by anything else | Policy Engine as a *spending* authority, Settlement Service, pooled treasury, on-chain audit anchoring | Policy Engine's job (deterministic, non-LLM gate before anything serious happens) is repurposed as a **clinical-safety / escalation gate**, not a budget gate |
| Privacy architecture: isolated data planes, k-anonymity for any aggregate view (family/clinician/employer) | "Employer never sees the individual" framed around *spend* | Reframed around **health data**: caregiver/clinician sees only what the user consents to share, never raw continuous data by default |
| Multi-provider discovery concept | Discovery & Routing Agent as a *marketplace* ranker across paid providers | Repurposed as **triage routing**: which internal module or which human (GP, specialist, emergency service) a signal should go to |
| "Never diagnose, never treat" legal positioning | N/A | **This becomes more important, not less** — a monitoring agent that never claims clinical authority is the same legally-safe position as before, and still true for a pure-monitoring product |
| Tiered autonomy (Tier 0–3, human-in-the-loop scales with stakes) | Tier definitions keyed to ₹ amounts | Reframe tiers around **clinical severity**, not price — see `02-system-architecture-options.md` |

**One-line reframed pitch (draft, edit this):**
> KOSHA is an always-on AI health companion that continuously monitors a person's physical and mental wellbeing signals, detects patterns a person or family would miss, and routes anything serious to a human immediately and for free — with monetization limited to an optional Pro tier for deeper analytics and family sharing, not for care itself.

---

## 2. What "KOSHA already monitors everything" means for this pass

Per your instruction, this pass **does not need to design the monitoring/sensing layer from scratch** — assume it already exists conceptually (vitals, activity, sleep, mood/check-ins, symptom reports, medication adherence — whatever combination you've already decided). What this pass *does* need to nail down:

1. The **system architecture** without payments (`02-system-architecture-options.md`)
2. The **technical stack** to actually build/demo it (`03-technical-stack-options.md`)
3. The **monetization posture** — free now, gated-not-billed later (`01-payment-monetization-options.md`)

If "monitors everything" needs to be scoped for the deck (judges will ask *what* signals, specifically), fill in the table below before the PPT is finalized:

| Signal category | Source (assumed) | Included in AIthon demo? |
|---|---|---|
| Vitals (HR, SpO2, sleep, steps) | Phone sensors / wearable API (Google Fit, Apple Health, Fitbit) | ⬜ |
| Mood / mental state check-ins | Conversational agent, daily prompt | ⬜ |
| Symptom reports | User-reported, free text or structured form | ⬜ |
| Medication adherence | Reminders + confirmation | ⬜ |
| Environmental/context | Location, time-of-day, calendar load (optional) | ⬜ |

*(Check the boxes / delete rows that don't apply — this table should go into the "Idea Title" slide's problem/solution framing.)*

---

## 3. Assets available for the deck

- **Template:** `../ppt_model/AITHON_2.0_Presentation.pptx` — 7 slides, official structure, must be followed exactly (see slide 7, "Important Instructions," in that file).
- **Reference example (strong, already qualified):** `../ppt_model/dhruva_ppt_final.pptx` — Smart India Hackathon deck for DHRUVA (same team). Useful as a model for *depth and tone* per section, even though the domain (navigation) differs. Notably it:
  - Uses a "How it addresses the problem?" callout box on the Idea slide, separate from the solution bullets
  - Splits Feasibility into Feasibility (left) vs Business Potential (right) — worth mirroring for KOSHA's Economic Feasibility
  - Uses a dedicated "Key Benefits" panel with 8 short punchy lines on the Impact slide
  - Grounds References in real incidents/news, not just papers — KOSHA should do the same with real burnout/health-access statistics (many already sourced in the original KOSHA docs — McKinsey, Mpower, ComPsych, etc. — reusable here, but re-verify relevance to the *health monitoring* framing rather than the *wellbeing spend* framing)
- **Photos:** you're adding a folder of images to drop into the PPT — once that folder exists, the technical-stack slide (logos) and any architecture diagrams should be built to match the visual style of the images you provide, so wait to finalize the tech-stack slide layout until those land.

---

## 4. Open items before the PPT can be finalized

- [ ] Confirm the specific health signals KOSHA monitors for this pitch (table in §2)
- [ ] Confirm team details for the title slide (Problem Statement ID/Title/Category if AIthon assigns one, same as SIH's `SIH26168` style)
- [ ] Drop in the photos folder once ready
- [ ] Pick one option from each of `01`, `02`, `03` (or a hybrid) and mark it DECIDED
- [ ] Re-verify any reused statistics from the old KOSHA docs are still accurate/relevant to a monitoring (not spend) framing
