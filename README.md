<div align="center">

# HerSignal

### No stigma, just support.

**A privacy-first, culturally sensitive women’s health companion that turns private concerns into clearer understanding and informed next steps.**

[Live prototype](https://hersignal31.vercel.app) · [Pitch deck](docs/pitch/HerSignal-pitch-deck.pptx) · [Business plan](docs/business-plan.md) · [Research & evidence](docs/research-and-evidence.md)

Global Challenge Lab 2026 · Health & Technology · Team NextDose

</div>

![HerSignal dashboard with Signal River and Ahed AI guidance](docs/screenshots/dashboard-overview.png)

## Product demo

https://github.com/user-attachments/assets/4749b2f2-0330-42aa-9f2d-bc7c58bff43c

**[▶ Open the fallback MP4](assets/demo/HerSignal-demo.mp4)** · 57 seconds · 720p

## What is HerSignal?

HerSignal is an AI-supported women’s health platform designed to help women recognise patterns earlier, understand what may deserve attention, and prepare for timely conversations with healthcare professionals.

The platform combines:

- **Ahed, an AI health assistant** for clear, personalised guidance and next-step support;
- menstrual, reproductive, symptom, mood, sleep, medication, breast-health, and life-stage tracking;
- explainable pattern rules that connect changes across time;
- a doctor-ready **Health Story** that turns fragmented records into a useful summary;
- preventive reminders for screening, pregnancy, and reproductive health; and
- a clinician portal for consent-based sharing and appointment workflows.

HerSignal is initially designed around the cultural and privacy needs of women in the Middle East, with a focused UAE pilot pathway.

## Why this matters

Many women are comfortable acknowledging a concern privately but still face embarrassment, stigma, fragmented information, or uncertainty about when to seek care.

A 2024 systematic review and meta-analysis covering 55 studies and 204,940 women reported pooled cervical-cancer screening uptake of **18.2% across Arab countries**. The same study identified lack of information, feeling healthy, fear, and embarrassment among reported barriers to screening ([Ahmed et al., *BMC Cancer*, 2024](https://link.springer.com/article/10.1186/s12885-024-13204-7)).

Team NextDose also conducted an exploratory survey of 42 women:

- **71.4%** felt personally comfortable discussing women’s health;
- only **9.5%** felt women’s health was openly discussed in their community; and
- **85.7%** reported often or sometimes struggling to find reliable information.

The survey is directional rather than population-representative. Its value is the contrast it reveals: personal comfort does not automatically create trusted access to information or care.

## From private signal to safe action

```mermaid
flowchart LR
    A["Capture<br/>cycles, symptoms, sleep, mood, life stage"] --> B["Secure<br/>private user workspace"]
    B --> C["Interpret<br/>explainable pattern rules"]
    C --> D["Summarise<br/>Health Story and reminders"]
    D --> E["Connect<br/>share with or book a clinician"]
    C --> F["Ahed<br/>clear, supportive guidance"]
    F --> D
```

The prototype uses a React and Vite interface with Supabase authentication. Explainable rules compare changes over time and highlight trends that may deserve attention. They do **not** make a medical diagnosis.

## Key product experiences

### 1. Capture body-aware health signals

Users can record bleeding, cycle context, pain, reproductive symptoms, mood, sleep, medication, breast changes, and other relevant signals without forcing every experience into a generic cycle tracker.

![Cycle and bleeding recording interface](docs/screenshots/cycle-recording.png)

![Reproductive symptoms and mood interface](docs/screenshots/reproductive-mood.png)

### 2. Connect patterns over time

The Signal River places changes on a timeline so recurring relationships—such as fatigue alongside poor sleep or symptoms around a cycle phase—become easier to recognise.

![Signal River showing connected health patterns](docs/screenshots/signal-river.png)

### 3. Turn records into a Health Story

HerSignal converts fragmented entries into a clear summary of concerns, timeline highlights, recurring patterns, and appointment preparation. Users stay in control of whether to share the result.

![Health Story summary](docs/screenshots/health-story.png)

### 4. Support different life stages

The product vision extends beyond cycle tracking to pregnancy, fertility, breast awareness, preventive screening, and other stage-specific needs.

![Maternal journey dashboard](docs/screenshots/maternal-journey.png)

### 5. Create a clinician-connected pathway

The specialist directory helps users discover highly rated regional experts and request a private consultation, creating a clearer pathway from private reflection to professional care.

![HerSignal directory of top-rated specialists in the Middle East](docs/screenshots/specialist-directory.png)

## Product principles

- **Privacy first:** sensitive records belong in a private user workspace.
- **Support without stigma:** language should be culturally sensitive, calm, and judgement-free.
- **Explain patterns, not diagnoses:** the product highlights context and possible warning signals without replacing clinical judgement.
- **User-controlled sharing:** health summaries should only move to a clinician when the user chooses.
- **Actionable clarity:** complex medical language is translated into understandable next steps.
- **Life-stage aware:** guidance adapts to cycle, fertility, pregnancy, screening, and other health contexts.

## Prototype technology

| Layer | Current direction |
|---|---|
| Experience | React + Vite responsive web interface |
| Identity & workspace | Supabase authentication and private user records |
| Guidance | Ahed AI assistant with safety-oriented, culturally sensitive responses |
| Interpretation | Explainable pattern rules across time-series health signals |
| Output | Health Story summaries, reminders, and clinician-ready views |
| Connection | Consent-based clinician sharing and booking workflows |

This repository is the public project showcase and demo pack for the Global Challenge Lab 2026 prototype.

## Business plan

HerSignal starts with a focused UAE pilot and expands through evidence, trust, and clinical partnerships.

| Area | Pilot approach |
|---|---|
| Initial users | Women in the UAE, beginning with privacy-sensitive teenage and young-adult users |
| Model | Free core tracking; paid specialist consultations; premium summaries and reminders |
| Channels | Social media, university partnerships, clinics, and women’s health communities |
| Partners | Licensed UAE gynaecologists, translators, clinics, payment providers, and privacy/security specialists |
| Funding ask | **US$100k–200k** for the pilot |
| 6–12 month priorities | User testing, specialist partnerships, privacy/legal review, MVP iteration, and UAE pilot delivery |

See the [full business-plan outline](docs/business-plan.md), including value propositions, rollout stages, key metrics, risks, and use of funds.

## Intended impact

HerSignal is designed to contribute to:

- earlier care-seeking for sensitive or persistent symptoms;
- improved health literacy and confidence;
- less shame around women’s health conversations;
- better-prepared patient–clinician discussions;
- **SDG 3:** Good Health and Well-being; and
- **SDG 5:** Gender Equality.

## Team NextDose

| Team member | Role | Institution | Contact |
|---|---|---|---|
| **Doha** | Clinical Product & Team Lead; Clinical Pharmacist | — | — |
| **Michael Agyei Yeboah** | Full-Stack MVP Lead | Kwame Nkrumah University of Science and Technology | [qwesimike9@gmail.com](mailto:qwesimike9@gmail.com) |
| **Xi Jin** | Product Design & MVP Lead | Imperial College London | [xj425@ic.ac.uk](mailto:xj425@ic.ac.uk) |
| **Shuyi Zou** | Research & Clinical Evidence Lead | Imperial College London | [ZoeyZou666888@gmail.com](mailto:ZoeyZou666888@gmail.com) |
| **Nour** | Product Design & Documentation Lead | Imperial College London | [nourkrizkallah@gmail.com](mailto:nourkrizkallah@gmail.com) |
| **Lisa** | Pitch & Communications Lead | Kwame Nkrumah University of Science and Technology | [lisatimbilla8@gmail.com](mailto:lisatimbilla8@gmail.com) |

## Repository guide

```text
.
├── assets/demo/                 # Full MP4 product demonstration
├── docs/pitch/                  # Global Challenge Lab pitch deck
├── docs/screenshots/            # Product and live-prototype visuals
├── docs/business-plan.md        # Pilot business-plan outline
├── docs/research-and-evidence.md
├── CONTRIBUTING.md
├── SECURITY.md
└── LICENSE
```

## Responsible-use notice

HerSignal is an early-stage prototype and is **not a medical device, diagnostic service, or emergency service**. Its guidance should not be used as a substitute for care from a qualified healthcare professional. If symptoms are severe, rapidly worsening, or urgent, seek immediate professional medical help.

No real patient data is included in this repository. Interface examples use demonstration data.

## Project status

**Functional prototype / pilot-stage concept.** The team is validating user needs, clinical pathways, privacy requirements, and product-market fit before any production healthcare deployment.

## Contributing and feedback

We welcome thoughtful feedback from women’s health professionals, researchers, privacy specialists, translators, community organisations, and product builders. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

Copyright © 2026 Team NextDose. All rights reserved. See [LICENSE](LICENSE).
