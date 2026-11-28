# System Architecture Options — KOSHA for AIthon (no x402, no payments)

**Status: EXPLORATION DOCUMENT — pick one, mark it DECIDED at the bottom.**

This replaces the settlement-centric architecture in `../KOSHA-system-architecture (3).md`. That document's *discipline* (planes as trust boundaries, a deterministic gate that nothing can bypass, privacy as an architectural property not a policy promise) is worth keeping — its *content* (Settlement Service, Policy Engine as spend-authority, pooled treasury, on-chain audit) is not applicable here and is dropped.

---

## What every option keeps from the old design, reframed

| Old concept (x402 KOSHA) | New concept (AIthon KOSHA) |
|---|---|
| Safety Gate — deterministic, runs before payment logic, crisis bypasses everything | **Escalation Gate** — deterministic, runs before/alongside the AI layer, a severe signal (e.g. vitals in a dangerous range, crisis language) bypasses the chat/AI layer entirely and goes straight to a human/emergency contact |
| Companion Agent — forms a "need hypothesis," never a diagnosis | **Health Companion Agent** — same discipline: forms a hypothesis/pattern observation, never a diagnosis, always discloses it's AI |
| Policy Engine — deterministic, decides if a *purchase* is authorised | **Rules/Triage Engine** — deterministic, decides *severity tier* and *routing* (self-care tip vs. notify family vs. notify clinician vs. call emergency services) |
| Discovery & Routing Agent — finds a paid provider | **Insight/Routing Agent** — finds the right *internal module or human* to route a signal to (no payment involved) |
| Settlement Service (holds keys, pays providers) | **Removed entirely.** No replacement needed — there's no money moving in the core product. |
| Employee Plane / Aggregation Plane / no-read-path privacy design | **Kept almost as-is** — swap "employer" for "family member / caregiver / clinician (with consent)," swap "spend data" for "health data" |
| Outcome & Follow-up Agent | **Kept** — checks in after an alert/suggestion, useful for both the product story and the "Impact" slide's feedback loop |

---

## Option A — Minimal monolith (fastest to build and demo)

One backend service, one database, one frontend. No agent framework, no multi-process separation.

```
[ Mobile/Web App ] → [ Single Backend API ] → [ LLM API (chat + hypothesis) ]
                              │
                              ├─→ [ Rules Engine (in-process function) ] → severity tier
                              │         │
                              │         └─ severe → [ Alert: SMS/call to emergency contact ]
                              │
                              └─→ [ Database: user, readings, history, tier flag ]
```

- **Pros:** buildable by a small team in days; nothing to misconfigure across processes; easiest to demo live
- **Cons:** the "safety gate is architecturally unbypassable" story is weaker — it's just a function call in the same process, not a structural guarantee. Fine for a hackathon demo; say so honestly if asked, don't overclaim architectural rigor you didn't build.
- **Best for:** if the team is small/time-constrained and the priority is a working, demoable product over an impressive architecture diagram.

## Option B — Multi-agent, planes kept (closest to the original KOSHA discipline)

Keeps the plane separation from the old architecture doc, minus everything payment-related.

```
┌─ CLIENT PLANE ─────────────┐
│ User App · Caregiver/Clinician View (consent-gated) │
└──────────────┬──────────────┘
               ▼
        EDGE — auth, tenancy, rate limit
               │
   ┌───────────┴────────────┐
   ▼                         ▼
PERSONAL PLANE          AGGREGATION/SHARING PLANE
(private, isolated)     (only what user consents to share)
 - Escalation Gate           - Family/clinician dashboard
   (deterministic,           - No raw data by default —
    runs FIRST)                only consented summaries
 - Health Companion Agent    - No read path to personal
   (LLM, hypothesis only)      plane without consent record
 - Encrypted health store
 - Consent ledger
               │
               ▼
      ORCHESTRATION LAYER
 - Rules/Triage Engine (deterministic, severity tiers)
 - Insight/Routing Agent (which module/human handles this)
 - Outcome/Follow-up Agent (checks back, feeds ranking)
               │
               ▼
      EMERGENCY ROUTE (free, always available)
 - Family contact · on-call clinician · emergency services
 - No dependency on AI layer, database, or anything else being up
```

- **Pros:** directly reuses the strongest, most judge-impressive parts of the original KOSHA thinking (architectural privacy, unbypassable safety path, agent-vs-deterministic-code separation) — and these arguments **transfer perfectly** to a healthcare monitoring product, arguably better than they fit the original wellbeing-spend framing
- **Cons:** more moving parts to actually build and keep working for a live demo; requires discipline to not let the demo secretly depend on the "isolated" plane being reachable
- **Best for:** if the team has bandwidth to build a few real services (even in one repo, as long as the *boundaries* are real) and wants the Technical Approach / Feasibility slides to carry real architectural weight, not just a nice diagram

## Option C — Full platform with wearables/EHR (roadmap-only, not built for the hackathon)

For the "Scalability" part of the Impact & Benefits slide and the Feasibility slide's "future expansion potential" — describe, don't build:

```
Wearables (Google Fit / Apple Health / Fitbit) ─┐
Manual check-ins (mood, symptoms) ──────────────┼─→ [ Ingestion Layer ]
EHR / hospital records (future, with consent) ──┘         │
                                                            ▼
                                              [ Anomaly Detection / ML Layer ]
                                                            │
                                                            ▼
                                          [ Same Orchestration Layer as Option B ]
                                                            │
                                              ┌─────────────┼─────────────┐
                                              ▼             ▼             ▼
                                        Self-care tip   Family alert   Clinician handoff
```

- **Pros:** shows judges a credible path to scale beyond the hackathon prototype, without needing to build any of it now
- **Cons:** must be clearly labeled "roadmap" — do not present as built, mirrors the honest disclosure the old KOSHA deck used for its "planned next / not built" slide (see `../ppt_model` comparison — the AlgoVerse deck's slide 9 does this well and it read as a strength, not a weakness)

---

## Recommendation

**Build Option A or a lightly-structured version of Option B** depending on team bandwidth (the escalation gate and the personal/shared-data split are the two things worth keeping real even under time pressure — they're what makes this a "health architecture" instead of "a chatbot with a database"). **Present Option C as the scalability roadmap slide**, explicitly not built.

The one thing to keep non-negotiable regardless of option chosen (this is a direct carryover from the old KOSHA safety rules and is *more* relevant now, not less): **the emergency/escalation route must never depend on the AI layer, the database, or any other component being up.** A person in a health crisis must always reach a human path, even if everything else in the demo is broken.

---

## Decision

**Status:** ✅ **DECIDED — Option A, as one single integrated application.**

Confirmed after reviewing `../KOSHA-market-research.md`: KOSHA's five defining traits (continuous body-signal monitoring, an AI companion that explains patterns, mental-wellbeing check-ins, a deterministic escalation gate, and consent-gated family/clinician sharing) are built as **one app with one data flow**, not five separate apps or services stitched together. The explicit reason: every competitor in the market research either covers the body (WHOOP, Oura, Dozee) *or* the mind (Wysa, Headspace Ebb) *or* does triage-with-a-human (Lyra, Counsel) — **nobody combines all five in one coherent, uncluttered product**, and splitting KOSHA into separate apps would throw away the one differentiator the research confirms is real (§7 of the market research: "it spans body and mind in one companion... most consumer AI coaches have the LLM without the gate; most gated products have no companion").

**How the five features stay in one app without overcrowding the UI:**

```
ONE APP — single nav, single data model, single escalation path

┌─ Home / Today ──────────────────────────────────────┐
│  one combined view: today's signals + a single       │
│  chat entry point into the Companion — not five tabs │
└──────────────────────────────────────────────────────┘
        │
        ├─ Feature 1: Body signals   → feeds the SAME escalation gate
        ├─ Feature 2: AI companion   → reads from the SAME data store
        ├─ Feature 3: Mind check-ins → feeds the SAME escalation gate
        ├─ Feature 4: Escalation gate (deterministic, modelled on NEWS2 —
        │             see market research §5) → the one decision-maker
        │             all four other features route through
        └─ Feature 5: Sharing        → one consent screen, not a
                      separate "sharing app"; gates what Feature 1–4
                      data a family member/clinician can see
```

The UI consolidation principle: **one home screen, one chat, one settings/consent screen.** Body signals and mind check-ins are inputs that feed the same timeline and the same escalation gate — they are not two separate product experiences. Sharing is a permission layer on top of that one data model, not a sixth screen bolted on. This directly answers the "will overcrowd / be hard to use" risk raised in the brief: complexity is hidden behind one unified flow, not exposed as five features a user has to learn separately.

**Two corrections pulled from the market research, applied to this decision:**
1. **Escalation severity tiers should be explicitly "modelled on NEWS2"** (Royal College of Physicians early-warning score — a real, published, hospital-grade rule set: 0–4 low risk, single parameter scoring 3 triggers urgent response, 5–6 is the key urgent threshold, 7+ is emergency), not just "rule-based." Say "modelled on," not "implements" — NEWS2 is designed for clinician-measured vitals, not consumer wearables.
2. **Be exact about what's real vs. simulated in the demo.** The market research's single biggest gap finding: "every monitoring competitor owns or integrates a real sensor; the AIthon build has none." Manually entered or simulated readings are fine for a hackathon — but the deck must say so plainly (same honest-disclosure discipline the original AlgoVerse KOSHA deck used for its own gaps), not imply a wearable integration that isn't built.
