# Ready-to-paste Perplexity Prompt

**Attach these files to the Perplexity thread before sending the prompt:**
1. `KOSHA-market-research.md` (the main one — has every citation)
2. `AIthon/KOSHA-AIthon-master-plan.html` (everything decided so far: architecture, stack, monetization, feasibility, impact, research, team)
3. Optionally: `AIthon/02-system-architecture-options.md` and `AIthon/03-technical-stack-options.md` (the decision reasoning, if you want Perplexity to see the "why," not just the "what")

---

## The prompt

```
I'm building the final submission deck for AIthon 2.0, a healthcare/AI hackathon,
due TODAY (4 October 2026). I'm attaching my project's market research file and
my master planning document. Use ONLY what's in these files plus your own
verified web search — do not invent statistics, competitor claims, or technical
capabilities that aren't grounded in one or the other.

PROJECT: KOSHA — an always-on AI health companion. It continuously monitors a
person's physical and mental wellbeing signals, forms a pattern hypothesis
(never a diagnosis), runs a deterministic (non-LLM) escalation gate on every
signal, and shares data with family/clinicians only by explicit consent. It is
built as ONE integrated web app covering five features in a single data flow,
not five separate apps or tabs:
  1. Continuous body-signal monitoring
  2. AI companion that explains patterns (LLM-based, never diagnoses)
  3. Mental-wellbeing check-ins
  4. Deterministic escalation/triage gate (rule-based, not LLM-judged)
  5. Consent-gated family/clinician sharing

It is free at the core. Monetization is a real (not live) feature-gate: a
`tier: free | pro` field that unlocks family sharing / trend analytics /
clinician export in a Pro tier — no payment gateway is built, consistent with
keeping payments and health data as two separate compliance surfaces apart
during the hackathon.

MY SUBMISSION TEMPLATE has exactly these slides, in this order, and I need
content fitted to each one (see the attached HTML plan for the full detail
behind every point below):
  1. Title Page (I'll fill this in myself)
  2. Idea Title — project name, one-line tagline, problem (2-3 lines),
     proposed solution (2-3 lines + differentiators)
  3. Technical Approach — THIS IS THE MOST IMPORTANT SLIDE. I need:
       - Technologies/tools used: frontend, backend, AI/ML libraries, cloud,
         version control (my current stack: React+Vite, FastAPI, Claude/GPT
         API + a rule-based severity engine modelled on the NEWS2 clinical
         early-warning score, PostgreSQL/Supabase, Render/Vercel, GitHub)
       - System architecture: how the five features above integrate into
         ONE app and ONE data flow without overcrowding the UI — I need this
         explained clearly enough to put on a slide with a simple diagram
       - Exactly how data flows end to end: input (manual/simulated signal
         or chat message) -> deterministic escalation gate (runs FIRST,
         checked before and after the LLM layer) -> if clear, the AI
         companion forms a hypothesis -> rules/triage engine assigns a
         severity tier -> routed to either a self-care suggestion, a
         family/clinician notification (consent-gated), or a free emergency
         route that has NO dependency on the AI layer or database being up
       - WHICH LLM and WHICH ML models, and WHY each one was chosen over the
         alternatives — ground this in how real competitors do it (my market
         research file documents: Google Health Coach's multi-agent
         orchestrator+data-science+domain-expert pattern, Hippocratic AI's
         hard-gate supervisor models running parallel to the conversational
         model, Wysa's fully scripted safety replies, and the NEWS2 clinical
         scoring system hospitals already use for vital-sign escalation).
         Explain specifically why a DETERMINISTIC rule engine -- not an LLM
         -- makes the escalation decision, citing the Nature Medicine finding
         in my research file that general AI assistants under-triaged 52% of
         true medical emergencies.
  4. Feasibility and Viability — ONE SLIDE covering, concisely:
       - Technical feasibility (what's off-the-shelf vs. built)
       - Operational feasibility (ease of adoption, no hardware required)
       - Economic feasibility (near-zero build cost, free tier, the Pro-tier
         revenue path that's architecturally ready but not live)
       - Scalability & sustainability (roadmap: Health Connect/Google Health
         API/Apple HealthKit for real wearables -- NOT Google Fit, which my
         research shows is being retired -- EHR integration, India's ABHA
         health-record infrastructure as the local equivalent of US record
         connectors)
  5. Impact and Benefits — covering User/Social/Economic/Environmental/
     Efficiency impact plus a Problem -> Solution -> Immediate Impact ->
     Long-Term Impact pathway. Ground the social/economic impact in the
     India-specific numbers from my research file (ICMR-INDIAB diabetes/
     hypertension prevalence, the hypertension awareness-treatment-control
     cascade, Tele-MANAS call volumes as evidence a free human route already
     has real demand at scale in India).
  6. Research and References — turn my market research file's competitor
     analysis and evidence base into the specific defensible claims for a
     judge, plus a clean reference list. Lead with the Nature Medicine
     52%-under-triage finding as the single strongest piece of evidence for
     my core technical choice. Also give me one tight paragraph I can say
     out loud if a judge asks "doesn't this already exist?" -- the honest
     answer is that every individual piece exists (WHOOP, Oura, ChatGPT
     Health, Wysa, Dozee Shravan) but no product combines body signals, mind
     check-ins, a rule-based escalation gate, and consent-gated family
     sharing in one free product -- and that KOSHA has NO real sensor built
     yet, which I need to be upfront about, not hide.

CONSTRAINTS:
- Every slide must stay realistic and implementable in a hackathon timeframe
  -- don't suggest anything that requires infrastructure beyond what's in my
  stack, and don't claim a wearable/EHR integration is built when it isn't.
- Match the honest, non-overclaiming tone already in my market research file
  (it explicitly flags company-claimed numbers as unverified and tells me
  not to claim novelty I don't have) -- keep that discipline in your output.
- Output each slide's content as presentation-ready bullet points (not
  paragraphs), short enough to fit on one slide, plus a one-paragraph speaker
  note per slide I can use when presenting.
- Flag anything in my attached files that looks outdated, wrong, or
  unverifiable, rather than silently using it.

Please also tell me if there's any more recent (post 4 October 2026, if
anything has shifted) competitor news, regulatory change, or published study
relevant to an AI health-monitoring product that my research file might have
missed, given it was only "desk research over a few hours" per its own
limitations section.
```

---

## Why this prompt is shaped this way

- It front-loads the **architecture decision** (one app, five features) so Perplexity doesn't suggest a multi-app/microservices design that contradicts what's already decided.
- It explicitly bans inventing facts — the market research file is unusually well-sourced (every claim links to a real article/paper/press release); the prompt tells Perplexity to use that discipline, not undercut it.
- It asks for **speaker notes**, not just slide bullets, because the AIthon template's own "Important Instructions" slide says to keep slide text concise — the speaker is expected to carry the rest verbally, same pattern as the AlgoVerse deck's notes.
- It asks Perplexity to flag anything newer or wrong, which is the one thing it's positioned to do better than a static file — live web search.

## If Perplexity's output needs a second pass

Paste its slide-6 (Research & References) output back along with this line:
> "Check every citation above resolves to a real, currently-live source, and flag any that don't."
Perplexity can re-verify its own links in a follow-up turn — worth doing once, given you're one deadline away from presenting these claims out loud.
