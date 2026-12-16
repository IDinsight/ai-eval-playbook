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

# Decide on metrics

You don't need to reinvent the wheel as Level 2 evaluation methods are well-scoped.  The technology sector has spent decades standardizing digital product metrics. Most off-the-shelf analytics tools for web/mobile applications (like Amplitude or Google Analytics) come ready-made to measure the standard metrics you need, such as Daily Active Users (DAU), Time to Activate, and Retention Rates.

The following table defines common Level 2 product metrics for each stage of the user funnel:

<table data-header-hidden="false" data-header-sticky><thead><tr><th width="140.33984375" valign="top">Stage</th><th valign="top">Metric</th><th valign="top">Examples</th><th valign="top">Notes</th></tr></thead><tbody><tr><td valign="top"><strong>Acquisition</strong></td><td valign="top"><strong>New Users (#):</strong><br>Total count of users entering the top of the funnel</td><td valign="top"># farmers consenting to receive WhatsApp messages; # students downloading an app; # health workers attending a training session.</td><td valign="top">There are costs associated with recruitment, so you may wish to target your ideal users effectively and efficiently. Track the source of each new user (e.g., "Referral" vs. "Field Visit") to identify which channels yield the most relevant users, then scale the channel with the highest yield.</td></tr><tr><td valign="top"><strong>Acquisition</strong></td><td valign="top"><strong>Cost Per User (CAC)</strong>:<br>Cost of running a recruitment activity, divided by new users acquired. Also called User Recruitment Cost.</td><td valign="top">Cost of printing flyers / # of QR code scans.<br>Cost of field agent stipend / # of farmer sign-ups.</td><td valign="top">High CAC may be unsustainable for low-margin services (i.e. general advice) but acceptable for high-impact interventions like urgent telemedicine consults.</td></tr><tr><td valign="top"><strong>Activation</strong></td><td valign="top"><strong>Activation rate:</strong><br>% of users who complete the "First Value" action after signing up or being recruited.</td><td valign="top">% of mothers who complete their health profile<br>% of teachers who create their first lesson plan</td><td valign="top">Activation measures if users actually start using the tool or service, not just if they installed it. It is a user's early experience with the product, so important to “get right” to prevent drop-off. Onboarding can also be a critical point for collecting user demographic data used for personalization and subgroup analysis.</td></tr><tr><td valign="top"><strong>Activation</strong></td><td valign="top"><strong>Time to activate</strong>:<br>Average time elapsed between sign-up and the first core action.</td><td valign="top">Minutes from first WhatsApp message to asking the first medical question<br>Days from initial training to logging the first case data</td><td valign="top">New user interest tends to taper off exponentially after sign-up, so it’s important to encourage users to complete onboarding within the first few hours/days.<br>Long activation times usually signal a confusing interface or a lack of trust or value.</td></tr><tr><td valign="top"><strong>Engagement</strong></td><td valign="top"><strong>Monthly, weekly, and/or daily active users</strong> (MAU, WAU, DAU):<br>Number of users using the app/feature in a time window.</td><td valign="top"># Community Health Workers using a reporting tool daily<br># Students using a study bot weekly before exams</td><td valign="top">Do not optimize for addiction. In welfare-focused apps, "Time to Success" (i.e., getting to an urgent answer quickly) is better than "Time on Device."</td></tr><tr><td valign="top"><strong>Engagement</strong></td><td valign="top"><strong>Interaction depth</strong>:<br>Volume of interaction per session (e.g., turns per conversation).</td><td valign="top">Average # of follow-up questions a student asks (signals curiosity) per session<br>Rate at which a user accepts a suggestion (signals trust)</td><td valign="top">For a chatbot, the # of conversation turns can be good (deep inquiry) or bad (confusion). Pair engagement metrics with qualitative inquiry (Level 3).<br>Remember that frequent interaction (e.g. page loads, button clicks, form submits, session length) may not translate to meaningful interaction.</td></tr><tr><td valign="top"><strong>Retention</strong></td><td valign="top"><strong>Stickiness (DAU/MAU):</strong><br>Ratio of daily users to monthly users.</td><td valign="top">A ratio of 0.25 means the average user uses the tool 7-8 days per month.<br>A ratio close to 1 indicates sustained value or habit formation.</td><td valign="top">High stickiness indicates the tool is part of a daily workflow. A low ratio suggests the tool is only useful for sporadic problems (e.g., seasonal crop disease) rather than daily habits. Is habit formation critical to your welfare goals?</td></tr></tbody></table>

In addition to these, you may want to specify negative metrics (or safety guardrails) that track problematic user behavior. For example, if a mother uses a health chatbot for an emergency, a long session may indicate confusion and inefficiency. We must aggressively distinguish between intense or extensive engagement, and effective engagement.

{% hint style="success" icon="star" %}
**Note:** **This playbook can be used directly with AI tools like Claude, ChatGPT, and NotebookLM.** \
[_**Explore how**_**&#x20;>**](https://app.gitbook.com/s/Ec5nQAw37GGYw1m7rYdO/additional-resources/using-the-playbook-with-ai-tools)
{% endhint %}

***

<details>

<summary>💬 Want to suggest edits or provide feedback?</summary>

{% embed url="https://tally.so/r/A788l0?originPage=level-2-product-evaluation%2Fhow-is-level-2-evaluation-performed%2Fdecide-on-metrics" %}

</details>
