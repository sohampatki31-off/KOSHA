# KOSHA — System Architecture

**Target architecture · v1.0 · 10 August 2026 · Team Slothdevs**

---

## 0. Scope and status of this document

This is a **target architecture**. It is not a description of existing code.

`github.com/SlothDevelopers` exposes no public repositories, so no codebase audit was possible. Every component below is specified as *to be built or verified*, and nothing here should be read as "already working." Where the architecture makes a claim that must be proven against the live facilitator before it can be trusted, it is marked **⚠ VERIFY**.

This document covers structure only — components, boundaries, contracts, data, and runtime behaviour. It contains no implementation, no schedule, and no task assignment.

---

## 1. Architectural drivers

Four constraints are non-negotiable and every structural decision below derives from one of them. They are drivers, not features — they cannot be added later.

| # | Driver | Structural consequence |
|---|---|---|
| **D1** | Safety precedes payment | The safety gate is an **ingress middleware in a different plane** from the payment path, not a rule inside it. Crisis routing has no dependency on the settlement subsystem existing at all. |
| **D2** | The LLM never authorises money | Three separate processes with a one-directional call chain: **Agent → Policy Engine → Settlement Service.** No process may skip a link. The agent has no network route to the signer. |
| **D3** | No individual on-chain | Members hold no wallets. A single **pooled treasury** is the sole on-chain counterparty. On-chain notes carry hashes only. |
| **D4** | HR cannot reach individual data | The aggregation plane consumes a **de-identified event stream** — it never queries the member store. There is no read path to remove, because one is never created. |

**Test for any future change:** if a proposed change requires the agent to hold a key, the HR plane to query member records, the crisis path to consult a budget, or a member address to appear on-chain — the change is rejected regardless of its benefit.

---

## 2. System context

```mermaid
flowchart TB
    subgraph Actors
        EMP["Employee / Student"]
        HR["HR / Institution Admin"]
        PRV["Wellbeing Provider"]
        CLIN["On-call Clinician<br/>Crisis Contact"]
    end

    KOSHA["<b>KOSHA</b><br/>Wellbeing orchestration<br/>and settlement layer"]

    subgraph External
        FAC["x402 Facilitator<br/>facilitator.goplausible.xyz"]
        ALGO["Algorand TestNet<br/>USDC ASA 10458941"]
        LLM["LLM API<br/>need hypothesis only"]
    end

    EMP -->|"needs support"| KOSHA
    KOSHA -->|"service result, receipt, ledger"| EMP
    HR -->|"policy, budget"| KOSHA
    KOSHA -->|"k-anonymised aggregates only"| HR
    PRV -->|"publishes priced endpoint"| KOSHA
    KOSHA -->|"per-call settlement"| PRV
    KOSHA -.->|"crisis route, free, no payment"| CLIN
    KOSHA <-->|"verify / settle / discovery"| FAC
    FAC --> ALGO
    KOSHA -->|"anchor txn"| ALGO
    KOSHA <-->|"classification, hypothesis"| LLM

    style KOSHA fill:#14303D,color:#ffffff
    style CLIN fill:#F3E3DE,color:#14303D
```

**Note the dotted line.** The crisis route to a human bypasses the facilitator and the chain entirely. It is drawn separately because it must *function when the entire payment subsystem is down*.

---

## 3. Plane architecture

KOSHA is divided into six planes. A plane is a trust and deployment boundary, not a folder.

```mermaid
flowchart TB
    subgraph CP["CLIENT PLANE"]
        PWA["Employee / Student PWA<br/>React + Vite"]
        HRC["HR Console<br/>React + Vite"]
        PRC["Provider Console<br/>React + Vite"]
    end

    GW["EDGE — API Gateway<br/>authn · tenant resolution · rate limit · CORS"]

    subgraph EP["EMPLOYEE PLANE — private, isolated"]
        SG["Safety Gate<br/>deterministic · ingress"]
        CA["Companion Agent<br/>LLM · need hypothesis only"]
        MS[("Member Store<br/>encrypted at rest")]
        CL[("Consent Ledger")]
        LG[("Employee Ledger")]
    end

    subgraph OP["ORCHESTRATION PLANE"]
        DR["Discovery & Routing"]
        PE["Policy Engine<br/>DETERMINISTIC · no LLM"]
        SS["Settlement Service<br/>holds keys"]
        AW["Audit Anchor Writer"]
        EE["Event Emitter<br/>de-identifies"]
    end

    subgraph AP["AGGREGATION PLANE — isolated"]
        AGG["k-Anonymity Aggregator<br/>k >= 25 · suppress · noise"]
        AS[("Aggregate Store<br/>no member refs")]
    end

    subgraph PP["PROVIDER PLANE"]
        REG[("Service Registry")]
        P1["Provider A<br/>own wallet"]
        P2["Provider B<br/>own wallet"]
        P3["Provider C<br/>own wallet"]
    end

    subgraph EX["EXTERNAL"]
        FAC["Facilitator"]
        CHAIN["Algorand TestNet"]
    end

    CRISIS["CRISIS ROUTE<br/>free · no payment path"]

    PWA --> GW
    HRC --> GW
    PRC --> GW
    GW --> SG
    GW --> AGG
    GW --> REG

    SG -->|"TRIGGER"| CRISIS
    SG -->|"clear"| CA
    CA <--> MS
    CA <--> CL
    CA -->|"proposes"| DR
    DR <--> REG
    DR --> PE
    PE -->|"AuthToken"| SS
    SS <--> FAC
    FAC --> CHAIN
    SS --> P1
    SS --> P2
    SS --> P3
    SS --> AW
    AW --> CHAIN
    SS --> LG
    SS --> EE
    EE -->|"de-identified events only"| AGG
    AGG --> AS

    AP -. "NO READ PATH" .-x MS

    style PE fill:#14303D,color:#ffffff
    style SS fill:#14303D,color:#ffffff
    style SG fill:#7FB29A,color:#14303D
    style CRISIS fill:#F3E3DE,color:#14303D
    style EP fill:#F1F5F5
    style AP fill:#E7EEEE
```

### Plane responsibilities

| Plane | Owns | Must never |
|---|---|---|
| **Client** | Rendering, input capture, optimistic UI state | Hold policy logic, compute budget, or trust its own price display |
| **Edge** | Authentication, tenant resolution, rate limiting | Make authorisation decisions about money |
| **Employee** | Identity, conversation, preferences, consent, personal ledger | Emit anything identifying beyond its own boundary |
| **Orchestration** | Discovery, authorisation, signing, settlement, audit | Persist conversation content or member identity |
| **Aggregation** | Cohort metrics, suppression, noise | Receive any member reference — it must never be *able* to identify |
| **Provider** | Priced service delivery behind x402 | Share a wallet with KOSHA or with another provider |

---

## 4. The authorisation chain (driver D2 made concrete)

The single most important structure in the system. Three processes, one direction, no shortcuts.

```mermaid
flowchart LR
    A["<b>COMPANION AGENT</b><br/>LLM-backed<br/><br/>Forms need hypothesis<br/>Proposes a purchase intent"]
    B["<b>POLICY ENGINE</b><br/>Deterministic code<br/><br/>Evaluates the transaction<br/>Issues bound AuthToken"]
    C["<b>SETTLEMENT SERVICE</b><br/>Key custodian<br/><br/>Validates token binding<br/>Signs · settles"]

    A -->|"PurchaseIntent<br/>(untrusted)"| B
    B -->|"AuthToken<br/>(HMAC, bound, TTL)"| C
    C -.->|"receipt only"| A

    style A fill:#E7EEEE,color:#14303D
    style B fill:#14303D,color:#ffffff
    style C fill:#14303D,color:#ffffff
```

**Enforcement is topological, not procedural:**

- The Companion Agent's runtime has **no network route** to the Settlement Service. Not "shouldn't call it" — cannot reach it.
- The Settlement Service accepts **only** a valid `AuthToken` and never a raw purchase request.
- The Policy Engine evaluates **the transaction object**, never the agent's narrative about it. A prompt-injected agent can change *what it asks for*; it cannot change *what clears*.

### AuthToken binding

The token is not a permission slip — it is a **binding**. It commits to five values and is single-use:

| Bound field | Prevents |
|---|---|
| `provider_address` | Redirecting an approved payment to a different payee |
| `amount_exact` | Inflating an approved amount |
| `resource_url` | Paying provider A's price for provider B's endpoint |
| `nonce` | Replay of a previously authorised purchase |
| `expires_at` (short TTL) | Banking authorisations for later use |

The Settlement Service re-validates every bound field against the actual 402 challenge before signing. **A mismatch is a hard failure, not a warning.**

---

## 5. Runtime sequences

### 5.1 Happy path — need to settled result

```mermaid
sequenceDiagram
    autonumber
    participant U as Member
    participant SG as Safety Gate
    participant CA as Companion Agent
    participant DR as Discovery
    participant PE as Policy Engine
    participant SS as Settlement Svc
    participant PR as Provider Server
    participant FA as Facilitator
    participant CH as Algorand

    U->>SG: message
    SG->>SG: deterministic classify
    Note over SG: no trigger → continue
    SG->>CA: forward
    CA->>CA: need hypothesis<br/>(not a diagnosis)
    CA->>SG: re-check hypothesis
    SG-->>CA: clear
    CA->>DR: NeedDescriptor
    DR->>DR: query registry + Bazaar
    DR->>DR: rank price·lang·credential·approval
    DR->>PE: PurchaseIntent
    PE->>PE: allowlist → tier → cap →<br/>budget → velocity
    PE->>SS: AuthToken (bound, TTL)
    SS->>PR: GET /resource
    PR-->>SS: 402 + requirements
    SS->>SS: assert 402 matches AuthToken binding
    SS->>SS: sign from pooled treasury
    SS->>PR: retry + X-PAYMENT
    PR->>FA: POST /verify
    FA-->>PR: valid
    PR->>PR: execute handler
    PR->>FA: POST /settle
    FA->>CH: broadcast
    CH-->>FA: txn_id
    FA-->>PR: settled
    PR-->>SS: 200 + result + X-Payment-Response
    SS->>CH: anchor txn — sha256(result)
    SS->>U: result + receipt
```

**Two structural details worth naming:**

- **The safety gate runs twice** — once on raw input, once on the agent's hypothesis. The first checkpoint protects against a compromised agent, because it executes before the LLM does. The second catches risk that only becomes visible after interpretation.
- **Step 17** is the guard that makes the AuthToken meaningful. Without re-asserting the binding against the live 402, the token is just a rubber stamp.

### 5.2 Crisis path — driver D1

```mermaid
sequenceDiagram
    autonumber
    participant U as Member
    participant SG as Safety Gate
    participant CR as Crisis Router
    participant H as Human / Resources

    U->>SG: message
    SG->>SG: deterministic classify
    Note over SG: TRIGGER
    SG->>CR: escalate — payment path never consulted
    CR->>H: open free route
    CR-->>U: human contact + Tele-MANAS 14416 + KIRAN 1800-599-0019
    Note over U,H: No discovery. No pricing. No policy.<br/>No 402. No budget check. No settlement.
```

**Architecturally, the crisis path is a different branch of the ingress**, not a special case inside the orchestration flow. Consequences:

- If the Policy Engine is down, crisis routing works.
- If the facilitator is down, crisis routing works.
- If the member's budget is ₹0 and their velocity cap is exhausted, crisis routing works.
- The kill switch (§10) halts settlement and **leaves this path running**.

### 5.3 Policy decline — the demo's proof that policy is real

```mermaid
sequenceDiagram
    autonumber
    participant DR as Discovery
    participant PE as Policy Engine
    participant SS as Settlement Svc
    participant U as Member

    DR->>PE: PurchaseIntent ₹35, tier 1
    PE->>PE: allowlist ✓
    PE->>PE: per-txn cap ₹15 (campus) ✗
    PE-->>DR: DENIED · reason CAP_EXCEEDED
    Note over PE,SS: No AuthToken issued.<br/>Settlement Service never invoked.
    DR->>DR: re-rank within remaining budget
    DR-->>U: alternative at ₹9 — no payment error shown
```

**The member never sees a payment error.** They see a different recommendation. Payment failure is an internal state, not a user-facing one — this is a deliberate UX-architecture coupling, because a person seeking help at midnight should not be shown a declined transaction.

### 5.4 Provider failure after settlement

The known open edge in x402: settlement is post-verify, **pre-delivery-confirmation**.

```mermaid
flowchart TB
    S["Settlement completes<br/>provider paid"] --> R{"Valid response?"}
    R -->|"yes"| OK["Deliver + anchor hash"]
    R -->|"no / timeout / malformed"| F["Record SLA failure"]
    F --> RR["Re-route to next-ranked provider<br/><b>at KOSHA's cost</b>"]
    F --> HB["Reputation holdback<br/>against future payouts"]
    F --> DL{"Repeat offender?"}
    DL -->|"yes"| DEL["Delist from registry"]
    RR --> OK

    style F fill:#F3E3DE,color:#14303D
```

This mitigates but **does not close** the hole. Architecturally honest position: the member is made whole at KOSHA's expense; the provider's future earnings absorb the loss. State this as a known limitation rather than claiming it is solved.

---

## 6. Component architecture — Orchestration Plane

```mermaid
flowchart TB
    subgraph DR["DISCOVERY & ROUTING"]
        D1["Registry Reader<br/>local curated index"]
        D2["Bazaar Client<br/>GET /discovery/resources"]
        D3["Descriptor Normaliser<br/>one shape from two sources"]
        D4["Ranker<br/>multi-objective scoring"]
    end

    subgraph PE["POLICY ENGINE — deterministic pipeline"]
        R1["1 · Tenant resolve<br/>→ policy profile"]
        R2["2 · Provider allowlist"]
        R3["3 · Tier classify<br/>by price band + category"]
        R4["4 · Per-transaction cap"]
        R5["5 · Remaining budget"]
        R6["6 · Velocity window"]
        R7["7 · Tier gate<br/>needs human confirm?"]
        R8["8 · Issue bound AuthToken"]
    end

    subgraph SS["SETTLEMENT SERVICE"]
        S1["Token Validator"]
        S2["402 Binding Assertion"]
        S3["Signer<br/>KMS-held treasury key"]
        S4["x402 Client<br/>@x402-avm"]
        S5["Receipt Assembler"]
    end

    subgraph AU["AUDIT"]
        A1["Canonicaliser<br/>stable serialisation"]
        A2["Hasher<br/>sha256 + salt"]
        A3["Anchor Writer<br/>separate 0-amount txn"]
    end

    D1 --> D3
    D2 --> D3
    D3 --> D4
    D4 --> R1
    R1 --> R2 --> R3 --> R4 --> R5 --> R6 --> R7 --> R8
    R8 --> S1 --> S2 --> S3 --> S4 --> S5
    S5 --> A1 --> A2 --> A3

    style PE fill:#14303D,color:#ffffff
    style R8 fill:#7FB29A,color:#14303D
```

### Policy Engine — ordered, fail-closed

The pipeline is **strictly ordered and short-circuits on first denial.** Ordering is deliberate: cheap identity checks precede expensive state reads, and the tier gate runs last so a Tier-2 purchase that would fail on budget is denied for budget rather than parked awaiting human confirmation.

Every stage returns `ALLOW | DENY(reason) | REQUIRE_CONFIRMATION`. Unknown state is **DENY**, never ALLOW. There is no default-permit branch anywhere in the pipeline.

### Ranker inputs

Multi-objective, deterministic weighting until outcome data exists:

| Signal | Role |
|---|---|
| Price vs remaining budget | Hard filter, then preference |
| Language match | Hard filter when member has a language preference |
| Credential tier | Hard filter for Tier-2 services |
| Tenant allowlist | Hard filter |
| Provider SLA score | Weighted preference |
| Freshness / recency of catalogue entry | Tie-break |

Outcome-weighted ranking is deliberately **out of scope** — it requires longitudinal data that does not exist yet, and faking it would be dishonest.

---

## 7. Audit anchoring — ⚠ a constraint that will bite on day one

**The problem:** in x402, the payment transaction is signed by the payer *before* the resource handler runs. The response therefore does not exist when the transaction — including its `note` field — is signed. **You cannot put the response hash into the settlement transaction's note.** Any design that assumes you can will fail at implementation.

**Resolution — a separate anchor transaction:**

```mermaid
sequenceDiagram
    participant SS as Settlement Svc
    participant CH as Algorand
    Note over SS: settlement txn already confirmed → settlement_txn_id
    SS->>SS: canonicalise(response)
    SS->>SS: h = sha256(canonical + salt)
    SS->>CH: 0-amount self-payment<br/>note = kosha:v1:{settlement_txn_id}:{h}
    CH-->>SS: anchor_txn_id
    Note over SS,CH: Two linked txns:<br/>one moves money, one proves what was delivered
```

- Cost: one minimum-fee transaction (~0.001 ALGO). Negligible.
- No smart contract required — avoids Box Storage entirely.
- Independently verifiable: anyone re-hashes a response and checks it against the anchor note without trusting KOSHA.
- The note carries **a hash and a transaction reference only** — never PII, never service semantics, never a provider category.

**⚠ VERIFY** before building: whether the facilitator's `/settle` returns any writable note field. If it does, one transaction may suffice. Assume it does not until proven.

---

## 8. Privacy architecture (driver D4)

### The read path that never exists

Most systems enforce "HR cannot see individuals" with permissions. That is a policy promise a misconfiguration can break. KOSHA enforces it by **never putting the data where HR looks.**

```mermaid
flowchart LR
    SS["Settlement Service"]

    subgraph W1["WRITE 1 → Employee Plane"]
        L[("Employee Ledger<br/>member_internal_id<br/>provider, amount,<br/>service, timestamp")]
    end

    subgraph W2["WRITE 2 → Aggregation Plane"]
        E[("Aggregate Event<br/>tenant_id<br/>cohort_key<br/>category<br/>amount_band<br/>timestamp")]
    end

    SS --> L
    SS -->|"de-identified at emit"| E
    E --> AGG["k-Anonymity Aggregator"]
    AGG --> AS[("Aggregate Store")]
    AS --> HR["HR Console"]

    HR -. "no credential<br/>no route<br/>no schema" .-x L

    style W1 fill:#F1F5F5
    style W2 fill:#E7EEEE
    style L fill:#14303D,color:#ffffff
```

**The critical property:** the aggregation plane's input record *never contained a member reference in the first place*. There is no field to leak, no join to forbid, no permission to misconfigure. Re-identification is not blocked — it is **unrepresentable**.

### Aggregation rules

| Rule | Behaviour |
|---|---|
| Cohort threshold | Emit only when `n ≥ 25` |
| Below threshold | Return `SUPPRESSED`, **never `0`** — a zero is itself a disclosure |
| Trend series | Laplace noise, to defeat differencing across reporting periods |
| Cohort keys | Coarse by construction — department + month, never team + week |
| Amount | Banded, never exact |

### On-chain privacy (driver D3)

| Layer | Mechanism |
|---|---|
| Counterparty | Pooled KOSHA treasury. Public record reads `KOSHA → Provider`, never `member → Provider` |
| Note field | Salted hash + txn reference only |
| Sensitive categories | Crisis, addiction and similar providers settle via a **category-pooled address**, so even the provider is not individually resolvable on-chain |

---

## 9. Data model — minimum viable

```mermaid
erDiagram
    TENANT ||--|| POLICY_PROFILE : "has"
    TENANT ||--o{ MEMBER : "contains"
    MEMBER ||--|| BUDGET_PERIOD : "current"
    MEMBER ||--o{ TRANSACTION : "ledger"
    MEMBER ||--o{ CONSENT_RECORD : "grants"
    MEMBER ||--o{ SAFETY_EVENT : "private"
    PROVIDER ||--o{ TRANSACTION : "receives"
    POLICY_PROFILE ||--o{ AUTH_TOKEN : "issues"
    AUTH_TOKEN ||--o| TRANSACTION : "authorises"
    TENANT ||--o{ AGGREGATE_EVENT : "emits"
    AGGREGATE_EVENT }o--|| AGGREGATE_METRIC : "rolls up"

    TENANT {
        uuid id PK
        string name
        enum type "workforce|campus"
    }
    POLICY_PROFILE {
        uuid tenant_id FK
        int per_txn_cap_paise
        int monthly_budget_paise
        int velocity_limit_24h
        json tier_thresholds
        json provider_allowlist
    }
    MEMBER {
        uuid internal_id PK
        uuid tenant_id FK
        string pseudonym
        json preferences
        string language
        int consent_version
    }
    BUDGET_PERIOD {
        uuid member_internal_id FK
        string period
        int allocated_paise
        int consumed_paise
    }
    PROVIDER {
        uuid id PK
        string name
        string endpoint_url
        string wallet_address
        string category
        json languages
        int price_paise
        enum credential_status
        float sla_score
    }
    TRANSACTION {
        uuid id PK
        uuid member_internal_id FK
        uuid provider_id FK
        int amount_paise
        string service_ref
        enum status
        string settlement_txn_id
        string anchor_txn_id
        string response_hash
        timestamp created_at
    }
    AUTH_TOKEN {
        uuid id PK
        string nonce UK
        string bound_provider_address
        int bound_amount_paise
        string bound_resource_url
        timestamp expires_at
        bool consumed
    }
    CONSENT_RECORD {
        uuid member_internal_id FK
        string scope
        int version
        timestamp granted_at
        timestamp revoked_at
    }
    SAFETY_EVENT {
        uuid member_internal_id FK
        timestamp triggered_at
        string route_taken
    }
    AGGREGATE_EVENT {
        uuid tenant_id FK
        string cohort_key
        string category
        string amount_band
        timestamp created_at
    }
    AGGREGATE_METRIC {
        uuid tenant_id FK
        string cohort
        string metric
        float value
        int n
        bool suppressed
        string period
    }
```

**Deliberate omissions and why:**

- `AGGREGATE_EVENT` has **no member foreign key.** This is the single most important line in the schema.
- All money is `int` **paise / microUSDC** — never float. USDC has 6 decimals; `10000` = $0.01.
- Conversation content is **not modelled**. It lives encrypted in the member store and is never a first-class relational entity.
- No `user_password` — authentication is delegated at the edge.

---

## 10. Trust boundaries and controls

```mermaid
flowchart TB
    subgraph TB1["BOUNDARY 1 — untrusted input"]
        I1["Member messages"]
        I2["Provider 402 responses"]
        I3["Provider result payloads"]
    end
    subgraph TB2["BOUNDARY 2 — semi-trusted"]
        A["Companion Agent<br/>LLM output"]
    end
    subgraph TB3["BOUNDARY 3 — trusted, deterministic"]
        P["Policy Engine"]
    end
    subgraph TB4["BOUNDARY 4 — key custody"]
        S["Settlement Service<br/>KMS / HSM"]
    end

    I1 --> A
    I2 --> P
    I3 --> P
    A -->|"structured intent only,<br/>never free text"| P
    P -->|"bound token only"| S

    style TB4 fill:#14303D,color:#ffffff
    style TB3 fill:#7FB29A,color:#14303D
```

| Threat | Structural control |
|---|---|
| Prompt injection in member input | Agent output crosses boundary 3 as a **structured intent object**, never free text. Policy evaluates fields, not prose |
| Malicious provider metadata | 402 challenge values are re-asserted against the AuthToken binding; a provider cannot raise its own price post-authorisation |
| Provider response as instruction | Result payloads are **data**, parsed and rendered — never interpreted as agent instruction |
| Agent attempts direct spend | No network route from agent runtime to Settlement Service |
| Replay of an authorisation | Single-use nonce + short TTL on AuthToken |
| Runaway spend from a bug | Global daily circuit breaker at tenant level, independent of per-member caps |
| Key compromise | Treasury key in KMS/HSM, never in application memory; short-lived session credentials |
| Kill switch activation | Halts **settlement only**. Crisis routing, ledger reads and aggregation continue |

---

## 11. Deployment topology

```mermaid
flowchart TB
    subgraph LOCAL["DEV — AlgoKit LocalNet"]
        LN["Docker Algorand<br/>+ KMD pre-funded accounts"]
    end
    subgraph DEMO["DEMO — TestNet"]
        TN["Algorand TestNet<br/>USDC ASA 10458941"]
    end

    subgraph PROC["PROCESSES"]
        G["Gateway"]
        O["Orchestrator — Hono"]
        SVC["Settlement Service<br/>separate process"]
        AGGP["Aggregator<br/>separate process"]
        PA["Provider A — Hono + @x402-avm/hono"]
        PB["Provider B"]
        PC["Provider C"]
    end

    PROC --> LN
    PROC --> TN

    style SVC fill:#14303D,color:#ffffff
```

**Process separation is architectural, not cosmetic:**

- **Settlement Service is its own process** because D2 requires that the agent cannot reach it. Same-process separation is not separation.
- **Aggregator is its own process** with its own datastore credential, because D4 requires no read path.
- **Each provider is its own process with its own wallet address**, because the on-chain trail must show independent parties. Three routes on one server sharing one wallet is a function call wearing a payment costume — and a judge will spot it.

**Network→TestNet migration is one variable:** `ALGOD_SERVER`, plus the mainnet CAIP-2 identifier and `USDC_MAINNET_ASA_ID` 31566704 when that day comes. Nothing else in the architecture changes.

### Configuration surface

| Variable | Class | Notes |
|---|---|---|
| `FACILITATOR_URL` | PUBLIC | `https://facilitator.goplausible.xyz` |
| `ALGORAND_NETWORK_CAIP2` | PUBLIC | TestNet: `algorand:SGO1GKSzyE7IEPItTxCByw9x8FmnrCDexi9/cOUJOiI=` |
| `ALGOD_SERVER` | PUBLIC | LocalNet ↔ TestNet switch |
| `USDC_ASA_ID` | PUBLIC | `10458941` |
| `PROVIDER_*_ADDRESS` | PUBLIC | Receiving addresses — resource servers hold no keys |
| `TREASURY_MNEMONIC` | **PRIVATE** | Settlement Service only. Never in the orchestrator process |
| `POLICY_HMAC_SECRET` | **PRIVATE** | AuthToken signing |
| `AUDIT_HASH_SALT` | **PRIVATE** | Prevents dictionary attacks on anchored hashes |
| `LLM_API_KEY` | **PRIVATE** | Employee plane only |

---

## 12. Degradation architecture

Every external dependency has a defined failure mode. The system degrades along a fixed order — and **the crisis path is the last thing standing.**

```mermaid
flowchart TB
    F1["Facilitator unreachable"] --> D1["Settlement halts.<br/>Free-tier content still served.<br/>Crisis path unaffected."]
    F2["TestNet unreachable"] --> D2["Fall back to LocalNet.<br/>Same code path, different ALGOD_SERVER.<br/>Label it as LocalNet — never imply TestNet."]
    F3["LLM API unreachable"] --> D3["Deterministic keyword routing.<br/>Discovery, policy and payment all still real."]
    F4["Provider unreachable"] --> D4["Re-route to next-ranked.<br/>SLA score decremented."]
    F5["Aggregator down"] --> D5["HR console degrades to last-known.<br/>Member flow unaffected."]
    F6["Everything down"] --> D6["Crisis route still opens.<br/>It has no dependency on any of the above."]

    style D6 fill:#F3E3DE,color:#14303D
```

**The architectural rule behind this table:** dependencies point *away* from the crisis path, never toward it. If any component's failure could disable crisis routing, that component has been wired incorrectly.

---

## 13. Architecture decision record

| ID | Decision | Rejected alternative | Rationale |
|---|---|---|---|
| **A1** | Three-process authorisation chain | Policy checks inside the agent | A compromised or injected agent must not be able to authorise. Topology enforces what code review cannot |
| **A2** | AuthToken binds provider, amount, resource, nonce, TTL | Simple boolean approval | An unbound approval can be redirected or replayed |
| **A3** | Pooled treasury, no member wallets | Per-member wallets | Chains are permanent. Per-member wallets publish who bought what, forever |
| **A4** | Separate anchor transaction for the response hash | Note field on the settlement txn | The response does not exist when the payment is signed. See §7 |
| **A5** | Transaction notes, not Box Storage | Box Storage anchoring | Box Storage requires a deployed contract. Notes are free and already on every transaction |
| **A6** | De-identified event stream to aggregation | Permission-restricted queries against the member store | Permissions can be misconfigured. Absent fields cannot |
| **A7** | Safety gate as ingress middleware, checked twice | Safety as a policy rule | A rule inside the payment path inherits the payment path's failure modes |
| **A8** | One process + one wallet per provider | Multiple routes, one server, one wallet | The on-chain trail must show independent parties or the payment is theatre |
| **A9** | Suppress-on-low, never return zero | Return 0 below threshold | Zero is a disclosure |
| **A10** | Integer paise / microUSDC throughout | Float currency | Rounding errors in a settlement system are unrecoverable |
| **A11** | Campus is a policy profile, not a fork | Separate campus codebase | Two tenants, one rail. Divergence would double the surface for no product gain |

---

## 14. Explicitly out of architectural scope

Named here so nobody builds them by accident:

Atomic multi-provider transaction groups · provider self-onboarding · outcome-weighted ranking · indexer poller for audit read-back at scale · voice input · MainNet · HRIS integration · INR off-ramp · RCI credential verification · consumer/individual tenancy.

Each is deliberate deferral, not oversight. The architecture accommodates all of them without restructuring: atomic groups extend the Settlement Service, self-onboarding extends the Registry, ranking extends the Ranker.

---

## 15. Open architectural questions

| # | Question | Blocks | Needed from |
|---|---|---|---|
| 1 | Does facilitator `/settle` expose a writable note field? | Whether §7 needs one txn or two | **⚠ VERIFY against live facilitator** |
| 2 | What does the **"Entry Management Framework"** in the track rules actually govern? | Any future atomic multi-endpoint work | Organizers |
| 3 | Does `/discovery/resources` return capability metadata rich enough to rank on language and credential, or only price? | Whether the Bazaar client is a real source or a demo garnish | **⚠ VERIFY** |
| 4 | Budget period rollover — roll over, return, or expire? | Budget model and the employer value claim | Product decision |
| 5 | Ranking weights before outcome data exists | Ranker configuration | Product decision |

---

*Target architecture. No component described here has been verified against running code, because no code was available to inspect. Items marked ⚠ VERIFY must be tested against the live facilitator before being relied on.*
