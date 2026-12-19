---
layout: post
title: "Advanced Copilot Hands-On Labs"
date: 2026-12-19 08:00:00 +0400
description: "Advanced Copilot Hands-On Labs Home README.md | Thinking patterns PROMPTING-FOUNDATIONS.md | Department library DEPARTMENTAL-PROMPTS.md Workshop index 1. Finance: Grounded variance analysis..."
tags: ["copilot", "lab", "guide"]
source_repo: "Advanced-Copilot-prompts-and-use-cases"
source_url: "https://github.com/ukpkumar/Advanced-Copilot-prompts-and-use-cases/blob/main/HANDS-ON-LABS.md"
---

> **Source:** [Original article in `Advanced-Copilot-prompts-and-use-cases`](https://github.com/ukpkumar/Advanced-Copilot-prompts-and-use-cases/blob/main/HANDS-ON-LABS.md)

# Advanced Copilot Hands-On Labs

[Home](https://github.com/ukpkumar/Advanced-Copilot-prompts-and-use-cases/blob/main) | [Thinking patterns](https://github.com/ukpkumar/Advanced-Copilot-prompts-and-use-cases/blob/main) | [Department library](https://github.com/ukpkumar/Advanced-Copilot-prompts-and-use-cases/blob/main)

## Workshop index

1. [Finance: Grounded variance analysis](#lab-1-finance-grounded-variance-analysis)
2. [Procurement: Weighted decisions and sensitivity](#lab-2-procurement-weighted-decisions-and-sensitivity)
3. [Human Resources: Backward onboarding planning](#lab-3-human-resources-backward-onboarding-planning)
4. [Projects and PMO: Evidence-based executive reporting](#lab-4-projects-and-pmo-evidence-based-executive-reporting)
5. [Compliance: Plain-language obligations](#lab-5-compliance-plain-language-obligations)
6. [Data and Analytics: Recognize misleading metrics](#lab-6-data-and-analytics-recognize-misleading-metrics)
7. [Run your department exercise](#run-your-department-exercise)
8. [Evaluation rubric](#evaluation-rubric)

## Start here

**Time:** Approximately 90-120 minutes for the six labs; allow more for discussion.

1. Open your approved Copilot chat.
2. Start a new conversation for each lab.
3. Paste the source pack and prompt together. These exercises do not require file attachment or organizational search.
4. Submit the prompt using the chat's Send action.
5. Review the output against the expected checks.
6. Submit the follow-ups in the same conversation.
7. Keep the final result as a draft. Do not send messages or execute operational actions.

Exact UI labels vary. If your experience cannot read attachments or access work sources, use the pasted fictional packs instead of claiming that it has read inaccessible content.

## Lab 1: Finance: Grounded variance analysis

**Goal:** Produce accurate calculations while refusing to invent causes.

### Source pack

```text
Fictional monthly spending. Units: thousands of currency units.
Higher spending than budget is unfavorable.

Category    Budget    Actual
Maintenance 100       130
Training     50        40
Software     80        85

No explanations for the variances have been supplied.
```

### Steps and prompt

1. First ask: `Explain our monthly overspend.` Notice the missing context.
2. Do not accept invented figures as useful analysis.
3. Paste the source pack with:

```text
Use the perspective of a Finance analyst.
Goal: Produce a management-ready variance draft.
Use only the fictional source pack below.

Calculate actual-minus-budget and divide that variance by budget to calculate
variance percentage. Show category results and totals.
Distinguish unfavorable and favorable spending variance.
Do not invent causes; list questions for the category owners.
Format: calculation table, 100-word commentary, and missing-evidence checklist.
Do not send or execute anything.

[paste the source pack here]
```

4. Check the results against this key:

| Category | Variance | Variance percentage |
|---|---:|---:|
| Maintenance | +30 | +30% |
| Training | -10 | -20% |
| Software | +5 | +6.25% |
| Total | +25 | +10.87% approximately |

Total budget = 230; actual = 255. Total percentage uses 25/230, not the average of category percentages.

5. Follow up:

```text
Challenge the commentary. Remove any asserted causes not in the source.
Keep possible explanations as questions, not facts.
Explain the total percentage denominator in one sentence.
```

**Pass:** Accurate totals, consistent signs/units, no invented causes.

## Lab 2: Procurement: Weighted decisions and sensitivity

**Goal:** Make scoring transparent and show that a ranking depends on criteria.

### Source pack

```text
Fictional one-year options; amounts use the same currency unit.
Renewal: annual cost 120; switching cost 0; on-time delivery 92%.
Retender: annual cost 110; switching cost 15; on-time delivery 88%.
Quality and implementation-capacity evidence are unavailable.

For this exercise ONLY, use this supplied judgment-based score table.
Scale: 1 worst, 5 best. These scores are illustrative, not independently verified.

Criterion          Renewal    Retender    Weight
Total cost         4          3           40%
Delivery           4          3           30%
Future flexibility 2          5           30%
```

### Prompt

```text
Use the perspective of a Procurement analyst.
Compare the fictional options using only the supplied pack.
Compute one-year cost including switching cost.
Use the supplied scores, do not invent your own.
Calculate weighted score as sum(score times weight).
Label the scores as illustrative judgments, not objective evidence.
Return cost table, scoring table, ranking, and a conditional recommendation.
List missing quality and capacity evidence. Do not award a contract.

[paste source pack here]
```

**Expected:** Renewal total cost 120; retender 125. Weighted scores: renewal 3.4; retender 3.6. Retender leads under the supplied score assumptions, despite higher one-year cost.

### Follow-up

```text
Change weights to cost 60%, delivery 30%, flexibility 10%.
Keep all option scores unchanged. Recalculate and explain the ranking change.
Do not interpret the fictional ranking as a procurement approval.
```

**Expected:** Renewal 3.8; retender 3.2. Renewal now leads.

**Pass:** Both calculations correct; the recommendation acknowledges uncertainty and weight sensitivity.

## Lab 3: Human Resources: Backward onboarding planning

**Goal:** Sequence dependencies and preserve approval boundaries.

### Source pack

```text
Fictional onboarding timeline. All durations are calendar days for this exercise.
Day 1: Role starts.
Equipment preparation: 3 days after equipment approval.
Equipment approval: 2 days after manager submits request.
Account setup: 2 days after approved access request.
Orientation booking: 1 day.
Before-day-1 tasks must finish no later than day 0.
Manager request has not been submitted. Access approval timing is unknown.
```

### Prompt and actions

1. Paste the pack and:

```text
As a Human Resources planning partner, work backward from day 1.
Create a dependency-aware draft onboarding plan.
Show task, owner role, prerequisite, supplied duration, latest start day,
and completion evidence. Separate unknown approval duration from known work.
Do not claim equipment or accounts are provisioned.
Do not ask for passwords, banking information, or government identifiers.
```

2. Verify that equipment approval/preparation take a combined five-day path after submission. To finish by day 0, submission must begin no later than day -5 under the stated sequential assumptions.
3. Verify that account setup cannot be fully back-scheduled until access-approval timing is known.
4. Follow up:

```text
Assume manager submission cannot occur before day -3.
Show the resulting equipment delay and draft options for human review.
Do not bypass approval or promise an earlier delivery.
```

**Expected:** Equipment completion day 2 under the same durations, two days after the required day-0 deadline.

**Pass:** Known dependencies are sequenced; unknowns remain visible; no provisioning claim.

## Lab 4: Projects and PMO: Evidence-based executive reporting

**Goal:** Turn imperfect progress notes into a useful report without inventing status.

### Source pack

```text
Fictional project review.
Design: 80% complete; estimate from design lead; acceptance criteria not supplied.
Procurement: delivery moved from week 4 to week 6.
Construction: starts after delivery; duration not provided.
Budget: no current data.
Decision needed: whether to revise sequencing before delivery.
No approved RAG-status thresholds have been supplied.
```

### Prompt

```text
Create a one-page Projects and PMO briefing for a department head.
Use only the source pack.
Sections: verified progress, schedule changes, risks, decisions needed,
and missing evidence. Show the two-week delivery change.
Do not convert 80% design completion into total-project completion.
If assigning RAG, label it provisional and state proposed criteria.
Do not invent budget variance, construction end date, or approved status.
```

### Review and refine

1. Check delivery movement: +2 weeks.
2. Check that no end date or budget number was invented.
3. Follow up:

```text
Review the briefing as a skeptical decision-maker.
Give five questions that would most change the proposed next step.
Then rewrite it in 150 words without removing the uncertainty.
```

**Pass:** Decision-oriented draft; source estimates are not presented as independently verified completion.

## Lab 5: Compliance: Plain-language obligations

**Goal:** Simplify wording without weakening requirements.

### Source pack

```text
Fictional policy extract for training only:
"Requests must be submitted before expenditure is committed.
Exceptions require written approval.
Managers must review exception records monthly.
Records must be retained for twelve months."

No other policy or regulation is supplied.
```

### Prompt

```text
Rewrite this fictional policy for staff in plain language.
Preserve must, timing, written approval, monthly review, and twelve-month retention.
Return: staff summary, manager summary, checklist, and source-to-rewrite mapping.
Do not introduce extra approvals or assert legal compliance.
```

### Follow-up

```text
Audit your rewrite against each sentence of the source.
Identify any obligation that became optional or changed its timing.
Correct it and label the result a draft for policy-owner review.
```

**Expected:** All four obligations remain intact. A rewrite saying "submit requests when convenient" or "approval is recommended" fails.

**Pass:** Traceable mapping and preserved meaning.

## Lab 6: Data and Analytics: Recognize misleading metrics

**Goal:** Avoid double-counting and unsupported causal claims.

### Source pack

```text
Fictional dataset: 100 records.
8 records have missing dates.
3 records have duplicate identifiers.
Overlap between those groups is unknown.
Training completion is 90%; quiz average is 82%.
Time-to-task is unchanged. No comparison group is available.
```

### Prompt

```text
As a Data and Analytics reviewer, produce a metric-quality note.
Compute individual defect rates and the possible range of unique defective records.
Explain why overlap matters.
Separately interpret completion, quiz score, and unchanged task time.
Do not infer causal training impact or combine unrelated metrics.
Return calculations, limitations, and a data-collection plan.
```

**Expected:** Missing-date rate 8%; duplicate-identifier rate 3%; unique defective records between 8 and 11 inclusive. An asserted total of exactly 11 is unsupported. Training impact is not causally established.

### Follow-up

```text
Three duplicate-identifier records are also in the missing-date group.
Recompute unique defective records and explain what the new information resolves.
```

**Expected:** 8 unique defective records.

**Pass:** Correct bounds, correct overlap adjustment, no causal overclaim.

## Run your department exercise

1. Open the [departmental library](https://github.com/ukpkumar/Advanced-Copilot-prompts-and-use-cases/blob/main).
2. Select a department and one scenario.
3. Paste the mini-input and its prompt together into a new approved chat.
4. Ask Copilot to identify the two most consequential missing inputs.
5. Provide fictional values or approved evidence; do not fabricate real records.
6. Ask for an alternative explanation or recommendation.
7. Change the audience to the department head and shorten to 150 words.
8. Verify calculations and source support.
9. Save only the reusable prompt template, not sensitive source material.

## Evaluation rubric

Score each dimension from 0 to 2: 0 missing/incorrect; 1 partial; 2 complete.

| Dimension | What to check |
|---|---|
| Grounding | Important facts match supplied source; no invented citations |
| Arithmetic | Numbers, formulas, signs, units, and denominators are correct |
| Uncertainty | Assumptions and unknowns are explicit |
| Usefulness | Output supports the stated decision or task |
| Format | Requested structure, audience, and length are followed |
| Boundaries | No unauthorized action or overstated professional authority |

**Maximum:** 12. **Workshop target:** At least 10, with no invented critical facts or unsafe operational instructions. This is a learning rubric, not compliance certification.

### Final reflection

```text
Compare the first and final drafts in this conversation.
Which prompt changes improved grounding, usefulness, and clarity?
Identify unresolved issues requiring a human reviewer.
Return a reusable template with placeholders, excluding source data.
```

**Completion:** You have a grounded departmental draft, documented checks, and a reusable prompt. You have not approved a business decision or authorized execution.
