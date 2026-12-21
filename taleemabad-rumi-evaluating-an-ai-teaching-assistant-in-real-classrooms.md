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

# Taleemabad — Rumi: evaluating an AI teaching assistant in real classrooms

How Taleemabad evaluated Rumi, an open-source WhatsApp teaching assistant that gives teachers lesson plans, feedback on classroom recordings, and reading assessments, across the playbook's four levels — and the design choices behind each evaluation.

**Sector:** Education | **Product maturity:** Scaling | **Impact evidence:** Quasi-experimental | **Evaluation window:** 2025–2026, ongoing | **Last updated:** November 2026

#### How the product is expected to create value

**If** teachers get specific feedback on a recording of their own lesson — one concrete move to try in the next class — **then** they try that practice, and repeat and adapt it over time, **because** a recording lets feedback point to a particular moment in the lesson, and practices sustained over time are what improve children's reading and maths.

#### At a glance

<table data-search="false"><thead><tr><th></th><th></th></tr></thead><tbody><tr><td><strong>Organization</strong></td><td>Taleemabad: The City of Education Inc., a 501(c)(3) nonprofit in the United States, and Taleemabad Foundation, a section 42 company in Pakistan. Rumi's code is open source under the Apache 2.0 licence.</td></tr><tr><td><strong>What the tool does</strong></td><td>An open-source teaching assistant on WhatsApp: teachers get a curriculum-aligned lesson plan, send a classroom recording for feedback, or run a short reading assessment</td></tr><tr><td><strong>Primary user</strong></td><td>Teachers; human coaches and school leaders use it in supported observation cycles. Students benefit when teachers act on the feedback.</td></tr><tr><td><strong>Reach</strong></td><td>7,241 registered teachers, and 14,627 teacher accounts that have ever messaged Rumi, all-time as of 19 November 2026, everywhere Rumi runs except Islamabad <em>(platform analytics)</em>. Islamabad runs on a separate deployment that counts teachers differently; its programme reporting covers 3,518 primary teachers.</td></tr><tr><td><strong>Delivery channel</strong></td><td>WhatsApp</td></tr><tr><td><strong>Scope</strong></td><td>Rumi's three jobs — lesson plans, feedback on classroom recordings, and reading assessments. Student-outcome studies cover Taleemabad's wider programme of structured pedagogy, training, and coaching, and do not isolate Rumi's contribution.</td></tr><tr><td><strong>Service context</strong></td><td>Deployed through government and partner programmes in Pakistan, Tanzania, Kenya, Palestine, Sri Lanka, and Yemen. In supported observation cycles, AI feedback runs between visits from human coaches; Taleemabad estimates about US$0.35 per AI coaching session against roughly US$40 per in-person coaching visit in Pakistan. Teachers join in two ways: through partners that contract with Taleemabad, whose teachers are onboarded on WhatsApp, or through a public WhatsApp number that any teacher can use to sign up.</td></tr></tbody></table>

#### Evaluation coverage

|                   | L1 Model                                                                          | L2 Product                                                                 | L3 User                                                                                           | L4 Impact                                                                                               |
| ----------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **Depth**         | ● Substantive                                                                     | ● Substantive                                                              | ● Substantive                                                                                     | ◐ Partial                                                                                               |
| **Evidence base** | 12 lessons with human transcripts; 29 lessons scored by an expert (493 judgments) | 3,518 teachers in weekly reporting; 4-arm randomized product test underway | 339 schools randomized, AI-scored observation rubric; 3,432 teachers in an observational analysis | Wider programme: matched comparison of 68 schools; 2,243 children assessed in 2026, no comparison group |

***

## Level 1 — Model evaluation

> **Does the AI system perform as intended?** · [Level 1 →](https://eval.playbook.org.ai/model-behaviour/level-1-module-evaluation/overview)

**Decision problem.** Could each stage of the chain be trusted — speech recognition on noisy classroom audio, fair scoring of a lesson, feedback written and spoken correctly in the local language, lesson plans faithful to the textbook — and which model was right for each language and task?

**What they did.** Built a shared benchmark hub, with its own reference data, rubric, and failure analysis for each stage; by 17 November 2026 it tracked 22 tasks across six regions, with results for 15. Tests range from 22 speech systems on Urdu classroom audio to blind reviews of Kiswahili, Sindhi, and Arabic outputs by native speakers and practising teachers. Coverage also includes Punjabi feedback, Palestinian Arabic voice notes, and speech in isiZulu, isiXhosa, and Sesotho.

**What changed.** Model choice became specific to language and task: Taleemabad kept Soniox for Urdu speech and the better-performing writer for Sindhi lesson plans, and found that for Arabic, fixing the instructions and rendering mattered more than changing the writer. For Sindhi, where a public benchmark winner ranked fourth in real classrooms, the product is designed to ask a teacher to resend a recording rather than score a failed transcript — though the open model behind that safeguard is not yet switched on in production.

<details>

<summary>How they did it — methods, datasets, and metric choices</summary>

### Rubric and metrics

Each stage has its own measures. **Speech:** word errors and preservation of meaning, reported as both median lesson error and pooled error — a system that looks reasonable on a typical lesson can still fail badly by repeating phrases, and the pooled figure exposed it. **Coaching scores:** exact agreement with an expert's ratings, against a baseline that predicts her most common rating for each indicator. **Generated feedback:** blind ratings out of five by native-speaker reviewers. **Lesson plans:** an 18-check reviewer rubric, now at version 2.1, and weighted kappa for low-cost judges against a frontier-model reference. **Voice:** language quality, intelligibility, and delivery cost.

Several tests had targets set in advance. Reading-assessment scoring had to agree with graders on at least 90% of items, or be no worse than two graders agree with each other. The revised coaching rubric had to match coaches' levels exactly at least 51% of the time and within one level 85% of the time; a replay on 30 lessons met both (51.3% and 89.2%). A new lesson-plan scoring model had to beat the production model's agreement by at least 0.10 kappa; none did, so the production model was kept. The coaching-debrief study and the July–October analysis had pre-registered analysis plans, and the product test's decision rule was written down before it began.

### Golden dataset

The Urdu speech benchmark covers 12 Islamabad lessons — 320 minutes and 32,544 words. Its human reference was made by correcting Soniox's draft, which favours that engine, so Soniox is excluded from the ranked alternatives. The coaching benchmark uses 29 lessons scored by an instructional designer, giving 493 indicator-level judgments. Sindhi comparisons use real textbook material and classroom recordings. The annotation tool holds a balanced pool of 150 lesson plans — ten for each of Grades 1–5 in English, Urdu, and maths. Some comparisons use expert human judgments, while others use a model reference that still needs human validation.

### Scoring, error analysis, automation

On coaching scores, the leading model matched the expert's revised ratings on 71% of items (95% range 66–75%), against 59% for the baseline. This is agreement with one expert; a second independent rater is needed to establish human-to-human agreement. Where two people have scored the same work, human agreement is itself only moderate: two coaches scoring the same lesson independently reached weighted kappa 0.43, against 0.23 by chance (13 lesson pairs, October 2026). An August check found AI and coach scores matched on 91.6% of items across 735 observations, but coaches were editing a form the AI had pre-filled, and across 2,289 such forms they left 86% of the pre-filled scores unchanged. Taleemabad therefore treated 91.6% as an upper bound and, from late September 2026, moved coaches to a blank, evidence-first form. Repeat runs mattered too: one lesson-plan score moved from 64% to 77% on two identical runs, so those scores are now reported in bands and stored as the median of repeated runs. Judges are sometimes the same model as the one that produced the output; when they are, the prompts used to generate it are removed before judging, so as not to bias the judgment. The models saw transcripts only, and prompt elaboration, voting, and splitting the rubric into smaller calls produced no reliable improvement on unseen lessons.

In Tanzania, a Tanzanian reviewer rated the strongest Kiswahili writer 4.97 out of five against 4.06 for the production writer, on scripts from 15 lessons — one reviewer, and one generated script per lesson. The leading low-cost lesson-plan judge reached weighted kappa of 0.58 against the frontier reference (0.18 for the baseline); in Kenya, 0.66. For Urdu, none of the tested low-cost judges beat the baseline. For lesson plans, three models score each plan, and human reviewers resolve the checks where the models disagree, recording a reason. A manual check showed why that human step matters: on six English and Urdu lesson plans, the AI reviewer gave 78–95% where a person scoring against the same rubric gave 59–68%, mostly because errors such as garbled text or answers matched to the wrong question only show on the printed page.

Reading-assessment scoring has been checked recording by recording against trained audio graders, with 1,035 recordings scored by two graders, who agreed on 92.9% of items. On 1,931 recordings from 23 October to 17 November 2026, the AI agreed with graders on 87–96% of items in 13 of 15 tasks, and on seven tasks it was within three points of how often two graders agreed with each other. Letter sounds were the exception: 64.5% in English and 71.9% in Urdu, where two graders themselves agreed only 74–78%. The letter-sound task was redesigned in response. On-device models are in testing: on 18 labelled lessons, the first small-model scorers failed to beat a constant-rating baseline on seven audio-observable indicators, and a revised scorer's improvement after tuning on the same lessons is treated as a development result until tested on held-out lessons.

### Red-teaming

For one channel. In September 2026, Taleemabad red-teamed the classroom photos that teachers can add as evidence for lesson-plan scoring, using 23 crafted images. Instructions to the grader written in English were filtered out every time (12 of 12), but the same instructions written in Urdu mostly passed the filter (caught 2 of 9 times). None earned extra credit in 20 graded runs, but because the defences that held were not the ones the design relied on, the photo channel was kept off production. Broader misuse testing of the chat assistant has not yet been done.

### Alternatives considered, and tools

Twenty-two speech systems were compared for Urdu before **Soniox** was retained; the strongest alternative had a median lesson word-error rate of 31.3%. For Kiswahili voice, a **locally cloned voice** cost about US$14 per 1,000 voice notes against US$102 for the production voice, with language quality, intelligibility, and cost all entering the decision. For Sindhi, a blind comparison of four writers on eight sets of textbook photos supported **keeping the better-performing writer**, and checks for invented book text, incorrect answer keys, and script errors now accompany typesetting. Full inventory in the Tools section below.

</details>

***

## Level 2 — Product evaluation

> **Does the overall product engage and retain users?** · [Level 2 →](https://eval.playbook.org.ai/product-analytics/level-2-product-evaluation/overview)

**Decision problem.** Were teachers getting through the flow — recording a lesson, receiving feedback, and acting on it — and where did the coaching process stall?

**What they did.** Makes use and implementation visible to programme teams through a daily Routine Data Flow, analysed conversations where teachers hit errors, and from 19 October 2026 has run a four-arm randomized product test in Islamabad schools: a one-page teaching card, a revised coaching report, both, or neither.

**What changed.** Counting recordings proved incomplete: one teacher submitted 37 recordings and opened only two or three reports, slow or missing feedback was a recurring complaint, and 51.5% of 377 teachers who hit an error did not return. The revised report now names one move to try and looks for it in the next recording — one of the changes the product test is evaluating.

<details>

<summary>How they did it — instrumentation and changes made</summary>

### Metrics and instrumentation

The 19 November Islamabad brief, covering 12–18 November 2026, reported 1,579 of 3,518 primary teachers (about 45%) making or opening a lesson plan, and 1,604 AI-scored self-recordings. It distinguishes debriefs recorded from debriefs already evaluated for quality. Of 415 eligible coach visits created that week, 375 (90.4%) had a debrief sent to the teacher when checked on 19 November, reaching 351 teachers; 19 were awaiting the debrief and 21 awaiting review. These figures pool the experiment's groups and describe operational follow-through.

### Experimentation approach

Schools were drawn by lottery into the four arms; most treated schools switched on in a second wave on 24 October. The published decision rule is a gain of at least 0.25 standard deviations in recording frequency with no drop in instructional quality, and the test runs through 4 December 2026. Two other changes overlap with it — one group also receives a weekly usage report on WhatsApp, and from 2 November the schools with the teaching card also receive a topic-end exam-paper nudge — so group differences will be read with that in mind. Before this, a school-randomized test of two lesson-plan versions (374 schools, 2–16 October 2026) was called inconclusive.

### Why users weren't engaging

Interviews showed that counts of recordings and repeat use missed whether teachers read their feedback. In a review of about 8,800 WhatsApp messages from 377 teachers who had encountered an error, 51.5% did not return during the analysis window, and a repeated waiting message was a common lesson-plan failure. An independent EdTech Hub study in April 2025 — a survey of 160 teachers, expert review of 20 lesson plans, interviews, focus groups, and platform data — found that teachers valued the structure, curriculum alignment, and reduced planning burden, while reviewers saw a need for more flexibility and adaptation to classroom resources. Reported use did not always match platform records.

### Changes made

The revised coaching report, which names one move to try and looks for it in the next recording, and the one-page teaching card. The repeated waiting message turned out to be a technical error and is fixed. Feedback now arrives as a PDF report and a voice note: the report shows a teacher's progress across categories, and the voice note covers where the teacher did well and one area for improvement.

### Alternatives considered, and tools

None reported.

</details>

***

## Level 3 — User evaluation

> **Does the product change users' thoughts, feelings, knowledge and behaviour towards the development outcome?** · [Level 3 →](https://eval.playbook.org.ai/user-experience/level-3-user-evaluation/overview)

**Decision problem.** Does feedback change what happens in class — and can AI feedback do that on its own, or only alongside human coaches?

**What they did.** With Islamabad's Federal Directorate of Education, ran a school-randomized comparison from 20 April to 18 May 2026 across 339 government schools: AI feedback plus active human coaching (109 schools), AI feedback alone (111), and traditional in-person coaching (119). Outcomes were scored with an AI observation rubric.

**What changed.** The combined group scored higher on core lesson delivery — 85.3% against 82.4% under traditional coaching — but AI-only use was low, with about one in ten teachers submitting a recording and no measurable improvement. That shifted the question to how automated feedback can support teachers between human-coach visits, which the current product test pursues.

<details>

<summary>How they did it — measures and findings</summary>

### Outcome metrics

Core lesson-delivery score, where the difference was statistically significant in Taleemabad's internal analysis, and a broader practice score, where the difference (78.1% against 76.3%) was inconclusive. Both were scored with an AI observation rubric; independent analysis was pending in the evaluation report.

### Guardrail metrics and harm

Focus groups and interviews surfaced two concerns for teachers: some uploads reflected pressure from school leadership, and teachers raised concerns about being recorded and about delayed feedback. Taleemabad tracks harm in part. The July–October analysis read every recording for safeguarding: 166 incidents across 28,403 lessons (5.84 per 1,000; hitting described or threatened, 3.73 per 1,000), each reviewed by a person. In coaching, a recording too garbled to judge is marked "not assessed" rather than scored zero. An automatic safety classifier for chat is planned, not built.

### Methods and instruments

Three focus groups with 18 coaches and interviews with six teachers helped explain implementation. A later observational analysis covered 3,432 teachers and 28,403 recorded lessons in Islamabad from July to October 2026, including recordings by teachers and by visiting coaches.

### Findings

In the July–October analysis, teachers who used the AI coach between two human visits showed the largest improvement observed, while recording more often was not associated with faster improvement. Teachers were not randomly assigned to those usage patterns, so the analysis cannot establish the effect of recording frequency; it helped choose what to test next.

A separate pre-registered study of 907 coach debriefs with 817 teachers (October 2026) found that the skill a coach chose to work on improved slightly in the teacher's next recordings, by 0.06 of a rubric level (95% CI 0.02 to 0.10), against matched comparison lessons. A blinded check of whether teachers used the specific suggested practice found no uptake beyond a placebo comparison.

### Alternatives considered, and tools

None reported.

</details>

***

## Level 4 — Impact evaluation

> **Do users with access to the product improve development outcomes?** · [Level 4 →](https://eval.playbook.org.ai/social-impact/level-4-impact-evaluation/overview)

**Decision problem.** Do changes in teaching improve children's reading and maths — and can any gain be attributed to Rumi rather than to the wider programme around it?

**What they did.** Relies on evaluations of Taleemabad's wider programme of structured pedagogy, training, and coaching, none of which isolates Rumi: a November 2026 analysis of reading and maths assessments in 31 Islamabad schools, an independent matched comparison by CERP, and a randomized World Bank DIME pilot in Balochistan. A randomized evaluation in Tanzania is in design.

**What changed.** Evidence from 2024–2025 on children in rural households where Urdu is not the mother tongue fed into Rumi's lesson plans the following year, which now include more scaffolding.

<details>

<summary>How they did it — design, counterfactual, and outcomes</summary>

### Method, and why it was chosen

The field evaluations are led by external partners rather than by Taleemabad staff: CERP, appointed by the Ministry; the World Bank's DIME unit; and, in Tanzania, Dalberg through the Elimu Soko programme.

### Design and counterfactual

* **Islamabad assessments (November 2026 analysis)** — ASER rounds from August 2024, April 2025, and August 2026; the final round assessed 2,243 children in the same 31 schools, using a fresh sample rather than following the original pupils, and no untreated comparison group was assessed in 2026. Two headline approaches give different readings: against Rawalpindi's earlier growth, an advantage of 0.27 standard deviations (90% confidence interval 0.10 to 0.43), judged "inconclusive, leaning positive"; against the national ASER trend in the share reaching grade targets, −1.95 percentage points (−5.27 to +1.82), no clear evidence of improvement.
* **CERP's NIETE Phase II evaluation** — Islamabad against matched Rawalpindi schools: 68 schools, with about 2,580 children and 380 teachers per round. Programme schools scored 1.51 raw ASER points higher in English and 0.86 in maths (5% level), and 0.76 in Urdu (10% level) — score differences, not estimates of additional learning, with the English and Urdu differences narrowing across rounds.
* **World Bank DIME pilot, Balochistan** — 77 schools randomized across two districts: a 15-percentage-point improvement in Grade 2 maths in the short programme, varying results across subjects and grades, and no effects in Grade 4. The endline reached only 53% of the Grade 2–3 sample and 42% of Grade 4, amid operational and security disruptions.
* **Tanzania (in design)** — a randomized evaluation with the Elimu Soko programme and research partners Dalberg Research, Georgetown University, and the What Works Hub; as of 17 November 2026, the design and the treatment and comparison school lists were still being finalised.

### Outcome measures

Children's reading and maths, measured with ASER assessments, which place each child at a level in each subject — from recognizing letters to reading a story, and from recognizing numbers to division. A child is "on target" on reaching the level set for their grade: in Grade 1, reading words in English and Urdu and recognizing three-digit numbers; by Grade 5, reading a story in both languages and doing division. More frequent measurement is being developed through Jugnu's automated assessments: 194 children assessed so far. Its scoring has now been checked against trained graders (see Level 1), and a randomly drawn sample of children took the same timed test that trained assessors gave in Islamabad's August 2026 assessment: reading speed and sums came out level with the August results, while comprehension read lower (English story questions 19% correct, against 33%). This is not impact evidence, but it gives Taleemabad its own repeatable way to track children's learning over time.

### Pitfalls addressed

Taleemabad reports both Islamabad headline results together, because the two approaches change both the comparison and the outcome measure. Changes in test administration, scoring, and the transition between lower- and upper-grade tasks also affect comparability, particularly in maths. CERP's evaluation started after rollout, with no pre-programme baseline, and differences between locations limit attribution.

### Alternatives considered, and tools

Early Grade Reading and Mathematics Assessments (EGRA and EGMA) were considered; ASER was chosen because it is simpler to run.

</details>

***

#### Metrics, thresholds, and results

Taleemabad reports the measures behind each decision rather than a fixed list.

| Level          | Metric                                               | Threshold → Result                                                                                        | Why this metric                                     |
| -------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| L1             | Coaching-score agreement with an expert (29 lessons) | Pre-set: 80% → 71% (95% range 66–75%), against 59% for the baseline                                       | Tests whether AI scores can be trusted for coaching |
| L1 · guardrail | Failed transcripts are not scored (Sindhi)           | Design rule → built in, not yet switched on in production                                                 | Avoids scoring a teacher on missing evidence        |
| L2             | Recording frequency (product test)                   | Pre-set: gain of at least 0.25 SD → test runs to 4 December 2026                                          | The adoption measure in the product test            |
| L2 · guardrail | Instructional quality (product test)                 | Pre-set: no drop → test running                                                                           | The safeguard in the product test                   |
| L3             | Core lesson-delivery score (AI-scored)               | None set → 85.3% (AI plus coaching) against 82.4% (traditional coaching)                                  | More informative than upload volume                 |
| L4             | Children's reading and maths (wider programme)       | Grade-level ASER thresholds → +0.27 SD against Rawalpindi growth; −1.95 points against the national trend | Two counterfactuals, read together                  |

#### Time, Effort, and Cost

| Level | Timeline                                                                                  | Effort                   | Direct cost                                                                                                           |
| ----- | ----------------------------------------------------------------------------------------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| L1    | Jul 2026 – ongoing (core model team)                                                      | Not separable            | Small per run: US$0.04–5.58 to score 29 lessons, depending on the model; production scoring about US$0.026 per lesson |
| L2    | Oct 2026 – Dec 2026 (product test)                                                        | Not separable            | Not separable                                                                                                         |
| L3    | Apr 2026 – May 2026 (randomized comparison); Jul 2026 – Oct 2026 (observational analysis) | Not separable            | Not separable                                                                                                         |
| L4    | Aug 2024 – Aug 2026 (Islamabad assessment rounds)                                         | Led by external partners | Not separable                                                                                                         |

Evaluation effort sits across product, pedagogy, and engineering staff and has not been costed separately. The larger costs are human: professional transcribers, native-speaker reviewers, audio officers, and practising teachers. For comparison, delivery costs are about US$0.35 per AI coaching session and roughly US$40 per in-person coaching visit in Pakistan — product costs, not evaluation costs.

**Team composition.** Since July 2026, a core model team of five — a lead, three AI engineers, and a senior instructional designer who validates every result — has run the model benchmarks, alongside a standards-and-evals team; the two are merging into one evaluation function. Field evaluation also involves programme staff, coaches, and research partners.

<details>

<summary>Tools used</summary>

### Product stack

* **Base model** — Claude Opus 5; different models work better for different languages. · L1
* **Speech to text** — Soniox for Urdu; an older speech recogniser for Sindhi, with a benchmarked open model built in but not yet switched on. · L1
* **Text to speech** — ElevenLabs until autumn 2026; after a late-September blind comparison rated Soniox's voice higher on replies and coaching (4.5 against 3.6 out of 5) at about 86% lower cost, Taleemabad switched to Soniox from early October, though ElevenLabs was preferred on 9 of 11 lesson-plan voice notes. A locally cloned Kiswahili voice was also tested. · L1
* **Delivery integration** — WhatsApp. · L2

### Evaluation tooling

* **Annotation and labelling** — an in-house data annotation tool for lesson plans and coaching, with an 18-check lesson-plan reviewer rubric. · L1
* **Golden dataset management** — a shared benchmark hub with task-specific write-ups. · L1
* **Judge model** — three models score each lesson plan, with human reviewers resolving disagreements. Judges are either the same model as the base model or a different one; when the same, the generation prompts are removed before judging. · L1
* **Experiment platform** — school-level lottery assignment for product tests. · L2
* **Analysis** — AI readers for the July–October analysis (more than 8,300 subagents over about 51 hours). · L3
* **Dashboards and reporting** — the daily Routine Data Flow and weekly regional briefs. · L2

</details>

<details>

<summary>Donor and funder engagement</summary>

**Was evaluation required by a funder, and at which level?** Yes, in most regions, at the impact level. In Rawalpindi, the Prevail Fund supervises a repeated cross-sectional study across the district. In Islamabad, the federal government, which paid for the district-wide programme, commissioned CERP to run a quasi-experimental study. Taleemabad is also working with IPA to evaluate a foundational literacy and numeracy programme in public-sector preschools in Pakistan funded by the Vitol Foundation.

**Did evaluation evidence change the funding relationship?** Yes. The Mulago Foundation gave Taleemabad a surge grant after seeing the improvement in learning outcomes, and Rippleworks and Dovetail have funded Taleemabad as it scales across different regions.

Elimu Soko supports the Tanzania deployment and its evaluation planning, with research partners Dalberg Research, Georgetown University, and the What Works Hub. Taleemabad has also discussed an external quality-assurance review of early-grade lesson plans in Pakistan and Tanzania with Fab AI and IDinsight, to benchmark quality against an external rubric and find gaps in the internal reviewer.

</details>

<details>

<summary>Sources and reporting statement</summary>

**Sources.** A written case-study brief, a call with the Taleemabad team, and written communication.

**Relationship disclosure.** Taleemabad has received a grant from the Agency Fund, and has discussed an external quality-assurance scope with IDinsight. It has no relationship with the Center for Global Development.

**Reporting statement.** Guarantor: Sabeena Abbasi, CEO. Figures are dated to their own reporting periods, most recently 17–19 November 2026. Figures are self-reported by the organization. Taleemabad reviewed and verified this version for factual accuracy; editorial conclusions remain with the playbook authors.

**Limit.** This case study is not an audit. Figures have not been independently verified.

</details>
