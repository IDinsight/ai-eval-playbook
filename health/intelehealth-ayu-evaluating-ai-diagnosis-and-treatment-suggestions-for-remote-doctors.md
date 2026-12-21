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

# Intelehealth —  Ayu: evaluating AI diagnosis and treatment suggestions for remote doctors

How Intelehealth evaluated Ayu, an AI assistant that helps remote doctors with diagnosis and treatment planning in a telemedicine programme in rural India, across the playbook's four levels — and the design choices behind each evaluation.

**Health** | **Product maturity:** Pilot | **Impact evidence:** Observational | **Evaluation window:** 2025–2026, ongoing | **Last updated:** December 2026

#### How the product is expected to create value

**If** remote doctors get a complete, structured patient history plus a ranked shortlist of likely diagnoses and a draft treatment plan, **then** they diagnose correctly more often, prescribe more appropriately, and can see more patients or spend more time with each one, **because** a complete history and a shortlist reduce omissions and cognitive load when a shortage of doctors makes consultations rushed.

#### At a glance

|                        |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Organization**       | Intelehealth Inc., a 501(c)(3) nonprofit in the United States and a Section 8 company in India. Ayu is proprietary for now; Intelehealth intends to open-source it over time. Intelehealth's telemedicine platform is open source and recognized as a Digital Public Good.                                                                                                                                                                                                        |
| **What the tool does** | Helps the frontline health worker record a complete patient history, and gives the remote doctor a ranked top-five list of likely diagnoses with rationale and a draft treatment plan — medicines, tests, referral, and advice — every item of which the doctor must confirm                                                                                                                                                                                                      |
| **Primary user**       | Remote doctors. Health workers enter the history but never see the AI's suggestions, and neither do patients; patients benefit through the doctor's care.                                                                                                                                                                                                                                                                                                                         |
| **Reach**              | 5 doctors using the AI's suggestions across two programmes, in Maharashtra and Jharkhand, with suggestions generated and used in about 500 cases a month since going live in January 2026 _(platform and EHR data)_. A further 30 doctors used it in studies for two to three months.                                                                                                                                                                                             |
| **Delivery channel**   | An Android app for health workers and a web app for doctors, on Intelehealth's telemedicine platform; the diagnosis and treatment engines run as backend services.                                                                                                                                                                                                                                                                                                                |
| **Scope**              | Ayu's diagnosis and treatment suggestions for doctors — not Intelehealth's wider telemedicine platform. Research tracks on other diagnosis and dosage engines are covered where they were evaluated. The planned trial evaluates the Ayu platform as a whole package, including structured history-taking and patient reminders, so it will not isolate the AI's specific contribution to improving patient outcomes.                                                             |
| **Service context**    | Embedded in the Nashik Arogya Sampada programme, which serves about 296,000 people in 28 tribal villages in Maharashtra and has seen 17,000 patients to date, with a pilot in Lohardaga district, Jharkhand (Arogyapath). The constraint is doctor supply: community health workers take a structured history on a mobile app, and a remote doctor reviews it with the AI's suggestions. The doctor confirms every item; the AI supports the doctor rather than replacing anyone. |

#### Evaluation coverage

|                   | L1 Model                                                                                             | L2 Product                                | L3 User                                                                                                 | L4 Impact                                                                             |
| ----------------- | ---------------------------------------------------------------------------------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| **Depth**         | ● Substantive                                                                                        | ● Substantive                             | ● Substantive                                                                                           | ◐ Partial                                                                             |
| **Evidence base** | 1,000 unseen real case records in the diagnosis benchmark; 140 bridge-test cases, real and synthetic | 2 doctors; 600 live consultations audited | 20 clinicians in a randomized vignette study (1,000 cases); interviews with study and programme doctors | Cluster RCT planned across 30 health centres; about 2,640 consultations to be audited |

***

## Level 1 — Model evaluation

> **Does the AI system perform as intended?** · [Level 1 →](https://eval.playbook.org.ai/model-behaviour/level-1-module-evaluation/overview)

**Decision problem.** Before doctors relied on it in live consultations, was the AI accurate enough on real local cases, and safe enough — and which model and engine should run it, at what cost?

**What they did.** Benchmarked 16 models on records from the Nashik programme — 266 cases to optimise prompts and 1,000 unseen cases to evaluate them — with clinicians and model judges scoring; bench-tested treatment plans on 73 curated cases; and ran a failure-mode analysis in which clinical, technical, and business teams scored 133 ways the system could fail.

**What changed.** Every critical patient-safety failure mode had to be fixed before go-live, so a mitigation sprint added input checks, removal of personal health information, mandatory allergy and current-medication context, a standard medicine dictionary, and a stronger warning against over-trusting the AI, with the top five diagnoses shown with equal weight. Testing also moved dosing from an LLM to a tabular machine-learning model, because LLMs invented doses, and has moved diagnosis to a knowledge graph, because LLM answers varied from run to run.

<details>

<summary>How they did it — methods, datasets, and metric choices</summary>

**Rubric and metrics** _(playbook L1 steps 1–2)_

Diagnosis is scored by how often the correct diagnosis ranks first or in the top five, and by mean reciprocal rank. Treatment plans are scored field by field — medicine name, dose, strength, frequency, and route — and medicines with the Medication Appropriateness Index, a 10-item weighted index where lower is better. Other measures include a hallucination scale from 0 to 5 and a 13-domain rubric covering everything from case quality to reliability. Each failure mode is given a risk score combining severity, occurrence, and detectability, with 60 or above treated as critical.

Targets exist for most measures: top-five accuracy of at least 95%, top-one of at least 70%, and unsafe outputs of 3% or less, with higher targets on the roadmap. The failure-mode risk thresholds were fixed in October 2025, before any scoring.

**Golden dataset** _(playbook L1 step 3)_

All core test sets are real records: 266 cases for prompt optimisation; 1,000 unseen cases for evaluation, each with a single diagnosis and excluding cases that depend on an image; 73 cases for treatment plans; 500 multimodal dermatology cases; and, for the dosage model, 27,348 cleaned prescription records from 7,152 patients. Only the 140-case bridge test, used to check prompt changes before release, mixes real and synthetic cases.

**Scoring, error analysis, automation** _(playbook L1 steps 4–5)_

Clinicians act as judges for the model leaderboard and treatment scoring, and a single doctor scored all 600 cases in the Nashik field study, re-scoring an 80-case subsample to check the consistency of their own scoring. Gemini 2.5 Flash, then a production model, also judged the initial 1,000-case evaluation. Intelehealth has since moved to Gemini 3.5 and 3.8 Flash as judges, and plans to add a DeepSeek judge so the ensemble is not tied to one model family. Before any model judge is used unsupervised, it must agree with humans more than 85% of the time.

In the Nashik field study, human evaluators scored 600 live cases just after go-live. They found no fabricated content, but only 68.6% of LLM-suggested medicines were fully correct, against a target of 85%, and about 31% of cases had at least one suggested drug that was not indicated — suggestions a doctor must confirm before anything is prescribed. Wrong medicine names were the most common error, at 26% of medicines, ahead of duration (3.4%), dose (2.8%), and frequency (2.7%). Failures are grouped by process step and category: medication safety carried the highest mean risk score (63), and recurring patterns included missing context such as pregnancy, blind spots when patients had several conditions, and under-weighting of conditions common locally.

When an LLM judge later scored the same go-live outputs on the same 600 cases, the picture changed sharply: 53.5% of medicines were fully correct rather than 68.6%, and 78.5% of cases had a non-indicated drug rather than 31%. Intelehealth describes the LLM judge as stricter than its human evaluators. The gap is a finding in itself: the choice of judge alone moved a headline safety figure by more than 40 points, so results are only comparable when the same judge scores both.

Intelehealth has since built a deterministic dosage calculator, separate from the LLM and trained on real prescriptions, with safety checks on contraindications (for example, ensuring a pregnant woman receives no medicines that are harmful in pregnancy), maximum dose by age, and drug-to-drug interactions, on the view that models alone are not reliable enough for choosing medicine combinations and doses. Scored by the same LLM judge on the same 600 cases, the improved engine raised medicines fully correct from 53.5% to 78.7%, still short of the 85% target; cut cases with a non-indicated drug from 78.5% to 10.1%; and cut cases with a wrong medicine name from 38.5% to 11.2%.

Every change carries acceptance criteria, followed by regression and sanity testing and a backup before release; prompt changes go through the bridge test with clinical sign-off, and the failure-mode register is kept up to date.

**Red-teaming** _(playbook L1 step 6)_

The failure-mode analysis served as a structured stress test, with about 25 staff across clinical, technical, and business teams brainstorming ways the system could fail. Separately, a production doctor ran more than 50 practice cases on the test server in November 2025 and found four clusters of problems: ignored demographics; omissions common in India, such as polycystic ovary disease, pregnancy, thyroid conditions, and urinary infections; wrong doses or unavailable brands; and blank outputs. Acceptance tests included 20 cases containing personal health information and 10 malformed requests.

**Alternatives considered, and tools**

Medically fine-tuned LLMs, reasoning models, and reinforcement learning gave **no accuracy gain over prompt optimisation**. **GPT-4.1** was dropped after the weakest results on the 266-case set (53.7% top-one) at high cost, and **Llama 4** was favoured for the data control that government buyers prefer. For dosing, **TabPFN** was more accurate than **LightGBM** on every target (4.3 points on average) but LightGBM is faster, smaller, and easier to explain, so the team uses TabPFN only where it gains at least four points. A retrieval-based dosage engine, grounded in in-house guidelines, was added to give treatment plans more context and make doses more consistent. For diagnosis, a **knowledge graph** gives the same answer to the same input, with an evidence trail and grounding; top-one accuracy rose from about 78% with a pure LLM to 81.9% with the knowledge graph and 86% with an added re-ranker, on held-out cases. Full inventory in the Tools section below.

</details>

***

## Level 2 — Product evaluation

> **Does the overall product engage and retain users?** · [Level 2 →](https://eval.playbook.org.ai/product-analytics/level-2-product-evaluation/overview)

**Decision problem.** Once live, did doctors actually use the suggestions, were the treatment suggestions safe and deliverable with local medicines, and did consultations get faster?

**What they did.** Tracks diagnosis and medicine uptake and time to final diagnosis from platform timestamps, logs every prompt, output, and response time live, and audited 600 consecutive live AI-assisted consultations in Nashik in March and April 2026.

**What changed.** After the Nashik study, Intelehealth limited suggested medicines to the facility's essential drug list, fixed a bug in which a second diagnosis overwrote the treatment plan, and added dosing by weight and age. Early system failures and slow responses, when doctors finished without the AI's suggestions, were fixed, and completion is now nearly 100%.

<details>

<summary>How they did it — instrumentation and changes made</summary>

**Metrics and instrumentation**

In Nashik, 91.5% of cases used an AI diagnosis, against a target of 65%. Consultations were about 45% shorter than a March 2025 baseline — 11.91 minutes down to 6.60 — a computed, uncontrolled comparison. Other measures include acceptance and provider trust. Live monitoring logs every prompt, output, token count, and response time, with alerts on latency and system health.

**Experimentation approach** _(playbook L2, methods for experimentation)_

No formal A/B testing; Intelehealth compared approaches one after another, for both the diagnosis and treatment engines.

**Why users weren't engaging** _(playbook L2, why aren't users engaging?)_

Intelehealth reports no drop-off, because the suggestions are an assist that the doctor can override. In the early days, suggestions sometimes failed to generate because of system issues or slow responses, and doctors completed the workflow without them.

**Changes made**

Restricting medicines to the essential drug list, fixing the multi-diagnosis bug, adding weight- and age-based dosing, and multi-diagnosis reasoning.

**Alternatives considered, and tools**

None reported.

</details>

***

## Level 3 — User evaluation

> **Does the product change users' thoughts, feelings, knowledge and behaviour towards the development outcome?** · [Level 3 →](https://eval.playbook.org.ai/user-experience/level-3-user-evaluation/overview)

**Decision problem.** Does the AI make doctors more accurate and faster — and do they keep their own judgment rather than rubber-stamping its suggestions?

**What they did.** Ran a randomized, matched-pair evaluation in which 20 clinicians in 10 pairs diagnosed 1,000 past cases, drawn from the records of 50,000 patients, each case seen once with the AI and once without; interviewed the clinicians and the Nashik doctors; and analyzed product records of which suggestions doctors select or override.

**What changed.** In the vignette study, doctors' diagnostic accuracy rose from 68.5% without the AI to 81.7% with it, and consultations were 47% shorter. In Nashik, doctors modified rather than rubber-stamped its output: 82.7% chose a diagnosis from the AI's list, but only 19.9% of prescriptions were taken unchanged. The study's call for testing in the field, with better local context, led to the live Nashik evaluation.

<details>

<summary>How they did it — measures and findings</summary>

**Outcome metrics** _(playbook L3, identify outcome metrics)_

Clinicians' diagnostic accuracy against ground truth, with and without the AI, and time from case start to submission. The study was sized to detect a 15-point gain in accuracy — assuming 80% without the AI and 95% with it — at 80% power and the 5% significance level. Doctors' accuracy rose from 68.5% without the AI to 81.7% with it, a gain of 13.2 points (p < 0.001).

In the same study, doctors' final prescriptions — counting what they chose, not only what Ayu suggested — scored a mean Medication Appropriateness Index of 3.06 with Ayu against 4.16 without it, about 26% better (lower is better).

**Guardrail metrics and harm** _(playbook L3, guardrail metrics)_

The main risk to users is automation bias — doctors over-trusting the top-ranked diagnosis. Targets are set (incorrect AI advice followed in no more than 10–15% of cases; incorrect advice overridden at least 85% of the time; correct advice ignored no more than 20%) but not yet reported. For now, detection rests on mandatory sign-off by the doctor and periodic audits of prescribing quality.

**Methods and instruments**

In-depth interviews with the 20 clinicians in the 1,000-case vignette study; key-informant interviews with the two Nashik doctors and programme staff during the audit of live cases; and selection and override data from the application's back-end logs.

**Findings** _(playbook L3, why aren't thoughts and behaviour changing?)_

Clinicians said the AI broadened their differential, validated their reasoning, and boosted their confidence while leaving control with them; some described it as a "cognitive co-pilot" that reminds them of diagnoses they skip or forget. Doctors valued its suggested follow-up questions, and asked it to give more weight to their own free-text notes.

**Alternatives considered, and tools**

None reported.

</details>

***

## Level 4 — Impact evaluation

> **Do users with access to the product improve development outcomes?** · [Level 4 →](https://eval.playbook.org.ai/social-impact/level-4-impact-evaluation/overview)

**Decision problem.** Does better diagnosis and prescribing lead to better health for patients — the link Intelehealth is least sure of?

**What they did.** Plans to measure patient health outcomes for six clinical conditions in a field trial in which medical officers use Ayu during outpatient consultations at primary health centres. SAKSHAMA, a two-arm cluster randomized trial with WHO and Johns Hopkins University across 30 primary health centres, is due to pilot in December 2026 and begin in February 2027.

**What changed.** Because patients never use the AI directly, the trial will test whether its help with diagnosis and treatment plans improves their health. Intelehealth will also launch an AI chatbot that reminds patients about their treatment, to reinforce adherence.

<details>

<summary>How they did it — design, counterfactual, and outcomes</summary>

**Method, and why it was chosen** _(playbook L4, methods primer)_

A hybrid effectiveness–implementation trial, because Ayu had been used in telemedicine but not in a physical clinic, so both its effect and its implementation needed testing; and mixed methods, because its benefits are only fully captured by qualitative and quantitative evidence together.

**Design and counterfactual** _(playbook L4, key design considerations)_

The unit is the primary health centre, with 15 per arm, stratified by tribal status, and about 2,640 audited consultations — 70 per facility plus 25% for attrition, with the final sample still under consideration. Health centres in one arm get Ayu: the structured digital history and summary, with AI-suggested diagnosis and treatment, plus reminders for medicines, tests, and follow-up. The other arm gets standard care, with verbal histories and no follow-up. The trial is powered at 80% to detect a two-point change in the Medication Appropriateness Index and a 20-percentage-point improvement in diagnostic accuracy.

**Outcome measures**

Primary: diagnostic accuracy, prescribing appropriateness, and patient outcomes for the six conditions, with cases scored by a double-blinded audit by an external panel with no Intelehealth affiliation. Secondary: acceptability and adoption, efficiency, fidelity, and cost-effectiveness — cost per correctly diagnosed case. Data will come from blinded physician audits of health-record encounters, platform logs, time-and-motion observation, 30–40 interviews structured on the Technology Acceptance Model and the Theoretical Framework of Acceptability, surveys, and cost data.

**Pitfalls addressed** _(playbook L4, common pitfalls)_

The analysis model, sample-size formula, and a per-protocol sensitivity analysis are written down in advance, and the trial is to be registered on the Clinical Trials Registry – India, with Johns Hopkins ethics approval planned. Because the comparison is between the whole Ayu package and standard care, the trial will not separate the AI's specific contribution to improving patient outcomes from structured history-taking and reminders.

**Alternatives considered, and tools**

Two earlier designs were set aside. A three-arm trial — Ayu with AI, Ayu without AI, and standard care — would have separated the effect of Ayu's history-taking from its AI suggestions, which Intelehealth judged not meaningful, since the two work together. A two-arm design covering every health issue would not isolate Ayu's impact, because most primary care conditions are self-limiting — they resolve with little or no medical intervention. The current design focuses on six conditions chosen for their public health importance and because they are not self-limiting, so the effect of the prescribed treatment plan can be measured.

</details>

***

#### Metrics, thresholds, and results

Intelehealth tracks about 20 metrics across diagnosis, treatment, investigations, and system performance.

| Level          | Metric                                                                   | Threshold → Result                                                                                     | Why this metric                             |
| -------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------- |
| L1             | Top-five diagnosis accuracy                                              | Target: 95% or more → 95% (Llama 4, 1,000 unseen cases); 97% (knowledge graph); 92.9% (vignette study) | Decided which model and engine to run       |
| L1 · guardrail | Critical failure modes closed before go-live                             | Pre-set: all patient-safety items → all addressed in the mitigation sprint                             | The go-live rule                            |
| L2             | Adoption: cases using an AI diagnosis                                    | Target: 65% or more → 91.5%                                                                            | Whether doctors use it at all               |
| L3             | Clinicians' diagnostic accuracy with and without the AI (vignette study) | Powered to detect a 15-point gain → 68.5% to 81.7% (p < 0.001)                                         | Decided the move from vignettes to live use |
| L3 · guardrail | Automation bias: incorrect AI advice followed                            | Target: 10–15% or less → not yet reported                                                              | Guards against over-trust                   |
| L4             | Diagnostic accuracy and prescribing appropriateness (planned trial)      | Pre-specified: +20 points in diagnostic accuracy; a two-point MAI change → trial not started           | The trial's primary outcomes                |

#### Time, Effort, and Cost

| Level        | Timeline                                                                 | Effort                         | Direct cost                  |
| ------------ | ------------------------------------------------------------------------ | ------------------------------ | ---------------------------- |
| L1           | Dec 2025 – Feb 2026, including the model benchmarking and vignette study | 3–12 person-months             | About US$100,000             |
| L2 and L3    | Mar 2026 – May 2026                                                      | More than 12 person-months     | About US$150,000             |
| L4 (planned) | Feb 2027 – Jul 2027                                                      | 3–12 person-months (estimated) | About US$200,000 (estimated) |

US dollars, 2025 and 2026. By function, about 60% of the effort is clinical, 20% technical, and 20% monitoring, learning, and evaluation. Evaluation costs only, excluding building the product. All partner-funded, with funding tied to milestones and outcomes rather than to spending categories.

**Team composition.** Physicians and clinical leads for ground truth, judging, and the failure-mode analysis; community health workers and programme managers on workflow risks and data capture; AI research, engineering, operations, and data teams; a monitoring, learning, and evaluation team; leadership on funding, regulation, and partner risk; and doctors giving user feedback.

{% hint style="info" %}
**Hardest part.** Clinician time for ground truth — core test sets rest on one or two clinicians, and the roadmap calls for 2,500-case sets with consensus review across raters. Also upstream data quality, since the model can only reason from what the health worker records; evaluator reliability; local practice that does not always match the gold standard; and noise in real records, such as bottle volumes recorded as children's doses.
{% endhint %}

<details>

<summary>Tools used</summary>

**Product stack**

* **Base model** — Llama 4 Maverick 17B-128E and MedGemma-27B-it, as open weights on the India AI stack. · L1, L2, L3
* **Fine-tuning or adaptation** — prompt optimisation with DSPy and MIPROv2, with in-context lists of India-specific diagnoses and medicines; MedGemma-27B-it optimised to fp8 weights for better latency and throughput, with deterministic engines and tools. · L1, L2, L3
* **Embeddings and retrieval** — MiniLM embeddings for retrieval over a curated knowledge base indexed to ICD-11; a knowledge graph with a re-ranker, built from about 10,000 encounters covering about 330 diagnoses, in research. · L1, L2, L3
* **Vector store or database** — OpenMRS, MongoDB, and Postgres. · L1, L2, L3, L4
* **Schema validation** — backend API contracts and JSON validation. · L1
* **Speech to text / text to speech** — in development, with Jatayu and Gemini Flash. · L1, L4
* **Translation** — prescription translation, piloted with Ekal using Sarvam AI; Gemini models are also being evaluated, with an in-house clinical coding glossary. · L1, L2, L3, L4
* **Image or vision model** — MedGemma-27B for pre-annotating the dermatology dataset. · L1, L2, L3, L4
* **Delivery integration** — Intelehealth's Android app for health workers and web app for doctors. · L2, L3, L4

**Evaluation tooling**

* **Annotation and labelling** — Intelehealth's annotation platform; KoBo Toolbox in Nashik. · L1, L2, L3, L4
* **Golden dataset management** — the annotation platform, with a dataset description template. · L1, L2, L3, L4
* **Evaluation harness** — built in-house. · L1, L2, L3, L4
* **Judge model** — Gemini 2.5 Flash for the initial 1,000-case evaluation experiments, since replaced by Gemini 3.5 and 3.8 Flash, with a DeepSeek judge planned to form an ensemble across model families; MedGemma-27B and Gemini Flash for dermatology pre-annotation. · L1, L2, L3, L4
* **Prompt and version tracking** — Langfuse and MLflow. · L1, L2, L3, L4
* **Telemetry and product analytics** — Langfuse, MLflow, ELK, and health-record logs. · L1, L2
* **Error monitoring** — ELK and API health checks. · L1, L2
* **Experiment platform** — none. · L2
* **Survey instruments** — KoBo Toolbox. · L3, L4
* **Qualitative coding** — Claude. · L3, L4
* **Analysis** — Excel for failure-mode scoring; Python for the dosage models; the annotation and verification platform; ELK. · L1, L2, L3, L4
* **Dashboards and reporting** — Kibana. · L2, L3, L4

</details>

<details>

<summary>Donor and funder engagement</summary>

**Was evaluation required by a funder, and at which level?** Yes. Some funders required evaluation as a specific milestone, and a separate grant was dedicated to evaluation work: building health benchmark datasets and LLM judges for diagnosis and treatment accuracy.

**Did evaluation evidence change the funding relationship?** Not explicitly: no funder has tied a decision to the evidence, though Intelehealth believes strong evidence has strengthened its case for funding. The evidence is also being used to seek government adoption, through integration into the national eSanjeevani telemedicine platform and state pilots.

</details>

<details>

<summary>Sources and reporting statement</summary>

**Sources.** A written pre-work sheet, interviews with Dr. Nikesh R. Shah, Chief Health AI Officer, and Intelehealth's reviews of the draft.

**Relationship disclosure.** Intelehealth has two active Agency Fund grants: one through the AI for Global Development (AI4GD) accelerator, from 29 December 2025, and one for health AI benchmarking, from 18 December 2025. Its relationship with the Center for Global Development is indirect: CGD partners with the Agency Fund and OpenAI on the AI4GD accelerator, of which Intelehealth is a 2026 cohort member. It has no direct relationship with IDinsight.

**Reporting statement.** Guarantor: Dr. Nikesh R. Shah, Chief Health AI Officer. Figures are as of November 2026; study figures refer to their own periods. Figures are self-reported by the organization. Intelehealth reviewed and verified this version for factual accuracy; editorial conclusions remain with the playbook authors.

**Limit.** This case study is not an audit. Figures have not been independently verified.

</details>
