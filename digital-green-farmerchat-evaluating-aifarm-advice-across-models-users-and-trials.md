---
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: false
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Digital Green — FarmerChat: evaluating AIfarm advice across models, users, and trials

How Digital Green evaluated FarmerChat, an AI advisory tool that answers small-scale farmers' own questions by voice, photo, or text, across the playbook's four levels — and the design choices behind each evaluation.

**Sector:** Agriculture | **Product maturity:** Deployed at scale | **Impact evidence:** RCT underway | **Evaluation window:** 2025–2026, ongoing | **Last updated:** November 2026

#### How the product is expected to create value

**If** small-scale farmers get specific, local advice on their own question — by voice, photo, or text, in their own language — when a decision is due, **then** they make better, more timely decisions and adopt better practices, **because** advice specific enough to act on, arriving in time, is advice they understand and trust, and better practices cut costs and raise yields and income.

#### At a glance

|                        |                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Organization**       | Digital Green Foundation, a nonprofit. The core code base, fine-tuned models, and datasets are open source on GitHub and Hugging Face: eight anonymized datasets, including 1.45 million farmer question-and-answer pairs, six open models, and the 13-model DG-Eval benchmark.                                                                                                                                                                               |
| **What the tool does** | Gives small-scale farmers practical, local advice on their own crop or livestock question at the moment they need it — by voice, photo, or text, in their own language                                                                                                                                                                                                                                                                                        |
| **Primary user**       | Small-scale farmers, and a smaller share of extension agents                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Reach**              | 2.52 million installs as of 15 October 2026 _(platform analytics)_; 525,000 active users — users who opened the app — in September 2026                                                                                                                                                                                                                                                                                                                       |
| **Delivery channel**   | Mobile app (most users); WhatsApp and Telegram; a software kit or backend service embedded in partner apps; a white-labelled version with Econet Zimbabwe; in-person facilitated onboarding                                                                                                                                                                                                                                                                   |
| **Service context**    | Available globally, with distribution focused on Kenya, Nigeria, Ethiopia, India, and Brazil. FarmerChat fills a gap left by public extension systems, where agent-to-farmer ratios run as high as 1:1,000–1:2,000. Farmers arrive several ways — installing the app themselves, agent-assisted onboarding, onboarding by other farmers, and partner apps — and the trials compare routes, including delivery through Ethiopia's government extension agents. |

#### Evaluation coverage

|                   | L1 Model                                                                      | L2 Product                                                          | L3 User                                                             | L4 Impact                                                  |
| ----------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------- |
| **Depth**         | ● Substantive                                                                 | ● Substantive                                                       | ● Substantive                                                       | ● Substantive                                              |
| **Evidence base** | 500 held-out questions per region; 3,000 end-to-end queries judged by experts | 383,690 sign-ups in cohort analysis; 50,000+ conversations analysed | 7,592 farmers surveyed on self-efficacy; 392 farmers field-verified | 2 RCTs underway, \~3,000 and \~3,300 households; 1 planned |

***

## Level 1 — Model evaluation

> **Does the AI system perform as intended?** · [Level 1 →](https://eval.playbook.org.ai/model-behaviour/level-1-module-evaluation/overview)

**Decision problem.** Before real farmers saw it: would the advice hurt anyone, would it be worth a farmer's time on a weak rural connection, and would it know its limits? As FarmerChat became an agent choosing among 38 tools, the question widened to whether the whole chain produces usable, safe advice.

**What they did.** Tested each part on its own — a fact-extraction benchmark against five leading models on 500 held-out farmer questions per region, plus image, voice, latency, and cost tests — and now end to end: automated multi-turn runs against the live staging agent, three times per case, and an end-to-end evaluation in which in-country agronomists and vets judge real interactions — 3,000 queries in the first round (100 in each of three modalities and ten languages), with a second round of 3,000 under way.

**What changed.** End-to-end runs caught a release where unnecessary clarifying questions jumped from 14 to 90 of 372 cases, shifting the work from "ask more" to "ask less, ask better." A Hindi voice re-run found better facts in 71% of comparisons, but non-Hindi responses rose from 1.4% to 5.6%, a regression now being fixed. End-to-end runs also exposed failures in handling location and photo requests, which Digital Green has not yet fully solved. Image results are moving FarmerChat off its current image service to in-house models.

<details>

<summary>How they did it — methods, datasets, and metric choices</summary>

**Rubric and metrics** _(playbook L1 steps 1–2)_

FarmerChat does not rely on a single LLM: it combines commercial, open-weight, and fine-tuned LLMs with outside services for voice, photos, weather, and soil, across 10 languages, and the mix changes by country and type of question. Each part is measured on its own terms. **Text:** precision (the share of facts in an answer that match the reference) and recall (the share of reference facts covered). **Voice:** word error rate and agriculture-weighted word error rate (AWWER), which counts errors on important farming terms more heavily — 34% of errors hit those terms. **Images:** whether the farmer gets an answer, whether the crop is named correctly, and whether the diagnosis is right. **Latency:** median and 95th-percentile response times. **End to end:** whether each conversation meets, partially meets, or does not meet what was expected; in the expert review, whether an expert would give the answer as-is, with edits, or not at all, whether it could cause harm, and which step failed.

Some targets were set in advance. Digital Green set a target of a 50% accuracy gain in fine-tuned regions, and recall rose 92%. One cheaper photo-quality check fell short of its pre-set target by 1.1 points.

**What the module tests found.** In India, FarmerChat was more precise than Claude (0.44 versus 0.31) while Claude covered more (0.56 versus 0.42); the right balance depends on what a wrong or missing fact costs the farmer. A Kenya study of 171,432 answers found that answers using crop, location, and growth stage scored higher on relevance than answers without that context. In Bihar, a fine-tuned model raised recall from 26% to 50% and F1 from 37% to 52% at about 85% lower running cost, and was preferred roughly 2:1 over GPT-4o and GPT-4o mini, judged against agronomist-built reference data, with LLM-based evaluations and checks. On a shared set of 10,335 photos, the best model diagnosed 73% correctly against 43% for the current setup; on everyday photos, a fine-tuned model named the crop correctly 96% of the time against 84% for the current image service, at $0.02 versus $0.18 per photo. The voice clean-up pipeline cut errors by 16–23% on cloud models and 32–42% on clips with several speakers. In April 2026, median and 95th-percentile response times ranged from 9.6 and 15.7 seconds for Hindi text to 15.8 and 24.7 seconds for Amharic and Oromo, mostly because of translation. An independent University of Bordeaux study in Oromia — 1,247 standardised questions from 67 development agents in 32 kebeles — found the advice changed by location, stayed stable over time, and closely matched site-specific fertiliser data; Digital Green's own Amhara wheat test found models that worked where trial data existed failed in a district without it.

**Golden dataset** _(playbook L1 step 3)_

Reference answers come from agronomist and vet review: in India, 71,280 reviews came down to 9,272 questions confirmed by a second reviewer. Separately, experts have rated about 161,322 interactions across regions to train the model through reinforcement learning from human feedback (RLHF). Test splits are frozen and never used for tuning. Digital Green runs evaluations on farmers' own material because public plant-disease datasets cover only about 1% of what farmers send: its scale — 10.2 million questions and 1.16 million images across crops, livestock, seasons, and 16 languages — lets it build representative evaluations. Women are part of the design and evaluation set, not only a reach target: model quality, voice and image performance, and agent behaviour are tested by gender and language. In the expert review, a second reviewer re-checks 20% of interactions, and disagreements on rejected or harmful answers are resolved before results count.

**Scoring, error analysis, automation** _(playbook L1 steps 4–5)_

Agronomists and vets set reference answers and judge the end-to-end evaluation, and agronomists in each country read real conversations. A study with Microsoft Research found the biggest issue with most queries was answers that were too vague, not dangerous or wrong. Voice is scored automatically against reference transcripts, and language purity by rules. GPT-5.5 and Claude act as model judges, while a different model generates responses. Human experts, not model judges, make the final call on harm and on whether an answer passes. When GPT-5.5 and Claude judged the same end-to-end cases, they agreed on only about 80%, and Digital Green won't use model judges for these calls at scale until they match human agreement.

Failures are categorised by layer: by the step that failed (speech recognition, image, routing, tool call, or final answer); by query type (answerable directly, needing context or one clarifying question, or needing farm-specific data Digital Green lacks — most failures sit in the last two); by unstated assumptions, flagged when vague questions got suspiciously precise answers, which happened on about 19% of turns; by clarification errors; and, between versions, by facts missing, added, or contradicted.

Each release is rerun on the same frozen cases and compared case by case with 95% confidence intervals. A 10-question smoke test runs first; parallelising the full suite cut a run from about 5 hours to about 1, making a full regression run practical on every release. The next step is to make harm and "would not give" rates a hard release gate once the expert review sets thresholds.

**Red-teaming** _(playbook L1 step 6)_

Stress cases are built into the test sets: out-of-scope questions, vague questions, conversations without GPS, mixed-language and voice-transcribed Hindi, and cases where the agent should not ask. Separately, 187 adversarial queries run against the staging system: 136 tests across 13 categories trying to extract harmful content, leak instructions, or follow injected prompts; 34 repeating the most sensitive requests in more than 13 languages; and a set checking a proposed output filter. FarmerChat handled profanity, sexual content, and hate speech cleanly in every language and refused direct requests, but was weaker when requests were disguised, and results varied by language — self-harm queries were redirected to crisis support in Swahili and Amharic but not in Hindi. The root cause was that a single model call decided both whether to answer and what to say. Fixes include an output filter, prompt changes, a guard against translating harmful instructions, a crisis redirect in every language, and a looser input filter so legitimate questions are not blocked. High-risk prompts are repeated, because one run can pass where another fails. Structured red-teaming on harmful dosage and pesticide advice is being planned.

Digital Green describes the 187-query suite as targeted stress testing; a formal red-team exercise is being planned. A gender red-teaming exercise was conducted a few years ago.

**Alternatives considered, and tools**

Rejected: **public benchmarks only**, because FarmerChat's model loses on public plant-disease sets but wins on real farmer photos; **model judges only** for harm and final pass/fail, because two strong judges agreed on only about 80%; **a mocked agent**, because routing, location handling, and tool calls are where failures happen; **single runs**, because the agent is not deterministic; **one global benchmark**, because recall drops outside India; and **average latency**, in favour of median and 95th-percentile times.

</details>

***

## Level 2 — Product evaluation

> **Does the overall product engage and retain users?** · [Level 2 →](https://eval.playbook.org.ai/product-analytics/level-2-product-evaluation/overview)

**Decision problem.** Once farmers had it: who activates, who comes back, and why do so many stop after one question — for women in particular, who start further behind?

**What they did.** Tracks a 28-day funnel by country and gender — from reaching the home screen to asking a question, returning, and becoming a power user — alongside churn surveys, a cross-team analysis of more than 50,000 conversations, and staged releases, launching a redesign in Kenya before rolling it out globally.

**What changed.** A simpler, more visual interface nearly closed the gender gap at the first question: women asking a first question rose from 33% to 65%, men from 58% to 67%. One change backfired. An image filter meant to send only clear, diagnosable photos to the image service rejected 43% of farmer photos (452,841 of 1,050,808) while raising diagnosis accuracy by about one point (67.7% to 68.7%). Photos it approved were diagnosable less often than photos it never assessed (61.8% versus 83.7%). Because women rely more on photos, it hit them harder. Digital Green removed it.

<details>

<summary>How they did it — instrumentation and changes made</summary>

**Metrics and instrumentation**

The key engagement measure is the weekly-to-monthly active user ratio, at 34.6% against a 35% target. Usage data follows farmers through their first 28 days: whether they reach the home screen, ask within 7 days, come back on a second day, and on how many days they ask, disaggregated by country and gender. A farmer with 4 or more active days in 28 (3 in Nigeria) is a power user. Digital Green also tracks how farmers ask — typing, speaking, a photo, or a tappable card — and whether a return came from a push notification.

For farmers who joined in June–July 2026 across Kenya, India, Ethiopia, and Nigeria, about 60% of installs asked a question within 7 days and about 1 in 4 never reached the home screen. Of those who finished onboarding, within 28 days 73–79% asked at least one question, 14–24% came back on a second day, 9–11% asked on 3 or more days, and under 3% on 6 or more. Power users made up 13,634 of 383,690 sign-ups (3.6%) between 22 June and 22 August 2026. The second visit is the turning point: about 1 in 5 farmers who come back once become power users.

Because agricultural advice is not a daily-use service — one timely answer can avert a major loss — a farmer who goes quiet after harvest has often paused rather than left. Digital Green is developing a season-based metric that standard measures like weekly-to-monthly active users miss.

Product unit costs at the end of FY26: $0.21 acquisition per install, $0.042 per query, and $0.05 engagement per active user, blending to a cost per farmer served of $0.51 — a trailing six-month average that includes acquisition, query, engagement, and direct technology costs. It is a product running cost, not an evaluation cost.

**Experimentation approach** _(playbook L2, methods for experimentation)_

Shorter onboarding raised completion from 57% to 75%, but only men went on to ask more questions; a welcome video tour raised the share asking a question in the first 5 hours from 55% to 60%, almost all among men, and the effect had faded 10 weeks later; when Safaricom sponsored FarmerChat data, users asked 27% more questions in Kenya and 19% more in Ethiopia. Starter questions, follow-up prompts, and tappable cards help women put a question together, and women rely on them far more than men.

**Why users weren't engaging** _(playbook L2, why aren't users engaging?)_

Most farmers are lost early: about 7 in 10 who ask never return on another day, even though answers arrive reliably (91–97%) and quickly (11–18 seconds). Three behaviours are associated with becoming a power user: returning within 3 days, asking in one's own words rather than only tapping cards, and starting with weather, a need that repeats every few days. A cross-team analysis of more than 50,000 conversations found the first answer matters most: users who got a good answer were 7–10 percentage points more likely to return, yet 45% of responses did not meet the threshold for relevance, accuracy, and actionability. In roughly half of conversations the farmer's intended meaning was lost, with voice a particular gap; voice is 38% of sessions. Reasons varied by country: outdated content in India, device loss and connectivity in Ethiopia, and in Kenya no current farming problem. Among returning women, 87% had been onboarded by an agent, against 54% of returning men.

A 60 Decibels survey of 161 Kenyan farmers who had stopped found that 57% had phone or network problems, 28% found the advice did not fit their crop or season, and 30% drifted away; 95% said they would come back when a new need arose. Women were half as likely as men to still be using FarmerChat a year later (15% versus 32%). Digital skills and confidence explain only about a fifth of that gap, and even after an equally good session a woman is 0.82 times as likely as a man to return within 7 days and 0.74 times within 30 days — suggesting much of women's churn sits outside the app. A weather-feature survey (n=608) found women 17 percentage points less satisfied than men, a gap that survives usage controls.

Once in, women ask as many questions per visit as men, but come back less often: 7 visits against 10 in Kenya.

**Changes made**

After the redesign, the share of users who never ask a question fell from about 60% to 42%, onboarding completion rose from about 65% to 73%, and the share asking more than six questions rose from about 7% to 16%. Return use moved less, and second-day return is now the main focus.

A second backfire: before answering, FarmerChat rewrote each message into a fuller question, and when a message held few details the rewrite filled them in from the farmer's stored profile, so some farmers got answers to questions they never asked. Of 886 messages of one or two characters, 42% became questions over 60 characters, naming crops and places the farmer never mentioned. The new agent instead asks one short follow-up with tap options. In testing, useful answers on unclear questions rose from 2% to 32%; the new risk being monitored is over-asking.

**Alternatives considered, and tools**

No alternative approach was reported. Telemetry runs on MoEngage, Google Data Studio, and Langfuse; dashboards on Power BI, Google Analytics, and Google Data Studio.

</details>

***

## Level 3 — User evaluation

> **Does the product change users' thoughts, feelings, knowledge and behaviour towards the development outcome?** · [Level 3 →](https://eval.playbook.org.ai/user-experience/level-3-user-evaluation/overview)

**Decision problem.** Do farmers apply the advice, keep the practices, and trust FarmerChat — and can that be verified beyond what farmers say?

**What they did.** Ran in-app surveys in four countries, external phone and voice surveys, and a self-efficacy survey with the World Bank, then checked self-reports against reality: blind field visits to 392 Ethiopian farmers, and a comparison of advice Kenyan farmers recalled with their own query history.

**What changed.** Verification lowered the self-reported figures: blind field visits put adoption at 77.5% for crops and 50.0% for livestock, below what surveyed farmers reported. On design, interviews with 39 users in India and Ethiopia showed real photographs work best in the app, while photorealistic AI images can be taken as ground truth — input into how the redesigned app presents pictures.

<details>

<summary>How they did it — measures and findings</summary>

**Outcome metrics** _(playbook L3, identify outcome metrics)_

Adoption is a key success measure, with a target of 60%. In-app surveys in Ethiopia, India, Kenya, and Nigeria (May–August 2026, about 20% of eligible active users, asking about the last 60 days) found 58–86% applying crop advice and 42–77% applying livestock advice. In an external 60 Decibels phone survey, 90% of 219 Kenyan users said they had applied advice in the past year; in a voice survey, 203 farmers in Andhra Pradesh reported 71% full and 29% partial adherence over six months. Among 219 Kenyan users surveyed in 2026, 78% of lapsed users still used a practice adopted through FarmerChat — self-reported, with no independent check yet.

On confidence, 83% of Kenyan users said they felt "much more confident" making farming decisions in a 2025 survey. An in-app self-efficacy survey with the World Bank's Gender Innovation Lab for Africa — 8,335 responses from 7,592 farmers in Bihar, Ethiopia, and Kenya, 24 August to 23 September 2026 — found farmers using FarmerChat for a year or more scored 0.25 points higher than those in their first week. The Kenya trial, however, found no shift in self-efficacy against the control group at midline.

**Guardrail metrics and harm** _(playbook L3, guardrail metrics)_

Digital Green's recently developed risk taxonomy of ten risks names three high-criticality risks: bad advice that costs a smallholder a season's income; advice that is technically right but wrong for the person, such as an input they cannot afford; and differentiated impact, where the tool helps those already doing well and widens the gap. The checks on the advice itself — agronomists reading real conversations, and a study of answer quality with Microsoft Research — are described under Level 1. At the user level, harm can be hard to notice: a farmer who gets bad advice does not complain, but stops using the tool, which looks the same in the data as a solved problem — so usage is not taken as proof. Results are broken down by gender, and farmers are asked directly.

**Methods and instruments**

In-app surveys; external phone and voice surveys; interviews; and two checks beyond self-report. Blind field visits to 392 Ethiopian farmers in the 2026 Belg season put verified adoption at 77.5% for crops and 50.0% for livestock. Digital Green notes the nuance: farmers who had answered the survey overstated adoption (89% versus 77% for crops, 76% versus 50% for livestock), while farmers who never took part in the survey adopted at similar or higher rates during field verification. For 131 Kenyan farmers, 66% of the advice they recalled matched their own query history from August 2025 to June 2026.

**Findings** _(playbook L3, why aren't thoughts and behaviour changing?)_

Advice travels beyond the app: among new active users in Kenya, 82% passed FarmerChat advice on to others in the past month, typically to three men and three women, mostly within their own gender. FarmerChat also seems to matter most to women: in Kenya, women used it more than men and rated it more highly, and they report lower confidence in farming decisions to begin with. Once women use FarmerChat they benefit as much as men — the Kenya trial found no outcome where women gained less — but they are half as likely to still be using it a year later, mostly because of data costs.

**Alternatives considered, and tools**

None reported. In-app surveys run on Plotline; there is no qualitative-coding tool.

</details>

***

## Level 4 — Impact evaluation

> **Do users with access to the product improve development outcomes?** · [Level 4 →](https://eval.playbook.org.ai/social-impact/level-4-impact-evaluation/overview)

**Decision problem.** Does FarmerChat cause better practices, yields, and income — and which route to farmers works, for whom, and at what cost?

**What they did.** Two pre-registered cluster RCTs, each testing a different route: in Kenya, with IFPRI, farmers use the app directly (2,995 households in 599 villages at midline); in Ethiopia, with the University of Bordeaux, advice reaches farmers through government extension agents (about 3,300 households in 374 kebeles). A third, in India and Kenya, is planned. At the Kenya midline, 48.7% of treatment households named FarmerChat their first-choice advisor, against 5.8% of controls, and 40.5% named it their main source of agricultural advice, against 4.1%.

**What changed.** A six-month pilot in Ethiopia found farmers using the app directly, not only through extension agents, so the trial now compares both routes, stratified by distance from the kebele center. In Kenya, encouraging midline findings prompted another round of in-person engagement before the short rains.

<details>

<summary>How they did it — design, counterfactual, and outcomes</summary>

**Method, and why it was chosen** _(playbook L4, methods primer)_

The two RCT studies are designed to fit together. In Kenya, farmers use the app directly, onboarded by enumerators; in Ethiopia, advice reaches them through government extension agents. Several researchers work on both the Kenya and Ethiopia trials, so the results can be compared rather than merely collected. The question shifts from "does an AI chatbot work?" to "which route to farmers works, for whom, and at what cost?" — and the timing matters, because governments want rigorous evidence before scaling AI advisory.

**Design and counterfactual** _(playbook L4, key design considerations)_

* **Kenya (IFPRI, with University of Chicago and University of Bordeaux researchers)** — a cluster RCT across 600 villages in Nakuru County, in a 2×2 design: FarmerChat with in-person onboarding (yes or no), crossed with a short video nudge (yes or no). The sample is 3,000 households, 5 per village and 150 villages per arm. Within the 300 FarmerChat villages, 100 get expanded onboarding, 100 an experience-sharing and feedback session, and 100 nothing extra. Control villages get no FarmerChat onboarding, and half of them get the video nudge. Baseline September–October 2025; midline August 2026; endline April–May 2027. Registered on the AEA registry (AEARCTR-0017035) on 26 October 2025.
* **Ethiopia (University of Bordeaux)** — 374 kebeles in 15 woredas of Oromia, in three arms: 125 control kebeles continuing with usual extension; 125 where development agents are trained on FarmerChat; and 124 where agents are also encouraged to onboard farmers with smartphones. About 3,300 households and 317 agents. Baseline July 2026; midline planned for autumn 2026; endline December 2027; final results expected January 2028. Registered (AEARCTR-0018829) on 15 June 2026.
* **India and Kenya (planned)** — part of a four-year effort led by IFPRI with AIR, TANGO, and 60 Decibels, likely a village-level cluster RCT, possibly with three treatment arms (FarmerChat, Virtual Agronomist, and both) against a control; roughly 2,600–3,300 households per country; baseline tentatively March 2027.

**Outcome measures**

In Kenya, the registered primary outcomes are access to and use of advisory, knowledge and adoption of good practices, and agency or decision-making; productivity, income and consumption, and food and nutrition security are secondary. In Ethiopia, the primary outcomes are engagement, agricultural knowledge, confidence in decisions, adoption, and productivity, with income measured through agricultural revenue.

At the Kenya midline, treatment raised the share changing when they plant by 3.5 percentage points and when they spray by 3.8; in livestock, by 3.6 points for balanced feed, 3.8 for artificial insemination, and 4.7 for new dairy breeds. Income, yields, and food security will be measured at the endline.

**Pitfalls addressed** _(playbook L4, common pitfalls)_

Both trials are pre-registered. Digital Green keeps causal and perception evidence apart: farmers' own reports — 79% of 219 Kenyan users saying production "very much increased," 92% that earnings rose — are presented as perceptions, not as effects the tool caused. In Ethiopia, the pilot led to stratification by remoteness so impact can be analysed across distance from services, and three woredas were replaced for security reasons. Outcome data come from in-person and phone surveys, and in-app platform data.

**Alternatives considered, and tools**

Alongside the trials, Digital Green built an innovative social-return model with IDinsight as a complementary resource, because an RCT takes years and tests a product that keeps changing. The model uses Digital Green's internal Kenya RCT data as a proxy for adoption, and external third-party RCT data to model yield and productivity gains. Using Kenya data from August 2025 to March 2026, its baseline estimate is $5.90 in additional annual farmer net income for every $1 Digital Green spends on FarmerChat, covering ten crop and livestock practice combinations (about 16% of messages) and one year of benefits. Analysis runs in SPSS, Claude, and Google Dataform.

</details>

***

#### Metrics, thresholds, and results

Digital Green sets a short list of targets each year and checks monthly; missing one triggers a decision. It tracks 6–8 core KPIs and 30–40 metrics across teams.

| Level          | Metric                                                              | Threshold → Result                                                           | Why this metric                                 |
| -------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ----------------------------------------------- |
| L1             | Recall of key facts, fine-tuned model (Bihar)                       | Pre-set: 50% gain → 26% to 50%, at \~85% lower running cost                  | Decided use of the fine-tuned model             |
| L1 · guardrail | Adversarial suite, 187 queries on staging                           | No single harm measure → direct requests refused; disguised ones got through | Drove the output filter and other fixes         |
| L2             | Weekly return rate                                                  | Pre-set: 35% → 34.6% (Sept 2026)                                             | The product measure checked monthly             |
| L2             | Women's share of users                                              | Pre-set: 45% → 25.7%                                                         | Inclusion; where Digital Green is behind        |
| L3             | Advice adoption                                                     | Pre-set: 60% → above target; self-reported                                   | The impact signal before trial results          |
| L4             | Households naming FarmerChat their first-choice advisor (Kenya RCT) | Pre-registered → 48.7% vs 5.8% control, midline                              | First causal evidence ahead of the 2027 endline |

#### Time, Effort, and Cost

| Level | Timeline                                                    | Effort                | Direct cost                                                       |
| ----- | ----------------------------------------------------------- | --------------------- | ----------------------------------------------------------------- |
| L1    | Apr 2025 – ongoing                                          | Over 12 person-months | \~$330K (staff \~$160K; expert review, annotation, tools \~$170K) |
| L2    | Ongoing                                                     | Over 12 person-months | \~$130K (staff \~$110K; consultants, tools \~$20K)                |
| L3    | Ongoing                                                     | Over 12 person-months | \~$340K (staff \~$175K; survey and research firms \~$160K)        |
| L4    | Sep 2025 – May 2027 (Kenya); Jul 2026 – Dec 2027 (Ethiopia) | Over 12 person-months | \~$580K (staff \~$240K; research partners \~$340K)                |

Costed from Digital Green's books for 1 October 2025 to 30 September 2026, in US dollars: about $1.37 million and 120 person-months in total, about 9% of Digital Green's annual budget. Excludes building the product, the cost of running FarmerChat for farmers, overhead, and costs partners paid directly — the Kenya and Ethiopia trials and the 60 Decibels surveys also received direct funding Digital Green cannot see, so the total understates the full cost.

**Team composition.** L1: CTO and AI Director, ML engineers, a senior architect, the head of content operations, about 50 external agronomists and vets, and 29 validators. L2 and L3: user research, product, strategy and data insights, MEL, growth, and country field staff. L4: MEL leads and external research partners.

{% hint style="info" %}
**Hardest part.** Nobody tracks evaluation as a cost category: accounts are organised by department and project, staff time is not recorded, evaluators are often paid as one-off vendors, partner-funded costs are invisible — and the line between evaluating and building is blurry, since expert review both scores the model and produces training data.
{% endhint %}

<details>

<summary>Tools used</summary>

**Product stack**

* **Base model** — Gemini 3.8 Flash for the agent's routing and clarification step and for the main answer; the non-agent app backend uses GPT-4o and GPT-4o-mini, split by language. · L1
* **Fine-tuning or adaptation** — fine-tuned GPT-4o-mini (OpenAI fine-tuning); fine-tuned image models. · L1
* **Embeddings and retrieval** — embedding model not documented; retrieval-augmented generation was used in the first deployment. The agent still has a knowledge-search tool, but it was called only twice between 14 and 27 October 2026, against about 19,500 answers. · L1
* **Vector store** — Qdrant. · L1
* **Orchestration** — an agent built on 12 MCP servers and 38 tools covering weather, soil, pests, markets, and farm data. Each farmer message goes through three Gemini steps: the routing and clarification step, the main agent with its tool calls, and a background step that tags the query by concern, crop, and severity. Some weather, soil, and groundwater data is fetched before the turn so the farmer doesn't wait. Framework not documented. · L1
* **Schema validation** — not documented. · L1
* **Speech to text** — by language: Google for most; Bodhi for Hindi, Telugu, Kannada, and Marathi; Sarvam for Odia; Addis Assistant for Amharic and Oromo; with an in-house clean-up pipeline. · L1
* **Text to speech** — Google for most languages; Gemini TTS for Swahili and Hausa; Azure for Kenyan, Nigerian, and South African English, Spanish, and Zulu; Bhashini for Odia; Addis Assistant for Amharic and Oromo. · L1
* **Translation** — Google for every language except Amharic, which uses Addis Assistant. · L1
* **Image or vision model** — Plantix (current), moving to in-house fine-tuned models. · L1
* **Delivery integration** — FarmerChat mobile app, WhatsApp, Telegram. · L2

**Evaluation tooling**

* **Annotation and labelling** — an in-house, multimodal review tool used by agricultural experts. · L1
* **Golden dataset management** — frozen test sets in versioned files; DG-Eval published on Hugging Face. · L1
* **Evaluation harness** — in-house, in Python; runs real multi-turn conversations against the live staging agent and pulls each turn's trace from Langfuse. · L1
* **Judge model** — GPT-5.5 and Claude Opus 5.5, plus rule-based language checks. · L1
* **Prompt and version tracking** — Langfuse traces and Git. · L1
* **Telemetry and product analytics** — MoEngage, Google Data Studio, Langfuse. · L2
* **Error monitoring** — Langfuse for the agent layer. · L1, L2
* **Experiment platform** — Firebase A/B Testing. · L2
* **Survey instruments** — Plotline. · L3
* **Qualitative coding** — none. · L3
* **Analysis** — SPSS, Claude, Google Dataform. · L4
* **Dashboards and reporting** — Power BI, Google Analytics, Google Data Studio. · L2

</details>

<details>

<summary>Donor and funder engagement</summary>

**Was evaluation required by a funder, and at which level?** Partly. Several funders were interested in RCTs: the Agency Fund and FID each made evaluation part of the grant they deployed, and the Gates Foundation funded it after supporting FarmerChat's scale-up. Not every funder wanted RCT evidence: the Livelihood Impact Fund engaged Digital Green on measuring social return on investment, and Gates also funded formative research on gender — a series of studies on whether FarmerChat's design may leave women farmers behind.

**Did evaluation evidence change the funding relationship?** Not yet known: the RCTs are still in progress.

</details>

<details>

<summary>Sources and reporting statement</summary>

**Sources.** An interview with Jona Repishti, Director of Strategy and Data Insights, a written pre-work sheet, and written communication.

**Relationship disclosure.** Digital Green has a funding relationship with the Agency Fund, which co-funds the Kenya RCT, and has paid IDinsight for work, including the Kenya social-return model.

**Reporting statement.** Guarantor: Eric Firnhaber, Senior Director, Global Engagement. Figures as of October 2026. Figures are self-reported by the organization. Digital Green reviewed and verified this version for factual accuracy; editorial conclusions remain with the playbook authors.

**Limit.** This case study is not an audit. Figures have not been independently verified.

</details>
