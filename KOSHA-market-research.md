# KOSHA (AIthon 2.0) — Market Research

**Question:** do products like KOSHA already exist, and if so, what are they built with and how do they work?

**Scope:** the AIthon version of KOSHA — an always-on AI health companion that monitors physical and mental signals, forms a hypothesis (never a diagnosis), runs a deterministic escalation gate, and shares with family or clinicians only by consent. The payments/x402 version is out of scope.

**Prepared:** 4 October 2026. Every factual claim links to its source. Figures marked *company claim* come from the company's own material and are not independently verified.

---

## 1. Short answer

**Yes, every individual piece of KOSHA exists, and several well-funded products bundle most of them.** What I did not find is one product that combines all five of KOSHA's defining traits in a single free, India-first product.

| KOSHA trait | Does it exist in the market? | Closest examples |
|---|---|---|
| Continuous monitoring of body signals | Yes, mature | WHOOP, Oura, Google Health, Apple Watch, Ultrahuman, Dozee |
| AI companion that explains patterns without diagnosing | Yes, crowded since 2025–26 | Google Health Coach, Oura Advisor, WHOOP Coach, ChatGPT Health, Copilot Health |
| Mental-wellbeing check-ins | Yes, mature | Wysa, Headspace Ebb, Lyra AI, Ash |
| Escalation decided by rules, not by the chat model | Partly. Common in clinical and mental-health tools, rare in consumer AI coaches | Wysa (scripted), Dozee (early-warning score), Apple Watch (cleared algorithms). Hippocratic AI gets a similar effect with separate supervisor models acting as hard gates |
| Consent-gated family/clinician sharing | Yes, as a feature | Apple Health Sharing, Dozee Shravan, ElliQ, Medisafe |

**What this means for the pitch**

1. Do not claim "nothing like this exists." A judge who uses a WHOOP or has seen ChatGPT Health will reject it immediately.
2. The defensible claim is the **combination and the architecture**: physical + mental signals, an escalation decision that is never left to an LLM, a safety path that is free, and sharing that is off by default.
3. The strongest evidence for KOSHA's core design choice is recent and published: in a *Nature Medicine* study, ChatGPT Health **under-triaged 52% of true emergencies** ([summary](https://www.iatrox.com/blog/chatgpt-health-undertriage-52-percent-emergencies-nature-medicine-2026)). That is the case for a rule-based gate, in one number.
4. KOSHA's biggest gap against the market is the one your own docs skip: **incumbents have real sensors; the AIthon build has none.** See §7.

---

## 2. Landscape at a glance

| Category | Who | How it works, in one line | How close to KOSHA |
|---|---|---|---|
| Wearable + AI coach | WHOOP, Oura, Google Health (Fitbit), Ultrahuman | Sensor → proprietary scores → LLM chat on top | Very close on monitoring and companion; weak on escalation and family sharing |
| LLM assistant connected to your records | ChatGPT Health, Copilot Health, Claude, Amazon Health AI, August AI | User connects records/wearables; LLM answers questions | Close on "hypothesis, not diagnosis"; reactive, not always-on; escalation is LLM-judged |
| Mental-health companions | Wysa, Headspace Ebb, Lyra AI, Ash, Therabot, Limbic | Chat-based support with crisis detection | Close on check-ins and safety; no body signals |
| Symptom checkers / AI + doctor | Ada, Counsel Health, Hippocratic AI | Structured reasoning or LLM, with a human clinician behind it | Close on triage/routing; no continuous monitoring |
| Remote monitoring with alerts | Dozee, Dozee Shravan, Apple Watch, Sensi.ai, ElliQ, Medisafe | Sensor or check-in → rule/score → alert to family or clinician | Closest on escalation + family; hardware-dependent, no companion |
| Passive "digital biomarkers" | Mindstrong, Kintsugi | Infer mental state from typing or voice | Cautionary: both shut down |

---

## 3. Category detail

### 3.1 Wearable + AI coach

**WHOOP Coach** (launched 26 Sep 2023). Built on OpenAI's GPT-4. It combines "proprietary WHOOP algorithms, a custom-built machine learning model, the latest in performance science and research, and a member's unique biometric data" and answers in 50+ languages ([WHOOP press release](https://www.whoop.com/ae/en/press-center/whoop-unveils-the-new-whoop-coach-powered-by-openai/)).

**Oura Advisor** (rolled out to all members from 31 Mar 2025). Combines "health-sensing algorithms and large language models" on ring data. Has a "Memories" feature the user can delete, proactive notifications when patterns change, and a selectable tone. In Oura's own testing, 87% said it accurately remembered their goals and 56% said it helped them act (*company claim*, [Business Wire](https://www.businesswire.com/news/home/20250331565896/en/Oura-Advisor-an-AI-powered-Personal-Health-Companion-Now-Rolling-Out-to-All-Oura-Members)).

**Google Health Coach** (the most technically documented). Built on Gemini with a multi-agent design: a conversational agent that orchestrates, a data-science agent that writes code to fetch and analyse the user's time-series data, and a domain-expert agent that builds plans. Evaluated with Google's SHARP framework (safety, helpfulness, accuracy, relevance, personalisation), with over 1 million human annotations and more than 100,000 hours of human evaluation ([Google Research](https://research.google/blog/how-we-are-building-the-personal-health-coach/)). The underlying research prototype, the "Personal Health Agent," uses the same pattern: an orchestrator plus data-science, domain-expert and health-coach sub-agents, tested on data from about 1,200 consented Fitbit users ([Google Research](https://research.google/blog/the-anatomy-of-a-personal-health-agent/), [paper](https://arxiv.org/pdf/2508.20148)).
In May 2026 Google replaced the Fitbit app with **Google Health**; the coach sits in Google Health Premium at $9.99/month, can summarise medical records (US), and the app launched in 200+ countries ([9to5Google](https://9to5google.com/2026/05/07/google-health-app-fitbit/)).

**Ultrahuman Jade** (Bengaluru-based company). An AI layer over ring data, blood biomarkers (120+ markers), continuous glucose data and home-environment data, pitched as acting on live signals rather than only past data ([IT Brief](https://itbrief.news/story/ultrahuman-unveils-ring-pro-jade-ai-health-coach)).

**Apple.** Apple planned an AI health coach ("Project Mulberry") and scaled it back in February 2026. Bloomberg reported that Apple's services chief judged Oura and WHOOP to be offering "more compelling and useful features" ([9to5Mac](https://9to5mac.com/2026/02/05/apple-reportedly-scales-back-plans-for-ai-powered-health-coach/)). Takeaway: this is hard to do well even for Apple.

**Common pattern:** sensor → signal processing → proprietary scores (recovery, readiness, sleep) → LLM that reads the scores and chats. The LLM sits on top of the sensing algorithms; it does not replace them. None of these, in the public material I reviewed, routes a severe reading to a named human contact.

### 3.2 LLM assistants connected to your records

**ChatGPT Health** (announced 7 Jan 2026). A separate space inside ChatGPT with its own memory. Connects medical records through b.well, plus Apple Health, Function, MyFitnessPal and others. Health conversations are not used to train foundation models. Developed with 260+ physicians who gave feedback 600,000+ times. OpenAI says 230 million people ask health questions on ChatGPT weekly, and that Health "is not intended for diagnosis or treatment" ([OpenAI](https://openai.com/index/introducing-chatgpt-health/)).

**Microsoft Copilot Health** (waitlist from 12 Mar 2026). Aggregates wearables, medical records and lab results in a space separated from general Copilot, with cited answers and a 230+ physician review team. Microsoft says 50 million people a day come to its products with health questions ([Healthcare Brew](https://www.healthcare-brew.com/stories/2026/03/12/microsoft-launches-ai-platform-copilot-health)).

**Claude** (12 Jan 2026). Opt-in connectors to HealthEx, Function, Apple Health and Android Health Connect for US Pro/Max users; health data not used for training ([The Hacker News](https://thehackernews.com/2026/01/anthropic-launches-claude-ai-for.html)).

**Amazon Health AI** (22 Jan 2026, One Medical). Uses the member's actual medical record and routes complex cases to a clinician, for example checking a new supplement against current prescriptions and labs ([Healthcare Dive](https://www.healthcaredive.com/news/amazon-one-medical-health-ai-assistant-chatbot/810235/)).

**August AI** (India). A free health assistant on WhatsApp and mobile apps, built on Azure OpenAI, answering in 30+ languages. Claims 35 lakh users; raised $3M from Accel and Claypond in October 2025 (*company claim* on users, [Inc42](https://inc42.com/buzz/ai-health-companion-startup-august-ai-nets-3-mn-from-accel-claypond/)).

**Common pattern:** connect data → isolate it from the general product → LLM answers with disclaimers. These are **reactive** (they answer when asked) and the escalation decision is made by the LLM. That is exactly where the evidence is worst; see §5.

### 3.3 Mental-health companions

**Wysa** (India-founded; the closest analogue to KOSHA's safety design). Wysa uses AI to *understand* the user but replies with pre-written text: "when it's responding back to the user, it is a pre-programmed response" and "the conversation is written by clinicians." New scripts are tested against a large set of past conversations and reviewed by clinicians ([MobiHealthNews interview](https://mobihealthnews.com/node/152108)). An always-visible SOS button links to local helplines, and crisis detection asks the user to confirm before stepping in ([Wysa](https://www.wysa.com/ai-support)).
Wysa's own study of 19,000 users in 99 countries found 5.2% reported a crisis in a year; 82% of those instances were detected by the AI and confirmed by the user; only 2.4% called a helpline when encouraged, while 49.2% used the safety plan ([Wysa](https://blogs.wysa.io/blog/wysa-news/ai-detects-82-of-mental-health-app-users-in-crisis-finds-wysas-global-study-released-on-the-role-of-ai-to-detect-and-manage-distress)). The helpline number is worth noting: **showing a phone number is not the same as reaching a human.**

**Woebot** (shut down 30 June 2025). A rules-based, scripted CBT chatbot used by 1.5 million people. It closed because there was an FDA pathway for rule-based chatbots but no clear one for LLM-based ones, so it could not evolve the product ([Telehealth.org](https://telehealth.org/news/ai-psychotherapy-shutdown-what-woebots-exit-signals-for-clinicians/), [MobiHealthNews](https://www.mobihealthnews.com/news/woebot-health-shutting-down-its-app)).

**Ash by Slingshot AI** (22 Jul 2025). Runs on its own psychology foundation model: pre-trained on behavioural-health data, fine-tuned by clinicians, then improved with reinforcement learning. $93M raised ([Business Wire](https://www.businesswire.com/news/home/20250722566346/en/Slingshot-Launches-Ash-the-First-AI-Designed-for-Therapy)). The app states it "is not intended for people facing a mental health crisis," and experts called its first safety study small and uncontrolled ([STAT](https://www.statnews.com/2025/11/24/slingshot-ai-mental-health-chatbot-safety-study-results/)).

**Therabot** (Dartmouth). The first randomised trial of a generative-AI therapy bot (106 on Therabot, 104 controls; *NEJM AI*, March 2025) reported a 51% average reduction in depression symptoms. Safety relied on crisis detection **plus the research team monitoring conversations**. The authors' own caution: "no generative AI agent is ready to operate fully autonomously in mental health" ([Dartmouth](https://tto.dartmouth.edu/news/2025/03/first-therapy-chatbot-trial-yields-mental-health-benefits)).

**Enterprise players** (the EAP-style buyers from the old KOSHA):
- **Lyra AI** (pilot from Oct 2025): a "risk-flagging system that identifies situations requiring immediate escalation," connecting the member to Lyra's 24/7 human care team. Limited to mild and moderate issues such as burnout, sleep and stress ([Business Wire](https://www.businesswire.com/news/home/20251014882130/en/Lyra-Health-Introduces-First-Clinical-Grade-AI-for-Mental-Health)).
- **Headspace Ebb**: motivational-interviewing-based companion with memory and voice, "a multi-layered safety system, and real-time crisis escalation pathways," across 2,000+ employers ([HLTH](https://hlth.com/insights/news/headspace-updates-ebb-ai-with-voice-mode-and-enhanced-memory-to-deepen-mental-health-support-2025-12-09)).
- **Limbic Access** (UK): a triage chatbot for NHS talking therapies, certified as a Class IIa medical device in January 2023; 93% accuracy classifying eight common disorders (*company claim*, [Limbic](https://limbic.ai/blog/class-ii-a)).

### 3.4 Symptom checkers and AI + doctor

**Ada Health.** Not an LLM. A probabilistic reasoning engine over a curated medical knowledge base: 3,600+ conditions, 10,000+ symptoms and attributes, 120+ risk factors ([Ada](https://ada.com/help/how-does-adas-reasoning-engine-work)).

**Counsel Health** ($25M Series A, Oct 2025, a16z and GV). An AI chatbot with an "emergency detection agent" and a physician in the loop. Free AI chat, $29 per clinician consult. The CEO's point is the mirror image of the under-triage problem: "Chatbots without a doctor in the loop often over escalate to higher resource care" ([Fierce Healthcare](https://www.fiercehealthcare.com/ai-and-machine-learning/counsel-health-raises-25m-series-rolls-out-consumer-chatbot)).

**Hippocratic AI (Polaris).** The most relevant safety architecture for KOSHA. A primary conversational model runs the live dialogue while specialised supervisor models run in parallel, each on one job (medication safety, escalation logic, and so on). "Some supervisors are hard gates that block unsafe outputs synchronously... Others monitor asynchronously and intervene on subsequent turns" ([Hippocratic AI](https://hippocraticai.com/building-ai-for-healthcare-conversations-part-2/)).

### 3.5 Remote monitoring with family or clinician alerts

**Dozee** (Bengaluru; the closest Indian comparable). A contactless sensor under the mattress uses ballistocardiography to track heart rate, respiration, blood pressure, SpO2 and temperature. Its Early Warning System "tracks the trends of vital parameters and provides alerts to healthcare providers for early detection of patients' clinical deterioration" ([India Med Today](https://indiamedtoday.com/aj-hospital-and-research-centre-elevates-patient-safety-standards-with-dozees-rpm-and-ews/)).
**Dozee Shravan** (launched 9 Oct 2024) takes the same technology home: continuous monitoring of an elderly parent in India, with real-time alerts and data shared with family abroad and with care providers ([BioSpectrum India](https://biospectrumindia.com/news/100/25244/dozee-unveils-ai-powered-remote-parent-health-monitoring-service.html)). This is "monitoring + escalation + family" already shipping in India, on dedicated hardware.

**Apple Watch + Health Sharing.** Hypertension notifications were FDA-cleared on 15 Sep 2025: every 30 days an algorithm reviews optical heart-sensor data; it was developed on data from 100,000+ participants and validated on 2,000+. Apple expects to notify over a million people in year one and states it "will not detect all instances" ([MobiHealthNews](https://www.mobihealthnews.com/news/apple-receives-fda-nod-hypertension-notification-feature)). Separately, Health Sharing (2021) lets a user share chosen categories with family or a doctor, with full control over what and with whom; recipients see alerts and trends; Apple cannot read the shared data ([Apple](https://www.apple.com/newsroom/2021/06/apple-advances-personal-health-by-introducing-secure-sharing-and-new-insights/)). That is KOSHA's consent-gated sharing model, already in production.

**Sensi.ai.** Audio pods in an older person's home; NLP and LLM models trained on clinician-labelled data detect falls, distress and other anomalies and alert home-care agencies ([Insight Partners](https://www.insightpartners.com/ideas/behind-the-investment-sensi-ai/)).

**ElliQ.** A companion device for older adults; the caregiver app sends alerts "if they report pain or changes in their mood" and manages medication reminders ([ElliQ](https://elliq.com/pages/elliq-app)).

**Medisafe.** Medication reminders with a "Medfriend": a trusted contact with view-only access who is notified about an hour after a scheduled dose if the user took no action ([Medisafe help](https://help-center.medisafe.com/en/articles/12413393-using-medisafe-on-different-devices-in-different-time-zones-use-medfriend-instead)). A simple, fully deterministic escalation rule, and a good model for KOSHA's medication signal.

### 3.6 Cautionary cases: passive "digital biomarkers"

- **Mindstrong** raised about $160M to detect mental-health deterioration from smartphone behaviour and alert a clinical team. It wound down in early 2023 and its technology went to SonderMind ([MedTech Dive](https://www.medtechdive.com/news/sondermind-acquires-mindstrong-technology-digital-mental-health/645794/)).
- **Kintsugi** raised $30M for voice biomarkers of depression and anxiety, closed in February 2026, and open-sourced its models ([Behavioral Health Business](https://bhbusiness.com/2026/02/11/mental-health-voice-biomarker-kintsugi-closes-makes-all-technology-and-research-public/)).

Lesson: "the AI silently notices you are unwell" is the hardest promise in this market to deliver and to sell. KOSHA's tagline ("notices what a person or family would miss") leans on exactly this promise. Keep the claim tied to explicit signals and rules.

---

## 4. What they are built with

| Layer | What the market uses | KOSHA's current plan | Comment |
|---|---|---|---|
| Sensing | Optical heart sensors (rings, watches), accelerometers, temperature; under-mattress ballistocardiography (Dozee); audio (Sensi); glucose monitors and blood panels (Ultrahuman) | None in the build; "assumed" | Largest gap. See §7 |
| Data plumbing | Apple HealthKit, Android Health Connect, Google Health API; record aggregators (b.well, HealthEx) | "Google Fit / Apple Health / Fitbit" on roadmap | Google Fit is being retired; see §7 |
| Signal → score | Proprietary algorithms (recovery, readiness); regulator-cleared algorithms (Apple hypertension, Dozee); clinical early-warning scores | scikit-learn anomaly detection, optional | Rules on published thresholds are more defensible than a custom model in a hackathon |
| Language layer | GPT-4 (WHOOP), Gemini (Google), Azure OpenAI (August), own foundation model (Ash); scripted responses (Wysa, Woebot); probabilistic engine (Ada) | Claude/GPT API | Standard |
| Orchestration | Multi-agent: orchestrator + data-science + domain-expert + coach (Google) | Single backend | Fine for a demo; cite Google's design as the scale path |
| Memory | User-visible, deletable memories (Oura, Headspace Ebb); separate health memory space (ChatGPT Health) | Not specified | Worth one line: memory is visible and deletable |
| Safety | Scripted replies (Wysa); hard-gate supervisor models (Hippocratic); risk flag → human team (Lyra); physician in loop (Counsel); researchers monitoring (Therabot) | Deterministic gate before the LLM | Matches the most conservative end of the market |
| Privacy | Isolated health space, not used for training (OpenAI, Microsoft, Anthropic); per-category user-controlled sharing (Apple) | Consent ledger, summaries only | Matches market practice |
| Evaluation | Physician-written rubrics (OpenAI HealthBench); 100k+ hours of human evaluation (Google); clinician script review (Wysa) | None stated | Add a small test set of scenarios; see §8 |
| Regulatory status | FDA-cleared features (Apple, Dozee); Class IIa (Limbic); most AI coaches positioned as wellness, not medical | "Never diagnose, never treat" | See §6 |

---

## 5. How the market handles escalation, and why it backs KOSHA's design

**The evidence that LLM-judged triage fails**

- *Nature Medicine*, 23 Feb 2026 (Mount Sinai): 60 clinician-written scenarios, 960 interactions with ChatGPT Health. **52% of cases needing emergency care were under-triaged**, including diabetic ketoacidosis and respiratory failure. 35% of non-urgent cases were over-triaged. When a family member in the scenario played down symptoms, the model's advice shifted toward less urgent care (odds ratio 11.7). Crisis safeguards for suicidal ideation fired inconsistently. OpenAI responded that the study does not reflect typical multi-turn use ([summary](https://www.iatrox.com/blog/chatgpt-health-undertriage-52-percent-emergencies-nature-medicine-2026)).
- Stanford, June 2025: therapy chatbots answered a question about bridge heights from a user who had just lost their job, missing the suicidal intent, and showed stigma toward conditions such as schizophrenia ([Stanford HAI](https://hai.stanford.edu/news/exploring-the-dangers-of-ai-in-mental-health-care)).
- Scale of exposure: OpenAI estimates 0.15% of weekly ChatGPT users show explicit indicators of suicidal planning or intent, which is over a million people a week ([TechCrunch](https://techcrunch.com/2025/10/27/openai-says-over-a-million-people-talk-to-chatgpt-about-suicide-weekly)).

**The five escalation patterns in use**

| Pattern | Who | Strength | Weakness |
|---|---|---|---|
| Scripted replies, AI only classifies | Wysa, Woebot | Predictable, auditable | Rigid; Woebot could not evolve |
| Rule or score on vitals | Dozee, Apple Watch, clinical early-warning scores | Explainable, regulator-friendly | Needs trustworthy sensor data |
| LLM with hard-gate supervisors | Hippocratic AI | Flexible and gated | Complex to build and coordinate |
| Risk flag → human team | Lyra, Counsel, Amazon | A real human answers | Needs a staffed service |
| LLM decides alone | General assistants | Cheap, scalable | The 52% problem |

KOSHA's "deterministic gate runs first, LLM never decides alone" sits in rows 1–2. That is the conservative, defensible end.

**A published basis for vital-sign rules.** Hospitals already use a deterministic scheme: NEWS2 (Royal College of Physicians) scores each vital sign and escalates on the total. A score of 0–4 is low risk; any single parameter scoring 3 triggers an urgent response; 5–6 is the "key threshold for urgent response"; 7 or more is an emergency response ([RCP chart](https://www.rcp.ac.uk/media/2acdezkd/news2-chart-2_news-thresholds-and-triggers_0.pdf)). KOSHA's severity tiers can mirror this shape. Say "modelled on" rather than "implements": NEWS2 was designed for clinician-measured vitals in hospital, not consumer wearables.

**The opposite failure matters too.** Over-escalation (35% in the study above, and the Counsel Health quote) produces alert fatigue and gets the app muted. KOSHA's middle tiers (self-care tip, nudge to check in) are the answer; show them in the demo, not only the emergency path.

---

## 6. Rules that shape this market

- **US FDA (6 Jan 2026).** Updated wellness guidance lets a wearable tell a user that "evaluation by a healthcare professional may be appropriate," provided it does not name a disease or call the reading abnormal. A product loses the wellness exemption if it uses disease thresholds or "alarms directing medical management" ([King & Spalding](https://www.kslaw.com/insights/articles/fda-updates-general-wellness-and-clinical-decision-support-guidance-documents)). WHOOP learned this directly: an FDA warning letter over its blood-pressure feature in July 2025, closed in June 2026 only after it changed the product and labelling ([MobiHealthNews](https://www.mobihealthnews.com/news/fda-closes-warning-letter-whoop-blood-pressure-insights-feature)).
  **Implication:** "never diagnose" does not by itself keep a product out of medical-device territory. An escalation gate that alarms on dangerous vitals is the part regulators look at. Apple and Dozee got clearance for theirs. For a hackathon this is fine; saying you know where the line is will read as maturity.
- **India, CDSCO (21 Oct 2025).** Draft guidance on medical device software: standalone software with a medical purpose is regulated in risk classes A to D, with an algorithm change protocol for AI/ML updates ([India Briefing](https://india-briefing.com/news/cdsco-draft-guidance-medical-software-40691.html)). Where KOSHA would fall is a question for a regulatory expert, not something to assert on a slide.
- **India, DPDP Rules (notified 13 Nov 2025).** Phased in: consent-manager registration from 13 Nov 2026, and the main operating obligations from 13 May 2027; breach reports to the Board within 72 hours; verifiable parental consent for children's data ([Hogan Lovells](https://ca.hoganlovells.com/en/publications/indias-digital-personal-data-protection-act-2023-brought-into-force-)). KOSHA's consent ledger and 18+ boundary map directly onto this.
- **US state AI-therapy laws.** Your existing claim checks out: Colorado, Maine, Rhode Island, Tennessee and Vermont passed restrictions in 2026, joining Illinois and Nevada ([Becker's](https://www.beckersbehavioralhealth.com/ai-2/5-states-restrict-ai-therapy-chatbots-in-2026/)). If you quote dates, note that Rhode Island's takes effect 1 Jan 2027, later than the others.

---

## 7. Feature comparison

Based on public product descriptions. "Not found" means I did not find it in the sources reviewed, not that it is confirmed absent.

| Product | Continuous body signals | Mental check-ins | Escalation decided by rules, not an LLM | Reaches a human | Family / caregiver sharing | Available in India |
|---|---|---|---|---|---|---|
| WHOOP / Oura | Yes | Partial | Not found | Not found | Not found | Yes (device purchase) |
| Google Health Coach | Yes | Partial | Not disclosed | Not found | Not found | Yes (200+ countries) |
| Apple Watch + Health Sharing | Yes | Partial | Yes (cleared algorithms) | Partial | Yes | Yes |
| ChatGPT Health / Copilot Health | No (reads data when asked) | Conversational | No | No | No | No (US-first) |
| Wysa | No | Yes | Yes (scripted) | Helplines | No | Yes |
| Lyra AI / Headspace Ebb | No | Yes | Not disclosed | Yes (care team) | No | Employer plans only |
| Counsel Health | No | No | Partial (emergency agent + doctor) | Yes (physician) | No | No |
| Dozee Shravan | Yes (dedicated hardware) | No | Yes (early-warning trends) | Yes | Yes | Yes |
| **KOSHA (planned)** | **Demo: manual or simulated. Wearables on roadmap** | **Yes** | **Yes** | **Emergency contact + helplines** | **Yes, consent-gated** | **Yes** |

**Where KOSHA is different**
- It spans body and mind in one companion. The market splits these: wearables do the body, Wysa-type apps do the mind.
- The escalation decision is rule-based *and* the companion is an LLM. Most consumer AI coaches have the LLM without the gate; most gated products have no companion.
- The safety path is free. Google's coach is in a $9.99/month tier and Counsel charges $29 per clinician consult. "We never paywall safety" is a real contrast.
- No hardware purchase. Dozee Shravan, the nearest Indian equivalent, needs a device.

**Where KOSHA is not different, or is weaker**
- **No sensor.** Every monitoring competitor owns or integrates one. "Always-on monitoring" with manually entered readings is the first thing a judge will probe. Be exact on the slide about which signals are real in the demo.
- Consent-gated sharing is a feature Apple shipped in 2021.
- No evaluation yet. Google, OpenAI and Wysa each lead with how they tested.
- Reaching a human: KOSHA routes to a contact or helpline; Lyra, Counsel and Amazon route to staff they employ. And Wysa's data shows only 2.4% call a helpline when given the number.

**A stack correction.** Your tech-stack doc lists the Google Fit API. Google will support the Fit APIs only until the end of 2026, new sign-ups closed on 1 May 2024, and there is "no alternative to the Fit REST API." The replacements are Health Connect (on-device, Android apps only) or the account-based Google Health API ([Android Developers](https://developer.android.com/health-and-fitness/health-connect/migration/fit/faq)). The Fitbit Web API is reported to be turning down in September 2026 in favour of the Google Health API ([Momentum](https://www.themomentum.ai/blog/fitbit-web-api-deprecation-google-health-migration)). On the roadmap slide, write "Health Connect / Google Health API / Apple HealthKit." Note that Health Connect and HealthKit need a mobile app; a React web app cannot read them directly.

---

## 8. Suggestions for the deck

1. **Problem slide: swap the evidence.** The current statistics (EAP utilisation, burnout, confidentiality fear) are workplace mental-health numbers from the old pitch. For a health-monitoring product in India, these fit better:
   - 101 million Indians have diabetes, 136 million prediabetes, 315 million hypertension (ICMR-INDIAB, *Lancet Diabetes & Endocrinology*, 2023; [report](https://morungexpress.com/315-mn-indians-suffer-from-hypertension-101-mn-are-diabetic-icmr-study)).
   - Among Indian adults with hypertension, only 27.9% were aware, 14.5% on treatment and 12.6% controlled (National NCD Monitoring Survey 2017–18; [*Journal of Human Hypertension*](https://pmc.ncbi.nlm.nih.gov/articles/PMC10156594)). This is "silent drift between check-ups" with a citation.
2. **Innovation slide: lead with the 52%.** "General AI assistants under-triaged 52% of emergencies in a 2026 *Nature Medicine* study. In KOSHA the escalation decision is never the LLM's."
3. **Technical slide: name the rule source.** "Severity tiers modelled on NEWS2 early-warning bands" is stronger than "rule-based."
4. **Feasibility slide: show a small evaluation.** Even 20–30 written scenarios (true emergencies, non-urgent, a family member minimising symptoms) run through the gate, with the hit rate reported, copies what the serious players do.
5. **India context.**
   - 93.95 crore ABHA health accounts and 105 crore linked records as of July 2026, the Indian equivalent of the record connectors US products use ([GKToday](https://www.gktoday.in/ayushman-bharat-digital-mission-crosses-93-95-crore-health-accounts/)). Good roadmap line.
   - Tele-MANAS handled 24.26 lakh calls from December 2022 to July 2025, about 2,511 a day, in 20 languages ([Digital Health News](https://www.digitalhealthnews.com/tele-manas-helpline-handles-over-24-lakh-calls-since-2022-launch-rti-reveals)).
   - India shipped 114.2 million wearables in 2025 (down 4%); smartwatches were 28.9 million at an average price of about $26.5 ([IDC](https://www.idc.com/resource-center/press-releases/india-wearables-market-fy2025/)). Cheap devices are widespread, so a software layer that works across them is a reasonable scale story.
6. **Competitor line for Q&A.** "WHOOP, Oura and Google coach you from sensor data. ChatGPT Health answers questions about your records. Wysa supports mental health with scripted safety. Dozee alerts families using its own hardware. KOSHA combines body and mind signals behind one rule-based escalation gate, free, with sharing off by default."

---

## 9. Limits of this research

- Desk research from public sources over a few hours. Web pages were read through an automated summariser, so re-open any link before quoting a number on a slide.
- Some sources are secondary (news or blog summaries of a study or regulation), notably the *Nature Medicine* triage study, the FDA guidance and the Fitbit API turn-down date. The STAT article on Ash is paywalled; only the visible portion was used.
- "Not found" in the comparison table reflects what public material states. Products change quickly; Google Health and ChatGPT Health in particular shipped major updates in 2026.
- Not covered: pricing for WHOOP/Oura memberships, Samsung Health, Indian elder-care services such as Emoha, and hospital-grade remote-monitoring vendors outside India.
- Nothing here is regulatory or medical advice.

---

## Sources

**Wearable + AI coach**
- [WHOOP Coach press release](https://www.whoop.com/ae/en/press-center/whoop-unveils-the-new-whoop-coach-powered-by-openai/)
- [Oura Advisor rollout — Business Wire](https://www.businesswire.com/news/home/20250331565896/en/Oura-Advisor-an-AI-powered-Personal-Health-Companion-Now-Rolling-Out-to-All-Oura-Members)
- [How we are building the personal health coach — Google Research](https://research.google/blog/how-we-are-building-the-personal-health-coach/)
- [The anatomy of a personal health agent — Google Research](https://research.google/blog/the-anatomy-of-a-personal-health-agent/) and [arXiv paper](https://arxiv.org/pdf/2508.20148)
- [Google Health app replaces Fitbit — 9to5Google](https://9to5google.com/2026/05/07/google-health-app-fitbit/)
- [Ultrahuman Ring Pro and Jade — IT Brief](https://itbrief.news/story/ultrahuman-unveils-ring-pro-jade-ai-health-coach)
- [Apple scales back AI health coach — 9to5Mac](https://9to5mac.com/2026/02/05/apple-reportedly-scales-back-plans-for-ai-powered-health-coach/)

**LLM health assistants**
- [Introducing ChatGPT Health — OpenAI](https://openai.com/index/introducing-chatgpt-health/)
- [ChatGPT Health under-triage study summary — iatroX](https://www.iatrox.com/blog/chatgpt-health-undertriage-52-percent-emergencies-nature-medicine-2026)
- [Copilot Health launch — Healthcare Brew](https://www.healthcare-brew.com/stories/2026/03/12/microsoft-launches-ai-platform-copilot-health)
- [Claude for Healthcare — The Hacker News](https://thehackernews.com/2026/01/anthropic-launches-claude-ai-for.html)
- [Amazon Health AI — Healthcare Dive](https://www.healthcaredive.com/news/amazon-one-medical-health-ai-assistant-chatbot/810235/)
- [August AI funding — Inc42](https://inc42.com/buzz/ai-health-companion-startup-august-ai-nets-3-mn-from-accel-claypond/)
- [OpenAI mental-health disclosures — TechCrunch](https://techcrunch.com/2025/10/27/openai-says-over-a-million-people-talk-to-chatgpt-about-suicide-weekly)

**Mental-health companions**
- [Wysa safety guardrails interview — MobiHealthNews](https://mobihealthnews.com/node/152108)
- [Wysa AI support page](https://www.wysa.com/ai-support)
- [Wysa crisis detection study](https://blogs.wysa.io/blog/wysa-news/ai-detects-82-of-mental-health-app-users-in-crisis-finds-wysas-global-study-released-on-the-role-of-ai-to-detect-and-manage-distress)
- [Woebot shutdown — Telehealth.org](https://telehealth.org/news/ai-psychotherapy-shutdown-what-woebots-exit-signals-for-clinicians/) and [MobiHealthNews](https://www.mobihealthnews.com/news/woebot-health-shutting-down-its-app)
- [Ash launch — Business Wire](https://www.businesswire.com/news/home/20250722566346/en/Slingshot-Launches-Ash-the-First-AI-Designed-for-Therapy) and [safety study coverage — STAT](https://www.statnews.com/2025/11/24/slingshot-ai-mental-health-chatbot-safety-study-results/)
- [Therabot trial — Dartmouth](https://tto.dartmouth.edu/news/2025/03/first-therapy-chatbot-trial-yields-mental-health-benefits)
- [Lyra AI — Business Wire](https://www.businesswire.com/news/home/20251014882130/en/Lyra-Health-Introduces-First-Clinical-Grade-AI-for-Mental-Health)
- [Headspace Ebb update — HLTH](https://hlth.com/insights/news/headspace-updates-ebb-ai-with-voice-mode-and-enhanced-memory-to-deepen-mental-health-support-2025-12-09)
- [Limbic Access Class IIa — Limbic](https://limbic.ai/blog/class-ii-a)
- [Dangers of AI in mental health care — Stanford HAI](https://hai.stanford.edu/news/exploring-the-dangers-of-ai-in-mental-health-care)

**Triage and AI + clinician**
- [How Ada's reasoning engine works — Ada](https://ada.com/help/how-does-adas-reasoning-engine-work)
- [Counsel Health Series A — Fierce Healthcare](https://www.fiercehealthcare.com/ai-and-machine-learning/counsel-health-raises-25m-series-rolls-out-consumer-chatbot)
- [Polaris constellation architecture — Hippocratic AI](https://hippocraticai.com/building-ai-for-healthcare-conversations-part-2/)
- [NEWS2 thresholds and triggers — Royal College of Physicians](https://www.rcp.ac.uk/media/2acdezkd/news2-chart-2_news-thresholds-and-triggers_0.pdf)

**Remote monitoring and caregiver alerts**
- [Dozee early warning system — India Med Today](https://indiamedtoday.com/aj-hospital-and-research-centre-elevates-patient-safety-standards-with-dozees-rpm-and-ews/)
- [Dozee Shravan — BioSpectrum India](https://biospectrumindia.com/news/100/25244/dozee-unveils-ai-powered-remote-parent-health-monitoring-service.html)
- [Apple hypertension notifications — MobiHealthNews](https://www.mobihealthnews.com/news/apple-receives-fda-nod-hypertension-notification-feature)
- [Apple Health Sharing — Apple Newsroom](https://www.apple.com/newsroom/2021/06/apple-advances-personal-health-by-introducing-secure-sharing-and-new-insights/)
- [Sensi.ai — Insight Partners](https://www.insightpartners.com/ideas/behind-the-investment-sensi-ai/)
- [ElliQ caregiver app](https://elliq.com/pages/elliq-app)
- [Medisafe Medfriend — Medisafe help centre](https://help-center.medisafe.com/en/articles/12413393-using-medisafe-on-different-devices-in-different-time-zones-use-medfriend-instead)

**Cautionary cases**
- [Mindstrong technology acquired by SonderMind — MedTech Dive](https://www.medtechdive.com/news/sondermind-acquires-mindstrong-technology-digital-mental-health/645794/)
- [Kintsugi closes — Behavioral Health Business](https://bhbusiness.com/2026/02/11/mental-health-voice-biomarker-kintsugi-closes-makes-all-technology-and-research-public/)

**Regulation**
- [FDA general wellness and CDS guidance updates — King & Spalding](https://www.kslaw.com/insights/articles/fda-updates-general-wellness-and-clinical-decision-support-guidance-documents)
- [FDA closes WHOOP warning letter — MobiHealthNews](https://www.mobihealthnews.com/news/fda-closes-warning-letter-whoop-blood-pressure-insights-feature)
- [CDSCO draft guidance on medical device software — India Briefing](https://india-briefing.com/news/cdsco-draft-guidance-medical-software-40691.html)
- [DPDP Rules 2025 — Hogan Lovells](https://ca.hoganlovells.com/en/publications/indias-digital-personal-data-protection-act-2023-brought-into-force-)
- [5 states restrict AI therapy chatbots in 2026 — Becker's](https://www.beckersbehavioralhealth.com/ai-2/5-states-restrict-ai-therapy-chatbots-in-2026/)

**India context and developer platforms**
- [ICMR-INDIAB estimates — Morung Express](https://morungexpress.com/315-mn-indians-suffer-from-hypertension-101-mn-are-diabetic-icmr-study)
- [Hypertension treatment cascade in India — Journal of Human Hypertension](https://pmc.ncbi.nlm.nih.gov/articles/PMC10156594)
- [ABDM crosses 93.95 crore ABHA accounts — GKToday](https://www.gktoday.in/ayushman-bharat-digital-mission-crosses-93-95-crore-health-accounts/)
- [Tele-MANAS call volumes — Digital Health News](https://www.digitalhealthnews.com/tele-manas-helpline-handles-over-24-lakh-calls-since-2022-launch-rti-reveals)
- [India wearables market 2025 — IDC](https://www.idc.com/resource-center/press-releases/india-wearables-market-fy2025/)
- [Google Fit migration FAQ — Android Developers](https://developer.android.com/health-and-fitness/health-connect/migration/fit/faq)
- [Fitbit Web API deprecation — Momentum](https://www.themomentum.ai/blog/fitbit-web-api-deprecation-google-health-migration)
