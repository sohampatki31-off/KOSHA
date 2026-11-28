# KOSHA — Master Project Document

**A wellbeing settlement layer. Support bought in fragments, settled per use on Algorand.**

*Single source of truth for Team Slothdevs. Covers everything decided, everything being built, and everything planned after the hackathon.*

Last updated: 10 August 2026

---

## Contents

1. [Project identity card](#1-project-identity-card)
2. [What KOSHA is — and is not](#2-what-kosha-is--and-is-not)
3. [The problem, with evidence](#3-the-problem-with-evidence)
4. [Why x402 is essential](#4-why-x402-is-essential-the-critical-test)
5. [The product](#5-the-product)
6. [Agent architecture](#6-agent-architecture)
7. [Safety architecture](#7-safety-architecture)
8. [Privacy architecture](#8-privacy-architecture)
9. [x402 technical reference](#9-x402-technical-reference-verified)
10. [System architecture](#10-system-architecture)
11. [Business model and unit economics](#11-business-model-and-unit-economics)
12. [Competitive landscape](#12-competitive-landscape)
13. [Security and governance](#13-security-and-governance)
14. [Build plan — now through Phase 5](#14-build-plan--now-through-phase-5)
15. [Demo script](#15-demo-script)
16. [Risks](#16-risks)
17. [Decisions log](#17-decisions-log)
18. [Judge Q&A preparation](#18-judge-qa-preparation)
19. [Deck inventory](#19-deck-inventory)
20. [Open items](#20-open-items)

---

## 1. Project identity card

| | |
|---|---|
| **Project** | KOSHA |
| **Name meaning** | कोश — in yogic philosophy, the *pancha kosha* are the five layered sheaths of the self. In ordinary Sanskrit/Hindi, a treasury or fund. A product that routes a wellbeing **treasury** across **layers of need** earns both meanings. |
| **Team** | Slothdevs |
| **Members** | Vedashree Bhanage (Team Lead) · Shreyas Yeole · Harshawardhan Salunkhe · Soham Patki |
| **Institution** | Vishwakarma Institute of Technology, Pune |
| **Event** | AlgoVerse 2026 · Agentic Payments (x402) on Algorand · Algorand Blockchain Club, CSBS Dept., BV(DU)COE Pune |
| **Declared track** | **PS0401 — Pay-Per-Use AI Services Marketplace.** This is the *only* problem statement to name anywhere. Judges confirmed other tracks disqualify. |
| **Finals** | 12 August 2026 · 5-min demo + 3-min Q&A · ~2.5 hrs on-site coding |
| **Judging criteria** | Technical Implementation · Innovation · Real-World Impact · Completeness & Functionality · Presentation Quality · x402 Theme Alignment |
| **Submitted deck** | `Slothdevs_PS0401.pptx` / `.pdf` — 10 slides, speaker notes on all |

### Team split

| Person | Owns |
|---|---|
| A | Resource server + facilitator wiring. **Prove one paid endpoint end-to-end first — this is the go/no-go gate.** |
| B | Second and third paid service integrations |
| C | HR dashboard — k-anonymised aggregation, ledger, charts |
| D | LocalNet setup, demo client/agent script, safety classifier, deck and rehearsal |

---

## 2. What KOSHA is — and is not

**Is:** an orchestration and settlement layer. An employee- or student-side AI companion understands a need, discovers candidate wellbeing services from a live registry, evaluates them against a deterministic spending policy, pays per call over x402 on Algorand, and delivers the result — while giving the employer or institution aggregate ROI visibility that cannot resolve to any individual.

**Is not:**

- ❌ An AI therapist. KOSHA never diagnoses, never treats, never claims clinical authority.
- ❌ A replacement for licensed professionals or emergency services.
- ❌ A crypto product the customer touches. Employers pay INR through normal rails.
- ❌ A generic marketplace with a payment button bolted on.

The distinction is not cosmetic — it is the legal moat. See §17, Decision 4.

---

## 3. The problem, with evidence

**One sentence:** *the unit economics of corporate wellbeing force employers to buy bundles when people need fragments, and the fragment market cannot exist because no payment rail can profitably settle a ₹9 transaction across 500 independent providers.*

### Evidence

| Fact | Source |
|---|---|
| Traditional EAP utilisation 3–8%, median ~5%, flat for a decade | Industry-wide; National Business Group on Health median ~5.5% |
| ~40% of employees cite fear of confidentiality breach as why they never use it | ComPsych survey data |
| 61% of US workers had EAP access in 2024 | US Bureau of Labor Statistics |
| **59% of Indian employees report burnout symptoms — highest in the world**, vs ~20% global average | McKinsey Health Institute, 2023 |
| 72% of Indian employees report burnout in their current role, up from 58% in 2022 — steepest rise in any major economy | Indeed India, 2025 |
| Only ~1 in 10 Indian corporate employees have access to professional care | Mpower survey, 3,000 employees |
| Only 13% of employees say corporate wellness programs meaningfully reduce burnout | 2026 aggregate |
| 61% of Indian BFSI employees score high-stress on PSS-10, vs 48% across sectors | FICCI financial sector wellness report, 2024 |
| Mental wellness usage across corporate India up 44% since 2023 | ekincare, *From Silence to Signal*, 2026 |
| India corporate wellness market: $2.60B (2025) → $4.07B (2034) | IMARC |
| Corporate mental health = up to **$350B/year** economic opportunity in India | Live Laugh Love Foundation |

### The four failures underneath

1. **Bundled per-seat pricing decoupled from consumption.** 1,000 seats bought, 50 used. The other 950 include people who needed *something* — just not the one thing in the bundle.
2. **One vendor cannot cover a heterogeneous need surface.** A Marathi sleep module at 11pm, four sessions with someone who understands BFSI regulatory-cycle stress, a 90-second grounding exercise twice. No single EAP contract holds all three; procurement overhead means it never will.
3. **The identification pipeline is empty.** Supply exists; the moment of need and the moment of discovery never coincide. Nobody browses a benefits portal at 11pm.
4. **Confidentiality fear is rational.** Employer pays the vendor and receives utilisation reports, so employees correctly infer visibility. 40% act on that inference.

---

## 4. Why x402 is essential (the critical test)

The test that matters: **delete x402, substitute the best conventional alternative, and see what breaks.** We ran it before designing, and it killed the obvious version.

### The version that FAILS

> "Employee's agent autonomously spends their wellness budget on therapy via x402."

Substitute a policy-controlled Visa card. Almost nothing gets worse. Benepass already runs card-first lifestyle spending accounts with real-time policy enforcement across 400,000+ employees in 90+ countries (customers include EY, Okta, Workday, OpenAI). Forma, Compt, Fringe, Joon occupy the same space. Therapy sessions cost ₹1,000–₹4,000 — card economics work fine. Licensed therapists have merchant accounts. **Rejected.**

### The version that PASSES

**(a) The sub-rupee layer cannot exist on card rails.**
Stripe's per-transaction fee is $0.30. The average AI-agent payment in 2026 is $0.31. *The fee equals the transaction.* x402's average sits in the $0.20–0.30 band it was built for. A ₹9 wellbeing call costs roughly three times its own value to process on cards; a student's ₹7.50 module, three and a half times. No volume discount fixes a fee larger than the sale. **This economy does not exist today because it cannot be settled — not because nobody wants it.**

**(b) Long-tail provider onboarding is the real bottleneck.**
Card LSAs enforce policy through Merchant Category Codes — a four-digit guess about what a business sells. Documented consequences from incumbent customer reviews: declines from inaccurate MCC classification, category confusion requiring audits, limited merchant lists, compliance edge cases landing in HR's inbox, and prefunding that ties up budget.

Under x402 + Bazaar discovery, a provider publishes an endpoint with machine-readable price and capability metadata and is instantly reachable — no contract, no API key, no account creation, no merchant onboarding. The policy engine evaluates *the actual service*, described in structured metadata, rather than guessing from a merchant category.

**(c) Prefunding disappears.** Capital is committed at the moment of use, not at the start of the plan year.

### Comparison table

| Requirement | Traditional rails | x402 | Verdict |
|---|---|---|---|
| Sub-₹50 micropayment | Impossible — fee ≥ transaction | Native | **x402 decisively** |
| Many counterparties, no contracts | Merchant onboarding each | Publish endpoint | **x402 decisively** |
| Machine-readable price + capability | Absent; MCC is a proxy | Native in the 402 | **x402 decisively** |
| Autonomous agent-initiated payment | Emerging (Stripe Issuing for Agents, Mastercard Agent Pay) | Native | **x402, narrowing** |
| Programmatic service discovery | Absent | Bazaar `/discovery/resources` | **x402, but immature** |
| Automated settlement + audit record | Monthly reconciliation chore | Per-call, on-chain receipt | **x402** |
| Removing subscription dependence | Stripe metered billing does this | Also does this | **Tie** |
| Paying a human ₹2,500 for a session | Works well | Adds VDA tax + off-ramp friction in India | **Traditional** |
| Manual checkout for a high-value decision | Appropriate — a human *should* pause | Removing the human is a bug | **Traditional** |
| Corporate finance acceptance | Frictionless | Crypto on the balance sheet raises questions | **Traditional** |
| Regulatory clarity in India | Clear | VDA regime, FEMA exposure | **Traditional decisively** |

### The honest conclusion

> x402 is essential to the **machine-to-machine micro-service economy** and the **long-tail provider layer**. It is *not* the right rail for high-value human transactions.

KOSHA is a deliberate hybrid: **x402 governs the agent economy underneath; conventional rails settle human professional services on top.** Saying this out loud signals engineering judgment rather than crypto maximalism, and it is the answer to the first hard question any judge will ask.

---

## 5. The product

Three surfaces:

1. **Employee / student PWA** — a private companion. Conversational, explicitly not a therapist. Understands need and routes.
2. **HR / institution console** — budget policy, provider governance, k-anonymised outcome analytics. *Architecturally incapable* of surfacing an individual.
3. **Provider console** — any wellbeing service, from a solo Marathi-speaking counsellor to a global CBT content library, publishes endpoints with prices and gets discovered and paid.

### Two tenants, one rail

| | **WORKFORCE** | **CAMPUS** |
|---|---|---|
| Buyer | Employer | University / institution |
| Price | ₹80 / employee / month | ₹35 / student / month |
| Budget | ~₹500 / person / month | ~₹60 / person / month |
| Per-txn cap | ₹500 | ₹15 |
| Policy profile | Standard tiers | Free-tier-first, price-band filtered |
| Age | 18+ | **18+ only** — see Decision 6 |

Same providers, same settlement, same code. A campus tenant is a policy profile, not a second product.

**Why students strengthen rather than dilute the thesis:** the lower the budget per head, the more impossible card rails become. A ₹60/month student budget across ~8 transactions averages ₹7.50 each — where a ~₹26 card floor is three and a half times the purchase. Students are the sharpest proof of the core argument.

**The continuity story no incumbent can tell:** EAPs begin at employment; campus counselling ends at graduation. Placement season into first job is exactly when burnout spikes — and the one moment every existing product drops the person.

---

## 6. Agent architecture

Four agents plus two non-agent services. The trims below are deliberate; the reasoning matters more than the trim.

### Kept as agents

**1. Companion Agent (employee-side, private).** Holds preferences, history, goals, language, schedule, consent state. Runs in the isolated employee data plane. Forms a *need hypothesis*, never a diagnosis. Discloses it is an AI at first contact and at intervals — now a statutory requirement in California, Texas, Utah and a growing list.

**2. Discovery & Routing Agent.** Queries the registry (Bazaar `/discovery/resources` plus KOSHA's curated index), filters on price, language, modality, credential status, employer approval, employee preference. Returns a ranked shortlist. Multi-objective ranking across price/quality/credential/language is the real engineering here.

**3. Provider Agents (supply side, many).** Each service exposes x402-gated endpoints with machine-readable pricing. Sellers, not orchestrators.

**4. Outcome & Follow-up Agent.** Checks back after a service is consumed, captures a lightweight outcome signal, feeds the ranking model. This is what turns a marketplace into a compounding system — and the only credible source of the ROI data HR is actually buying.

### Removed, and why

**❌ "Corporate Wellness Agent" → replaced by a deterministic Policy Engine.**
The most important architectural decision in the project. **Never let an LLM decide whether spending is authorised.** Industry guidance on agent payment guardrails is unambiguous: policy enforcement belongs at the signing layer, before any private key is used, evaluating the transaction itself rather than what the agent reported. Application-level checks can be bypassed by a bug or by prompt injection that changes the agent's behaviour first. The agent *proposes*; the policy engine *disposes*. Non-negotiable.

**❌ "Assessment Agent" / "Content Agent" as orchestration agents.** These are supply-side provider agents. Promoting them inflates the diagram without adding capability.

**❌ "Escalation/Safety Agent" as an agent.** Safety must not be probabilistic. See §7.

---

## 7. Safety architecture

### Rule 1 — The crisis path is never behind a 402. Ever.

Absolute architectural invariant. When the safety classifier fires, the entire payment subsystem is bypassed: no discovery, no pricing, no policy evaluation, no settlement. The person gets an immediate free route to a human — the institution's designated crisis contact, the provider network's on-call clinician, and region-appropriate emergency resources (India: Tele-MANAS **14416**, KIRAN **1800-599-0019**).

Putting a payment wall, budget check, or "monthly limit exhausted" message in front of a person in crisis would be catastrophic, and any system that *could* do it is negligently designed. **Implement as a hard branch before the payment layer is consulted, not as a rule inside it.**

### Rule 2 — KOSHA never diagnoses, treats, or claims clinical authority.

The Companion Agent forms need hypotheses ("this pattern suggests sleep disruption and workload stress") and routes. It does not name disorders, does not administer diagnostic instruments as diagnosis, and does not represent itself as a mental health professional. Structured screening, where used, is delivered by credentialed provider services, clearly labelled as screening not diagnosis, with results going to the person and their chosen professional — never the employer.

### Rule 3 — Human-in-the-loop scales with stakes, not with cost.

| Tier | Trigger | Autonomy |
|---|---|---|
| 0 | Content, exercises, micro-services under ₹50 | Fully autonomous within budget |
| 1 | Structured screening, guided programs ₹50–500 | Autonomous; person notified, can veto |
| 2 | Booking a licensed human professional | **Explicit confirmation required.** Agent prepares; person decides |
| 3 | Any safety-classifier trigger | **All autonomy suspended.** Free human route immediately |

Tier 2 requires confirmation even though it is the most commercially valuable transaction. Deciding to see a counsellor is a moment a person should own. Automating it away would be a product failure disguised as convenience.

### Regulatory context (why this positioning is durable)

In 2026, five US states enacted AI-therapy restrictions — **Colorado** (effective 12 Aug 2026), **Maine** (29 Jul), **Rhode Island**, **Tennessee** (1 Jul), **Vermont** (17 Jun) — joining **Illinois** and **Nevada** from 2025. Most rely on professional-licensing authority. Tennessee bars AI from representing itself as a qualified mental health professional; Vermont bars AI from independently delivering mental health services. In Q1 2026, 36 states introduced 70+ chatbot bills. Pennsylvania used a pre-internet licensing statute to accuse a chatbot of practising medicine.

**Every startup building "an AI therapist" is walking into a wall. A system whose AI never treats, and instead discovers, routes to, coordinates and pays licensed humans, is on the correct side of all of it.**

---

## 8. Privacy architecture

### The on-chain trap most x402 designs miss

**Blockchain settlement records are public and permanent.** If employee wallet `ABC…` pays provider `GriefSupport Services` ₹300 on a public ledger, you have permanently published that a pseudonymous identity bought grief support on a date. Correlate a few such transactions with any leaked identity mapping and you have created exactly the disaster this product exists to prevent — worse than a database breach, because a breach can be contained and a chain cannot.

**Three-layer mitigation:**

1. **Settlement pooling.** Employees hold no wallets and never transact on-chain. KOSHA's settlement service is the on-chain counterparty. Public record shows `KOSHA → Provider X, ₹300` — a B2B payment revealing nothing about any individual. Internal attribution lives in the encrypted off-chain ledger.
2. **Hash-only audit notes.** The transaction `note` field carries a salted hash of the transaction record — never PII, never service semantics, never a provider category. Proves integrity; reveals nothing without the off-chain record.
3. **Provider-side aggregation.** Where a provider's identity is itself sensitive (crisis service, addiction program), settlement routes through a category-level pooled address.

### The employer/employee boundary

| Person sees | Institution sees | Institution can **never** see |
|---|---|---|
| Full conversation history | Aggregate utilisation % | Any conversation content |
| Personal recommendations | Budget consumption trends | Individual assessment results |
| Their own screening results | Department metrics **only where n ≥ 25** | Which services a named person used |
| Their own spend and remaining budget | Anonymised category demand | Whether a named person used KOSHA at all |
| Full data export and deletion | Program ROI: utilisation vs spend vs outcome | Any re-identifiable record |

**Enforced by:**

- **Physically separate data planes.** The HR console's service account has *no read path* to the individual store — no network route, no credential. Architectural, not policy.
- **k-anonymity with suppression.** Metrics emit only at cohort ≥ 25; below threshold return *suppressed*, not zero (zero leaks information). Laplace noise on small-cohort trend lines defeats differencing across reporting periods.
- **Consent as a first-class object.** Every data flow gated on a versioned, revocable consent record; revocation is retroactive for future aggregation.
- **Commercial enforcement.** Re-identification attempts are termination-with-cause. The strongest privacy guarantee is one the customer has a financial reason to respect.

**Why the employer accepts this:** they are buying *utilisation and outcomes*, which they have never had. Today they get a quarterly PDF reporting 5% engagement with no benchmark. Aggregate honesty is a better product than individual surveillance — and it is the only version employees will use, which is the only version that generates data at all.

---

## 9. x402 technical reference (verified)

### Protocol state, August 2026

- **x402 V2** shipped Dec 2025: wallet-based identity (session tokens), CAIP-2 network identifiers, **dynamic payment recipients** (multi-party splits), **Bazaar service discovery**, gasless Permit2 approvals, modular SDK.
- **x402 Foundation** operationally launched under the Linux Foundation, ~40 members, vendor-neutral governance.
- Scale as of April 2026: 165M+ transactions, ~69,000 active agents, ~$50M cumulative volume, average transaction $0.20–0.30.
- Stripe shipped x402 support 10 Feb 2026 as "Machine Payments" (USDC on Base).
- Coinbase + Google: x402 as the first stablecoin facilitator on Google's Agent Payments Protocol.
- **Bazaar maturity:** its own docs describe it as closer to "Yahoo search" than Google. Functional but evolving — treat as *currently possible, immature*.

### Package names — critical correction

The official brief says `@x402/hono` and `@x402/avm`. **These do not exist on npm.** The real published packages are scoped `@x402-avm/*`:

```
@x402-avm/hono      @x402-avm/core     @x402-avm/avm
@x402-avm/axios     @x402-avm/express  @x402-avm/next
@x402-avm/paywall   @x402-avm/fetch
```

Python is also supported: `pip install "x402-avm[fastapi,avm]"` — **import name is `x402`, not `x402_avm`.** Flask supported too.

Breaking change: v2 → v2.6+ dropped `algosdk` as a direct dependency; packages now use `@algorandfoundation/algokit-utils@10.0.0-alpha.39` internally.

### Constants

| Constant | Value |
|---|---|
| Facilitator | `https://facilitator.goplausible.xyz` (v2.0.0, supports EVM/SVM/AVM) |
| `ALGORAND_TESTNET_CAIP2` | `algorand:SGO1GKSzyE7IEPItTxCByw9x8FmnrCDexi9/cOUJOiI=` |
| `ALGORAND_MAINNET_CAIP2` | `algorand:wGHE2Pwdvd7S12BL5FaOP20EGYesN73ktiC1qzkkit8=` |
| `USDC_TESTNET_ASA_ID` | **10458941** |
| `USDC_MAINNET_ASA_ID` | **31566704** |
| Scheme | `exact` (currently the only scheme) |
| USDC decimals | 6 (so `10000` = $0.01) |

Facilitator endpoints: `POST /verify`, `POST /settle`, `GET /supported`, `GET /health`, `GET /discovery/resources`, `/discovery/merchants`, `/discovery/facilitators`, `/discovery/paymentmethods`, `/discovery/all`, `/docs`, `/mcp`

### The loop

```
Client requests → server responds 402 with price →
client signs and pays → facilitator verifies →
server retries and returns result + transaction ID as receipt
```

**Middleware is a bouncer at a door.** It intercepts before the route handler; the handler itself has zero payment logic.

1. Does this route require payment? (looked up in `routes` config)
2. Does the request carry a payment? No → 402 with price + requirements. Yes → forward to facilitator `/verify`.
3. Valid and unspent? No → 402 with error. Yes → run the real handler, then `/settle` to broadcast on-chain.
4. Attach the transaction ID as a receipt header.

**Verify and settle are separate on purpose.** Verify is cheap and fast (signature + amount, no chain write). Settle is the real broadcast. The split lets the server reject bad payments instantly without paying gas, and only pay the commit cost once it has decided to serve.

The resource server holds **no private key** — only its receiving address and the facilitator URL.

### Minimal resource server

```javascript
import { Hono } from "hono";
import { paymentMiddlewareFromConfig } from "@x402-avm/hono";
import { HTTPFacilitatorClient } from "@x402-avm/core/server";
import { ALGORAND_TESTNET_CAIP2 } from "@x402-avm/avm";

const app = new Hono();

const routes = {
  "GET /api/analyze": {
    accepts: {
      scheme: "exact",
      network: ALGORAND_TESTNET_CAIP2,
      payTo: "PROVIDER_ALGORAND_ADDRESS_58_CHARS",
      price: "$0.11",
    },
    description: "Wellbeing pattern analysis",
  },
};

const facilitatorClient = new HTTPFacilitatorClient({
  url: "https://facilitator.goplausible.xyz",
});
app.use(paymentMiddlewareFromConfig(routes, facilitatorClient));

app.get("/api/analyze", (c) => c.json({ /* result */ }));
```

### Dev environment

- `algokit init` scaffolds the project; `algokit doctor` checks Docker/Node before you start.
- **LocalNet** — Docker-based private Algorand network. No faucet queue, works offline, includes KMD for pre-funded test accounts. Dev loop: `algokit localnet start` → build and test free and fast → swap the `ALGOD_SERVER` env var to testnet only to demo. Nothing else changes.
- `simulateTransactions` dry-runs a transaction group before broadcast — same "verify cheap before you commit" philosophy as the verify/settle split.
- Chain of command: `your code → x402-avm signer → AlgoKit Utils → algod REST API → LocalNet (dev) / TestNet (demo)`

---

## 10. System architecture

```
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│ Employee/Student│ │ HR / Institution│ │ Provider Console│
│ PWA · React+Vite│ │ Console         │ │                 │
└────────┬────────┘ └────────┬────────┘ └────────┬────────┘
         │                   │                   │
    ┌────▼───────────────────▼───────────────────▼────┐
    │  API Gateway — authn, rate limiting, tenancy    │
    └────┬───────────────────┬───────────────────┬────┘
         │                   │                   │
╔════════▼═══════╗  ╔════════▼════════╗ ╔════════▼═══════╗
║ EMPLOYEE PLANE ║  ║ AGGREGATION     ║ ║ PROVIDER PLANE ║
║ (isolated)     ║  ║ SERVICE         ║ ║                ║
║ Companion Agent║  ║ k≥25 threshold  ║ ║ registry,      ║
║ encrypted store║  ║ + Laplace noise ║ ║ credentialing, ║
║ consent ledger ║  ║ suppress-on-low ║ ║ payout, SLA    ║
║                ║  ║ NO READ PATH ───╫─╫──✗ to employee ║
╚════════╤═══════╝  ╚═════════════════╝ ╚════════╤═══════╝
         │                                       │
    ┌────▼───────────────────────────────────────▼────┐
    │        ORCHESTRATION LAYER                      │
    │  ┌──────────────┐  ┌────────────────────────┐   │
    │  │ SAFETY       │  │ Discovery & Routing    │   │
    │  │ CLASSIFIER   │  │  → /discovery/resources│   │
    │  │ deterministic│  │  → multi-objective rank│   │
    │  │ runs FIRST   │  └───────────┬────────────┘   │
    │  │ ON TRIGGER:  │              ▼                │
    │  │ BYPASS ALL   │  ┌────────────────────────┐   │
    │  │ PAYMENT ───────▶│ POLICY ENGINE          │   │
    │  │ FREE HUMAN   │  │ DETERMINISTIC — no LLM │   │
    │  │ ROUTE        │  │ cap│budget│allowlist   │   │
    │  └──────────────┘  │ velocity│tier gates    │   │
    │                    │ evaluates the TXN,     │   │
    │                    │ not the agent's claim  │   │
    │                    └───────────┬────────────┘   │
    └────────────────────────────────┼────────────────┘
                                     ▼
    ┌────────────────────────────────────────────────┐
    │  x402 SETTLEMENT LAYER                         │
    │  @x402-avm/hono · @x402-avm/core               │
    │  Settlement service holds keys — agents do not │
    │  Facilitator: facilitator.goplausible.xyz      │
    │    /verify (cheap) → /settle (on-chain)        │
    │  Atomic groups for multi-provider chains       │
    └─────────────────────┬──────────────────────────┘
                          ▼
    ┌────────────────────────────────────────────────┐
    │  Algorand · USDC ASA 10458941 · hash-only notes│
    │  Indexer poller → tamper-evident audit trail   │
    │  POOLED settlement — no individual on-chain    │
    └────────────────────────────────────────────────┘
```

### Stack, justified

| Component | Choice | Why |
|---|---|---|
| Resource servers | Hono + `@x402-avm/hono` | Only mature x402 middleware for AVM |
| AI services | Python + FastAPI, `x402-avm[fastapi,avm]` | Python for ML; x402 support is not TS-only |
| Policy engine | Plain TypeScript, no LLM | Deterministic by requirement, not preference |
| Facilitator | GoPlausible | Real, live, supports AVM + Bazaar discovery |
| Chain | Algorand TestNet → MainNet | Sub-cent finality; atomic transfers native |
| Dev loop | AlgoKit LocalNet | Free, offline, no faucet queue |
| Aggregation | Separate service, own credentials | Isolation must be architectural |
| Audit | Txn `note` field, not Box Storage | No smart contract needed; realistic to ship |
| Frontend | React + Vite | Fast, familiar, PWA-capable |

---

## 11. Business model and unit economics

### The pricing decision that matters most

**KOSHA does not take a percentage of wellbeing spend.**

If platform revenue scaled with how much distressed people consume, every ranking tweak and every nudge would carry a financial incentive to sell more services to someone in pain. That is an ethical landmine and — pragmatically — the first thing a serious HR buyer or healthcare-literate investor will probe.

**Flat per-employee-per-month SaaS fee, plus a per-transaction infrastructure fee capped in absolute terms.** Revenue is essentially flat with respect to individual consumption. We profit from coverage and retention, not distress.

### Illustrative model — 1,000-employee Indian mid-market IT company

**All figures are labelled assumptions, not projections.**

| Assumption | Value | Basis |
|---|---|---|
| Employer wellbeing budget | ₹500/employee/month | Mid-market Indian benchmark, *estimate* |
| Utilisation under KOSHA | 35% MAU | vs 5% EAP baseline. **Most load-bearing assumption in the model** |
| Avg transactions per active employee/month | 14 | ~11 micro (<₹50) + 3 mid-tier |
| Avg transaction value | ₹38 | Weighted |
| Human professional sessions/month | 22 (2.2% of headcount) | Conventional rails, not x402 |

```
Budget pool authorised              ₹500,000
Actually consumed                   ₹186,200
  → to providers                    ₹186,200
Unspent / returned                  ₹313,800   ← employer's realised saving

KOSHA REVENUE
  SaaS @ ₹80/employee/month          ₹80,000
  Infra fee 2% capped ₹20/txn         ₹3,724
  ───────────────────────────────────────────
  Monthly revenue                    ₹83,724
  ACV                             ₹1,004,688   (~$12,000)

KOSHA COSTS
  AI inference (~₹14/emp/mo)         ₹14,000
  Infra, hosting, indexer             ₹9,000
  x402 settlement (Algorand)             ₹180   ← effectively free
  Provider ops, credentialing        ₹11,000
  Clinical oversight (fractional)    ₹18,000   ← non-negotiable
  ───────────────────────────────────────────
  Total COGS                         ₹52,180
  Gross margin                          37.7%
```

**37.7% is uncomfortable and should not be dressed up.** Clinical oversight and provider credentialing are real costs that don't amortise as fast as pure software. Two things fix it:

- **10,000 employees** → gross margin ~**68%**, ACV ~₹10M (~$120K)
- **50,000 seats across multiple logos** → ~**74%** (credentialing becomes a shared asset)

**Consequence:** negative operating leverage below ~3,000 seats, strong leverage above ~10,000. **Do not sell to small companies.** First customer is a 2,000–10,000-person Indian IT/BFSI employer.

**CAC and payback (estimates):** ₹250,000–400,000 per logo via founder-led sales. At ₹1M ACV/1,000 seats, payback 3–5 months; at 5,000 seats, under a month. LTV/CAC comfortably >3× at 3-year retention. The constraint is **sales cycle** — HR benefits procurement runs 4–9 months, annual-cycle-locked.

### Revenue model verdict

| Model | Verdict |
|---|---|
| **SaaS PEPM** | ✅ **Primary** — predictable, aligned, matches HR budgeting |
| **Capped transaction infra fee** | ✅ **Secondary** — covers marginal cost, capped so it can't become a distress tax |
| **Enterprise tier** (SSO, analytics, compliance, integrations) | ✅ **Expansion** — standard, high margin |
| % of GMV | ❌ **Reject** — ethically compromised, commercially fragile |
| Provider pays for demand access | ⚠️ **Later, carefully** — ranking-bias risk; if ever, flat listing fee that cannot influence ranking |
| Consumer subscription | ❌ **Not now** — different CAC, different product, splits focus |

### India regulatory constraint

USDC/USDT are Virtual Digital Assets under Section 2(47A): flat 30% tax on transfer gains plus surcharge and 4% cess, 1% TDS under 194S, no loss offset, Schedule VDA reporting. Stablecoins remain unregulated *as a payment instrument*; the RBI told a Parliamentary Standing Committee on 2 July that VDAs "should not be legalised." In June 2026 the Enforcement Directorate searched five Bengaluru crypto-payment firms under FEMA over ~₹2,500 crore routed abroad via stablecoin transfers without RBI authorisation.

**The pattern matters: the liability was the unregulated off-ramp, not the stablecoin.**

**Design constraint — no Indian corporate customer, employee, or domestic provider ever holds or transfers a VDA:**

- Employer pays KOSHA in **INR through normal rails** (NEFT/RTGS against a GST invoice). Ordinary B2B SaaS. No VDA event.
- Employees never hold wallets. No VDA event, no 194S TDS, no Schedule VDA obligation.
- **Domestic providers paid in INR** from KOSHA's rupee account. No VDA event.
- The x402/USDC layer handles **cross-border settlement to international AI-service providers** and the internal machine-to-machine economy — routed through an FIU-IND-registered, RBI-authorised-dealer off-ramp with purpose codes, eFIRA and EDPMS closure attached.
- Where compliance overhead exceeds value at low volume, run the domestic micro-service layer on **internal ledger credits with x402 semantics**, settling to chain in periodic batches.

Honest read: real friction, costs a compliance hire, and a legitimate reason a KOSHA-like company might launch in Singapore/UAE/US first.

---

## 12. Competitive landscape

| Category | Examples | Do well | Don't solve | Our edge |
|---|---|---|---|---|
| Traditional EAP | ComPsych, Optum, 1to1help, Workplace Options | Clinical depth, crisis protocols, employer trust | 3–8% utilisation. Bundled per-seat. One vendor, one need-shape. Confidentiality fear unaddressed | Consumption-settled; long provider tail; privacy architectural not promised |
| LSA / benefits platforms | Benepass, Forma, Compt, Fringe | Policy enforcement at scale, 90+ countries, mature admin | MCC policy is coarse — declines, category confusion, audits. Prefunding locks capital. No sub-dollar layer. No discovery. Not mental-health-specific | Per-endpoint metadata beats 4-digit merchant guessing; sub-dollar layer impossible for them on card rails |
| Therapy marketplaces | BetterHelp, Amaha, YourDOST | Supply liquidity, consumer brand | Consumer-priced, not employer-integrated. No micro-layer. No aggregate ROI | We route *to* them — partners, not just competitors |
| Wellness apps | Calm, Headspace, Meditopia, Wysa | Content quality, engagement design | Per-seat licensing regardless of use; single-vendor bundle | We make them a *provider*, sellable per-use — expanding their market |
| AI mental-health assistants | Woebot-class, Therabot-class | Scale, 24/7, zero marginal cost | **Being legislated out of existence** — 7 US states and counting | We never treat. We route and pay. Legally durable |
| Employee engagement | Culture Amp, Officevibe | Survey infrastructure, HR relationships | Measure sentiment, don't deliver help | We close the loop from signal to service to outcome |

### The flywheel

```
More employers → more people → more, more-varied demand
      ↑                                      ↓
More employers ← better ROI evidence ← more providers join
      ↑                                      ↓
Better outcomes ← better routing ← richer outcome data
                    ↑                        ↓
             outcome-weighted ranking ← more service variety
```

**The compounding asset is not the provider list (copyable) or the agent (copyable). It is the outcome-weighted routing model** — knowing that for a 26-year-old Pune SaaS employee with three weeks of sleep disruption, *this specific ₹18 protocol* outperforms *that ₹140 program*. That needs longitudinal outcome data at cohort scale, which needs deployment, which is a time-based moat.

---

## 13. Security and governance

| Threat | Control |
|---|---|
| Rogue/compromised agent overspending | Policy engine at the signing layer. Agent proposes, never signs. Per-txn cap, daily velocity cap, monthly budget, tier gates |
| Prompt injection via user input or provider response | Policy engine evaluates the transaction object, not agent narrative. Provider responses parsed as data, never executed as instruction. Injection can change what is *asked for*; not what is *permitted* |
| Malicious provider (charges, doesn't deliver) | Reputation-weighted settlement holdback; SLA scoring feeds ranking; automatic re-route at KOSHA's cost; delisting on repeated failure |
| Fake credentials | Manual RCI/licence verification at onboarding for all Tier-2 human providers. **Not automatable, not a corner to cut** |
| Employer attempting re-identification | No read path exists. k≥25 with suppression. Noise defeats period-differencing. Contractual termination-for-cause |
| On-chain correlation attack | Pooled settlement, hash-only notes, category-level pooling for sensitive providers |
| Runaway spend from a bug | Global daily circuit breaker; **kill switch** halting settlement while leaving the free crisis path fully operational |
| Key compromise | Settlement keys in HSM/KMS, never in agent runtime; short-lived session keys with automatic expiry |
| Data breach | Employee plane encrypted at rest with per-tenant keys; no PII on-chain, ever |

**The kill switch stops payments, never safety.** A financial emergency must never become a clinical one.

---

## 14. Build plan — now through Phase 5

### PHASE 0 — Hackathon (by 12 August 2026)

**Sequencing:** LocalNet first for free/fast iteration → integrate → move to TestNet → full rehearsal + backup demo recording.

**Hard gate:** *one paid endpoint working end-to-end before anything else is built.* If the facilitator handshake isn't working by midday on the 11th, nothing downstream matters.

**Shipping — the deck commits to these 11:**

- [ ] Full x402 loop: 402 → sign → retry → settle
- [ ] Three paid wellbeing endpoints on Algorand TestNet
- [ ] Deterministic safety classifier + free bypass path
- [ ] Discovery agent reading machine-readable pricing
- [ ] Policy engine: per-txn cap, budget, allowlist, velocity
- [ ] Agent decline logic on over-cap purchases
- [ ] Pooled settlement — no individual wallet on-chain
- [ ] sha256 response hash anchored in txn note
- [ ] HR dashboard, k≥25 aggregates only
- [ ] Campus tenant profile with lower caps
- [ ] Employee ledger: spent, remaining, history

**Also required:**
- [ ] Screenshot of a settled transaction pasted into deck slide 6
- [ ] Backup demo video recorded the night of the 11th (**non-negotiable** — TestNet availability is not your friend on stage)
- [ ] Full rehearsal against the 5-minute clock

**On-site 2.5-hour window: budget zero for new features.** Integration, rehearsal, repair only.

---

### PHASE 1 — Post-hackathon hardening (Aug–Oct 2026)

Turning a demo into a system.

| Deliverable | Notes |
|---|---|
| **Atomic multi-provider chain** | Algorand atomic transfer groups — one txn group with a payment leg per provider. All settle or none do. Combined with x402 V2 dynamic payment recipients for native multi-party splits |
| **Provider self-onboarding console** | Publish endpoint → appear in discovery → get paid, in under 3 minutes with no human in the loop |
| **Indexer poller for audit read-back** | Reconstruct the full audit trail at scale; replay detection and spend-anomaly flags |
| **Real content catalogue** | Replace representative wrappers with licensed or originally-authored wellbeing content |
| **Outcome capture v1** | Lightweight post-service signal; the seed of the ranking model |
| **MainNet deployment** | Same code, one config change: `ALGOD_SERVER` + `USDC_MAINNET_ASA_ID` 31566704 + mainnet CAIP-2 |
| **Bazaar listing** | Register services so external agents can discover them |
| **Observability** | Structured logging, settlement failure alerting, facilitator health checks |
| **Test coverage** | Especially the policy engine — every cap, every decline path, every injection attempt |

---

### PHASE 2 — First pilot (Q4 2026 – Q1 2027)

One real employer. Measure before scaling.

| Deliverable | Notes |
|---|---|
| **Design partner: one 2,000–10,000-seat employer** | Indian IT or BFSI. Above the operating-leverage threshold |
| **RCI-verified counsellor network** | Manual credential verification. 20–40 professionals across 4–6 languages to start |
| **INR off-ramp** | FIU-IND-registered, RBI-authorised-dealer partner with purpose codes, eFIRA, EDPMS closure |
| **DPDP Act compliance programme** | Consent architecture, data-principal rights, breach notification, grievance officer |
| **Clinical advisory board** | 2–3 licensed practitioners reviewing routing logic and escalation thresholds |
| **Professional indemnity insurance** | "We're just infrastructure" is legally untested in a licensing-heavy domain |
| **Marathi and Hindi voice input** | Voice is the access mode for a large part of the addressable population |
| **Real utilisation measurement** | **The single most important number in the company.** Validate or kill the 35% assumption |
| **Outcome methodology** | Published, defensible, not vendor-marketing metrics |

**Success criterion for Phase 2:** measured utilisation above 20% and a defensible outcome delta. Below that, the model needs rework before any sales scaling.

---

### PHASE 3 — Two-sided marketplace (2027)

| Deliverable | Notes |
|---|---|
| **Provider network at scale** | 200+ live services across content, assessment, coaching, licensed practitioners |
| **Outcome-weighted ranking model** | The actual moat. Trained on longitudinal cohort data |
| **Campus tenant GA** | University pricing, institutional policy profiles, placement-season handoff |
| **HRIS integrations** | Darwinbox, Keka, Zoho People — eliminate onboarding friction |
| **Insurance claim-pack export** | Verified, timestamped engagement evidence for insurer partnerships |
| **Operator/CSC model** | One operator serving many people — the access pattern that works in Tier-2/3 India |
| **SOC 2 Type II / ISO 27001** | Table stakes for enterprise procurement above ~5,000 seats |
| **Multi-region deployment** | Data residency for international customers |

---

### PHASE 4 — Infrastructure play (2027–2028)

The strategic reframe: **sell the settlement layer itself.**

The Phase 2–3 path requires winning enterprise HR sales — 4–9 month cycles against incumbents with existing relationships. The lower-resistance wedge is the supply side: meditation apps, content libraries, assessment tools and coaching platforms are all trapped in per-seat licensing and would like to sell per-use to buyers they cannot currently reach.

| Deliverable | Notes |
|---|---|
| **Drop-in x402 monetisation SDK for wellbeing providers** | They keep their brand; we handle discovery, settlement, policy compatibility |
| **KOSHA as a facilitator-adjacent service** | Own the wellbeing category on the Bazaar |
| **Multi-chain settlement** | Base, Solana via CAIP-2 — the spec is chain-neutral by design |
| **Open policy-profile standard** | Let other buyers (insurers, governments, NGOs) define spending profiles against our registry |
| **Third-party agent access** | Any x402 agent, not just ours, can buy from the wellbeing registry |

**Why this matters:** it builds supply and the outcome dataset *before* you need an enterprise logo. Then the enterprise pitch stops being "trust our vision" and becomes "here are 200 providers, live pricing, and outcome data."

---

### PHASE 5 — Category (2028+)

- International expansion, starting where stablecoin settlement is regulatorily clean (Singapore, UAE, US)
- Insurer integration — verified engagement evidence priced per claim, not per seat
- Government and public-health deployment (state wellbeing programmes, university systems)
- Published clinical evidence on routing efficacy — the thing that separates a real health product from a wellness app
- Category definition: *wellbeing spend infrastructure* as a recognised layer, the way payroll infrastructure became one

---

## 15. Demo script (4 minutes)

**0:00–0:30 — The framing number**
> "Indian employees have the highest burnout rate in the world — 59%, against a global average of 20%. Companies are spending on it. And employee assistance programs run at 5% utilisation. Not because the help doesn't exist. Because the money is committed in the wrong shape: one vendor, one bundle, paid per seat, whether anyone uses it or not."

**0:30–1:15 — The loop, live**
Priya's message at 11:40pm. Side panel visible throughout:
```
SAFETY CLASSIFIER ......... no trigger → continue
DISCOVERY ................. 7 services found
POLICY ENGINE ............. cap ✓ budget ✓ allowlist ✓ → AUTHORISED
```
Then the raw HTTP:
```
GET /analyze
← 402 Payment Required  { price: "$0.11", ... }
→ retry with X-PAYMENT header
← 200 OK   X-Payment-Response: {txn_id}
```
Marathi sleep protocol delivered. ₹23. Four seconds.

**1:15–2:00 — Onboard a provider live**
Teammate publishes a brand-new service endpoint from a laptop on stage. Refresh discovery. It appears and is purchasable within seconds.
> "That's the part card rails cannot do. Adding that provider to a Benepass-style program is a procurement cycle. Here it was fifteen seconds."

**2:00–2:40 — The atomic chain**
Burnout-plan request, four providers, one transaction group. **Deliberately fail the third.** All four legs roll back together. Open the explorer, show it's real.

**2:40–3:20 — Privacy and safety**
Open the HR dashboard, show aggregate demand, then try to look up Priya — structurally impossible, below k-threshold returns suppressed.
> "The employer paid for this. The employer still cannot see her. That's not a policy promise, it's the architecture."

Trip the safety classifier. Every payment path goes dark; free human route opens.
> "No budget check. No 402. No paywall. Ever."

**3:20–4:00 — Close on economics**
> "Every AI-therapy startup is being legislated out of existence — five more US states this year, one effective today. We never treat anyone. Our AI finds help, coordinates it, and pays for it — including paying licensed humans through normal rails, because a ₹1,800 session doesn't need a blockchain. What needs x402 is the ₹9 transaction. Stripe charges thirty cents. The average agent payment is thirty-one cents. There is an entire economy of sub-rupee wellbeing services that cannot exist on card rails at any volume. That's the market we're building the settlement layer for."

---

## 16. Risks

**1. The 35% utilisation assumption is doing enormous work.** The entire model rests on it, and the 5% baseline has been flat for years across many vendors who all promised to fix it. Some of that 5% is stigma, not friction — and stigma does not care about settlement fees. At 12% real utilisation, gross margin at 1,000 seats goes negative. **Biggest risk in the project, and it is demand-side, not technical.**

**2. Incumbents can copy most of this.** Benepass and Forma have distribution, HR relationships and capital. They cannot easily do the sub-dollar layer on card rails, but they can build a mental-health vertical and win on trust.

**3. India's VDA regime is a live constraint.** 30% tax, 1% TDS, active FEMA enforcement, an RBI that told Parliament VDAs shouldn't be legalised. The §11 mitigation is sound but costs a compliance function.

**4. Enterprise sales cycles will kill an impatient team.** 4–9 months, annual-cycle-locked. Hackathon to revenue is 12–18 months minimum.

**5. Clinical liability is real even though we never treat.** If routing sends someone to a provider who harms them, "we're just infrastructure" is legally untested. Insurance, advisory board, rigorous credentialing — none free.

**6. x402 discovery is immature.** The Bazaar's own docs say "Yahoo search, not Google." Core dependency on an evolving extension carries version risk.

**7. The service-failure edge is genuinely unsolved.** Settlement is post-verify, pre-delivery. A provider that takes payment and returns garbage is a real hole. Reputation holdback mitigates; it doesn't close it. **Don't pretend otherwise if asked.**

**8. Micro-services may be clinically shallow.** A ₹9 breathing exercise is not treatment. If KOSHA becomes a way for employers to *look* like they're addressing mental health while people who need real care get routed to cheap content, we've made things worse. **The routing model must escalate readily to humans even though humans cost more and generate no x402 volume.** This commitment must survive contact with growth pressure — which is exactly why revenue doesn't reward transaction volume.

---

## 17. Decisions log

| # | Decision | Rationale |
|---|---|---|
| 1 | **Hybrid rails** — x402 for micro-services, conventional for human sessions | x402 is non-substitutable below ~₹50 and for contract-free provider onboarding. Above that, cards win. Claiming otherwise would be the buzzword-driven design the brief said to reject |
| 2 | **Flat SaaS fee, never % of GMV** | A platform earning more when distressed people spend more is one no HR director should buy — and the incentive corruption would be invisible in the metrics, because higher spend would look like higher engagement |
| 3 | **Deterministic policy engine, never an LLM, on the money** | Prompt injection can change what an agent asks for; it must not be able to change what clears. Authorisation at the signing layer, evaluating the transaction not the agent's account of it |
| 4 | **Never diagnose or treat** | Seven US states restrict AI therapy as of 2026. Orchestration is the legally durable position — and it's also just correct |
| 5 | **Crisis path never behind a 402** | Non-negotiable. Hard branch before the payment layer, not a rule inside it |
| 6 | **18+ only; no school-age expansion** | DPDP Act requires verifiable parental consent for children's data and bars behavioural monitoring of minors. Different compliance regime entirely. Stating the boundary reads as awareness, not limitation |
| 7 | **Pooled on-chain settlement, no individual wallets** | Chains are public and permanent. Per-employee wallets would permanently publish who bought grief support |
| 8 | **Corporate primary, campus secondary** | Submission expectations demand one clearly identified paying user; universities are thinner payers. Campus is a policy profile, not a second business |
| 9 | **Transaction notes, not Box Storage, for audit** | Box Storage needs a deployed smart contract. Notes field is free, already on every txn, and realistic for the timeline |
| 10 | **PS0401 as the only named track** | Judges confirmed other problem statements disqualify. Atomic settlement and the audit anchor are presented as engineering the marketplace required, never as other tracks |
| 11 | **Supply-side-first GTM (Phase 4 reframe)** | Enterprise-first requires winning a 4–9 month sale before the first transaction. Selling the settlement layer to providers builds supply and the outcome dataset with a shorter cycle and no chicken-and-egg |

---

## 18. Judge Q&A preparation

**"Why not just use Stripe / a card?"**
> For a ₹1,800 counselling session, you should — and we do. For a ₹9 analysis call, Stripe's fee is thirty cents against a thirty-one-cent average agent payment. The fee equals the transaction. And a solo counsellor or a district soil-lab-equivalent in wellbeing cannot get a merchant account to be onboarded to a corporate vendor list at all. That's the layer we're building for.

**"Isn't this just a marketplace with a payment button?"**
> The payment layer determines the architecture. Because x402's `exact` scheme is immutable at the signed amount, and because settlement is public, we had to build pooled settlement, a deterministic pre-signing policy engine, and hash-only audit notes. Remove x402 and those don't exist — and neither does the sub-rupee catalogue.

**"How do you know employees will actually use it?"**
> We don't. That's our biggest risk and it's on the last slide. The 5% baseline has been flat for a decade and some of it is stigma, not friction. Our answer is to measure one employer pilot before scaling sales, and to sell the settlement layer to providers first so the business doesn't depend on that number being right early.

**"What stops the AI giving harmful advice?"**
> It never gives clinical advice. It forms a need hypothesis and routes. Screening is delivered by credentialed providers and labelled as screening. And if the safety classifier fires, the entire payment subsystem is bypassed and a free human route opens immediately — no budget check, no 402.

**"Isn't putting mental health data on a blockchain a terrible idea?"**
> It would be, which is why we don't. No individual is ever an on-chain counterparty. The public record shows KOSHA paying a provider — a B2B payment. The note field carries a salted hash, never PII and never service semantics.

**"What if the provider takes payment and returns nothing?"**
> Real hole. Settlement is post-verify, pre-delivery. We mitigate with reputation-weighted holdback, SLA scoring in the ranking model, and automatic re-route at our cost — but it isn't fully closed, and it's a known open problem in x402 generally.

**"Why Algorand?"**
> Sub-cent fees and instant finality make sub-rupee transactions economically real, and atomic transfer groups are native — which is what makes multi-provider settlement all-or-nothing without an escrow intermediary.

**"How is this different from Benepass?"**
> They enforce policy with four-digit merchant category codes, which is why their users report declines and category audits. We read machine-readable capability metadata from the 402 itself. And they can't do the sub-dollar layer at all — their rail charges more than the transaction.

---

## 19. Deck inventory

**File:** `Slothdevs_PS0401.pptx` / `.pdf` · 10 slides · 16:9 · speaker notes on all

| # | Slide | Core content |
|---|---|---|
| — | Title | KOSHA, name meaning, team, VIT Pune, PS0401, four services priced per call, facilitator + ASA constants |
| 1 | Problem Statement & Motivation | Four stats, the wrong-shape argument, the ₹9-across-500-providers line |
| 2 | Proposed Solution | Today vs KOSHA, Priya's four-step loop, two tenants |
| 3 | Identified Paying User & Business Model | Three payers, illustrative economics, the "we don't take a % of spend" card |
| 4 | x402 Payment Flow — Technical Core | Two gates + Challenge→Sign→Retry→Settle, the crisis-bypass invariant |
| 5 | Architecture & Tech Stack | Planes, orchestrator, facilitator, chain bar, two privacy cards |
| 6 | Demo & Transaction Proof | **Screenshot frame (fill before presenting)** + provenance receipt with a visible DECLINE |
| 7 | Innovation & Differentiation | Five numbered differentiators + the never-treat regulatory position |
| 8 | Completeness & Functionality | Shipping-by-12-Aug vs planned-not-built + the honest catalogue disclosure |
| 9 | Real-World Impact & Scalability | Three beneficiaries, path to scale, the honest 35%-utilisation constraint |

**Design:** deep slate-teal (`14303D`) with sage (`7FB29A`) and amber (`E0A458`) accents. Cambria headers, Calibri body. Dark title and closing slides, light content — sandwich structure.

---

## 20. Open items

**Before submitting / presenting:**

- [ ] Verify all four name spellings on slide 1
- [ ] Re-read slide 8's 11-item shipping list with the team — move anything that won't land to the right column
- [ ] Paste the settled-transaction screenshot into slide 6
- [ ] Confirm the organizers' required file format (PPTX vs PDF) and naming convention

**Ask the organizers:**

- [ ] The **"Entry Management Framework"** governing atomically-called multi-endpoint projects — referenced in the track rules, not in any doc we hold. Needed before Phase 1 atomic chaining
- [ ] Whether the promised GitHub starter template is live

**Unresolved product questions:**

- [ ] What the ranking model optimises for before outcome data exists (price? credential tier? freshness?)
- [ ] Whether Tier-1 notification is push or in-app only
- [ ] Whether unspent budget rolls over, returns, or expires — affects both the employer pitch and the consumption model

---

## Related documents

| File | Purpose |
|---|---|
| `KOSHA-master-project-document.md` | **This file.** Single source of truth |
| `kosha-x402-wellbeing-business-design.md` | Original long-form business design and critique. Superseded by this doc but retains the full scoring rationale |
| `x402-hackathon-strategy.md` | Earlier 10-candidate ideation across all tracks. **Obsolete** — its winner was a GPU compute marketplace, abandoned in favour of KOSHA |
| `Slothdevs_PS0401.pptx` / `.pdf` | The submission deck |

---

*Figures labelled illustrative are assumptions, not projections. Market, regulatory and protocol facts are attributed inline and drawn from sources dated 2023–2026. Indian VDA treatment, US state AI-therapy statutes, and x402 protocol capabilities are all moving quickly — re-verify before any commercial commitment.*
