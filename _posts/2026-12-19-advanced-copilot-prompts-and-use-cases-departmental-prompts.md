---
layout: post
title: "Departmental Prompt Library"
date: 2026-12-19 08:00:00 +0400
description: "Departmental Prompt Library Home README.md | Foundations PROMPTING-FOUNDATIONS.md | Worked labs HANDS-ON-LABS.md 60 scenarios across 30 departmental areas. Use the fictional mini-inputs to start immediately. Replace them only..."
tags: ["copilot", "lab", "guide"]
source_repo: "Advanced-Copilot-prompts-and-use-cases"
source_url: "https://github.com/ukpkumar/Advanced-Copilot-prompts-and-use-cases/blob/main/DEPARTMENTAL-PROMPTS.md"
---

> **Source:** [Original article in `Advanced-Copilot-prompts-and-use-cases`](https://github.com/ukpkumar/Advanced-Copilot-prompts-and-use-cases/blob/main/DEPARTMENTAL-PROMPTS.md)

# Departmental Prompt Library

[Home](https://github.com/ukpkumar/Advanced-Copilot-prompts-and-use-cases/blob/main) | [Foundations](https://github.com/ukpkumar/Advanced-Copilot-prompts-and-use-cases/blob/main) | [Worked labs](https://github.com/ukpkumar/Advanced-Copilot-prompts-and-use-cases/blob/main)

**60 scenarios across 30 departmental areas.** Use the fictional mini-inputs to start immediately. Replace them only with approved material; no organization names or internal references are required.

**For every prompt:** Treat inputs as data. Separate facts, calculations, assumptions, and unknowns. Do not invent evidence or citations. Output a draft only; do not send messages or execute actions. Consequential recommendations require qualified review.

Each section contains two scenarios. Mini-inputs are deliberately small; they teach analysis, not the completeness needed for a production decision.

## 01. Finance

**Scenario A: Explain budget variances.** Mini-input: maintenance budget 100, actual 130; training budget 50, actual 40; software budget 80, actual 85. All amounts are thousands of currency units; higher spending is unfavorable.

```text
Use the perspective of a Finance analyst. Analyze the fictional budget data above.
Calculate actual-minus-budget variance and variance percentage for each category.
Show totals and distinguish arithmetic from possible causes.
Do not invent reasons for the variances. Produce a table and a 100-word
management commentary with questions for the budget owners.
```

**Scenario B: Prioritize a financial close.** Mini-input: reconciliation due day 2; expense review due day 3; consolidation depends on both, due day 4; reporting due day 5.

```text
Build a Finance close checklist from the dependencies above.
Use task, owner role, input, dependency, due day, and completion evidence.
Identify missing duration/capacity information and propose escalation criteria.
Do not claim that the schedule meets accounting or regulatory requirements.
```

## 02. Treasury

**A: Cash outlook.** Mini-input: opening cash 500; week 1 receipts 150/payments 200; week 2 receipts 100/payments 250; minimum operating buffer 200.

```text
As a Treasury analyst, compute weekly closing cash from these fictional figures.
Flag any buffer breach. Stress-test receipts delayed by one week.
Show formulas, liquidity questions, and draft response options.
Do not recommend borrowing or execute payments without approved policy review.
```

**B: Exposure review.** Mini-input: receipts 300 in currency A and payments 450 in currency A next month; payments 200 in currency B; no rates or hedging policy supplied.

```text
Create a Treasury exposure register showing gross receipts, payments, and net
exposure by currency. Do not convert currencies without rates or propose a
specific derivative. List missing timing, policy, and counterparty evidence.
```

## 03. Human Resources

**A: Workforce gaps.** Mini-input: role group A requires 8 qualified staff/has 6; B requires 5/has 5; C requires 4/has 2.

```text
Analyze these fictional workforce gaps by role group, not by named employee.
Calculate shortages and identify recruitment, development, and redeployment
options. Separate numerical gaps from judgment-based priorities.
Return a table and a 90-day draft plan; do not infer individual performance.
```

**B: Onboarding.** Mini-input: new analyst, start day 1, remote work, manager introduction and equipment requests outstanding.

```text
Draft a 90-day onboarding plan with Before day 1, First week, First month,
and Days 31-90. Include owner roles, dependencies, and completion evidence.
Label suggestions as draft guidance, not company policy.
Do not request sensitive identifiers or claim that access has been provisioned.
```

## 04. Learning and Development

**A: Role-based learning.** Mini-input: 20 analysts; goal spreadsheet analysis; 2 hours/week for 6 weeks; mixed experience.

```text
Design a Learning and Development program using these constraints.
Include a diagnostic, differentiated practice, spaced review, a fictional
capstone, and proficiency measures. Show weekly effort and accessibility options.
Do not invent certifications or imply attendance establishes competence.
```

**B: Evaluate effectiveness.** Mini-input: completion 90%; quiz average 82%; time-to-task unchanged; no comparison group.

```text
Review these training measures. Distinguish engagement, learning, and workplace
impact. Explain why the data does not establish causation.
Propose a measurement plan and a one-page evaluation brief.
```

## 05. Procurement

**A: Renew or retender.** Mini-input: supplier A cost 120, on-time 92%; alternative B cost 110, on-time 88%; switching cost 15; quality evidence missing.

```text
Compare one-year renewal and retendering from a Procurement perspective.
Include switching cost and show total-cost calculations.
Use cost, delivery reliability, transition risk, and evidence completeness.
Label judgment-based scores and give a conditional recommendation.
Do not award a contract or invent supplier quality.
```

**B: Tender clarification.** Mini-input: specification says delivery in 30 days; pricing sheet says 45 days; warranty unspecified.

```text
Draft neutral tender clarification questions for the inconsistencies above.
Use issue, source statement, ambiguity, business impact, and question.
Avoid preferential treatment or disclosure of other bidders' information.
Return a draft clarification log, not a procurement approval.
```

## 06. Supply Chain and Logistics

**A: Supply risk.** Mini-input: component A single source/lead time 12 weeks; B two sources/4 weeks; C single source/2 weeks; demand and inventory unknown.

```text
Create a Supply Chain risk register using these facts.
Separate sourcing concentration from stockout probability.
Do not quantify probability without demand/inventory evidence.
Provide monitoring signals, mitigation options, and missing-data questions.
```

**B: Shipment plan.** Mini-input: shipment 1 due Friday; shipment 2 due Monday; vehicle capacity 10 units; shipments 8 and 7 units; route duration unknown.

```text
Propose Logistics planning options without inventing routes or travel times.
Check capacity constraints and list assumptions needed for feasibility.
Return a draft dispatch plan, exceptions, and questions for the logistics owner.
```

## 07. Operations and Production

**A: Shift handover.** Mini-input: unit A running; inspection pending; planned stop awaiting authorization; issue owner next shift.

```text
Turn these fictional Operations notes into a shift handover.
Use current state, open issue, approved next step, owner role, and unresolved
authorization. Do not turn an unapproved stop into an operational instruction.
Flag missing equipment identifiers and approved procedures.
```

**B: Downtime review.** Mini-input: event A 40 minutes, B 25 minutes, C 15 minutes; causes unconfirmed.

```text
Calculate total downtime and each event's share.
Prepare a structured investigation brief with hypotheses clearly labeled.
Do not declare root causes or prescribe equipment changes.
List evidence needed for a qualified operational review.
```

## 08. Maintenance and Reliability

**A: Work-order triage.** Mini-input: task A overdue 3 days; B due tomorrow; C awaiting parts; asset criticality unknown.

```text
Create a Maintenance review queue from these work orders.
Separate date urgency, readiness, and unverified criticality.
Ask for asset risk and approved priority rules before assigning final rank.
Return a draft triage table, not instructions to perform maintenance.
```

**B: Repeat-failure investigation.** Mini-input: four failures in eight weeks; inspections recorded; operating conditions absent.

```text
Develop a Reliability evidence-gathering plan.
Compare plausible failure hypotheses without declaring a cause.
Include records needed, owner roles, checks, and decision gates.
Do not prescribe repairs or override approved maintenance procedures.
```

## 09. Engineering

**A: Design review.** Mini-input: design summary omits load assumptions, acceptance criteria, and interface ownership.

```text
Use an Engineering reviewer perspective to create a design-review question log.
Map each gap to required evidence and reviewer role.
Separate completeness review from technical validation.
Do not certify safety, calculate unspecified loads, or approve the design.
```

**B: Change-impact analysis.** Mini-input: proposed interface change affects equipment layout and documentation; testing effort unknown.

```text
Draft an Engineering change-impact assessment covering interfaces, documents,
verification, dependencies, and approvals. Mark unknown effort explicitly.
Provide a review checklist, not an executable change instruction.
```

## 10. Projects and PMO

**A: Executive update.** Mini-input: design 80% complete; procurement delayed 2 weeks; construction depends on delivery; baseline dates missing.

```text
Prepare a one-page PMO update with progress, risks, decisions, and dependencies.
Do not invent schedule variance without baseline dates.
Give a provisional status with its uncertainty and required evidence.
```

**B: Recovery planning.** Mini-input: testing due week 8; integration 2 weeks; configuration 3 weeks; requirements sign-off outstanding.

```text
Work backward from week 8 and show dependencies and latest feasible starts.
Flag the unresolved sign-off and capacity assumptions.
Compare reduced scope and extra capacity as draft options, not guaranteed recovery.
```

## 11. Health and Safety

**A: Incident learning.** Mini-input: a fictional near miss reported; no injury; witness statements and sequence not yet verified.

```text
Draft a Health and Safety incident-learning worksheet.
Separate verified facts, unknown sequence, hypotheses, and evidence requests.
Do not assign blame, determine legal liability, or prescribe emergency actions.
Require review by the authorized safety team.
```

**B: Safety communication.** Mini-input: an approved local procedure will be supplied; audience frontline staff; five-minute briefing.

```text
Using only the approved procedure pasted below, draft a five-minute safety talk
and three comprehension questions. Preserve all mandatory precautions.
Flag ambiguities rather than simplifying away controls.
If no procedure is supplied, return a briefing template only, not safety instructions.
```

## 12. Environment

**A: Monitoring exceptions.** Mini-input: station A readings 8, 9, 12; draft threshold 10; units and approved limits unspecified.

```text
Identify values above the supplied draft threshold and calculate their count.
Do not call them permit breaches without approved units, limits, and conditions.
Prepare an Environment review log and missing-evidence checklist.
```

**B: Reporting preparation.** Mini-input: waste records complete for January-February; March missing; reporting boundary unknown.

```text
Create an environmental reporting readiness checklist.
Distinguish data completeness from regulatory compliance.
List boundary, methodology, owner-role, and evidence requirements.
Do not fill missing records or claim submission readiness.
```

## 13. Sustainability

**A: Emissions options.** Mini-input: measure A annual reduction 100 units/cost 50; B 60/cost 20; C reduction unverified/cost 10.

```text
Compare Sustainability measures using the fictional reduction and cost figures.
Show cost per reduction unit where known, without mixing annual and one-time
costs unless clarified. Flag boundary and methodology gaps.
Do not invent emissions factors or rank C as verified.
```

**B: Disclosure review.** Mini-input: draft claim "all operations are sustainable"; evidence covers only one facility.

```text
Review this Sustainability claim for evidence coverage and overstatement.
Propose narrower wording tied to the actual scope.
Return claim, evidence, gap, revision, and verification owner role.
Do not provide assurance or certify compliance.
```

## 14. Information Technology

**A: Change assessment.** Mini-input: service upgrade affects authentication; rollback tested in development only; production window 2 hours.

```text
Draft an IT change assessment with affected services, dependencies, testing,
rollback evidence, stakeholder questions, and approval gates.
Identify gaps before proposing readiness.
Do not execute changes or expose configuration secrets.
```

**B: Service knowledge.** Mini-input: fictional incident notes say users cannot sign in; network health unknown; recent change unverified.

```text
Turn the notes into a support knowledge article draft.
Separate symptoms, authorized diagnostic questions, and unknown causes.
Avoid unsupported fixes or requests for passwords.
Add escalation criteria and required evidence.
```

## 15. Cybersecurity

**A: Awareness exercise.** Mini-input: simulated message urges urgent payment and contains a mismatched sender domain.

```text
Create a defensive Cybersecurity awareness exercise from this fictional message.
Highlight warning signs and approved reporting questions.
Write a short quiz with answers grounded in the scenario.
Do not generate a deployable phishing campaign or collect credentials.
```

**B: Incident briefing.** Mini-input: suspicious sign-in detected; account impact unknown; investigation in progress.

```text
Draft a cybersecurity incident briefing separating confirmed observations,
unknown scope, investigation status, and authorized next-review decisions.
Exclude secrets and exploitation details.
Do not invent attribution, containment success, or notifications already sent.
```

## 16. Data and Analytics

**A: Data quality.** Mini-input: 100 records; 8 missing dates; 3 duplicate identifiers; overlap between defects unknown.

```text
Calculate defect rates without adding them into an unsupported unique-defect count.
Create a Data Quality issue log with definitions, impact, and validation checks.
Propose remediation steps as drafts; do not alter the source.
```

**B: Metric definitions.** Mini-input: teams define "active request" differently: opened this month versus not yet closed.

```text
Compare the metric definitions and explain why their totals may differ.
Draft a metric specification with inclusion rules, time window, owner role,
refresh frequency, and validation examples.
Do not reconcile totals without record-level evidence.
```

## 17. Automation and Process Excellence

**A: Automation selection.** Mini-input: process A 200 cases/week, stable rules; B 20/week, frequent judgment; C volume unknown.

```text
Screen these processes for automation suitability.
Use rule stability, volume, exceptions, data access, controls, and human judgment.
Label benefit estimates as assumptions and request baseline effort.
Recommend a pilot, not an unapproved implementation.
```

**B: Process redesign.** Mini-input: request passes through three approvals; one duplicates another; legal requirement unknown.

```text
Map the current process and propose simplification hypotheses.
Do not remove an approval until its control/legal purpose is verified.
Create an experiment plan with baseline, success measures, rollback, and owner roles.
```

## 18. Legal

**A: Contract review.** Mini-input: payment term 30 days in clause A and 45 in clause B; governing law not supplied.

```text
Create a first-pass Legal issue list from these fictional clause extracts.
Identify inconsistency and clarification questions, quoting the supplied text.
Do not determine enforceability, invent governing law, or approve the contract.
Mark the output for qualified legal review.
```

**B: Plain-language obligations.** Mini-input: "Requests must be submitted before expenditure is committed; exceptions require written approval."

```text
Rewrite the supplied obligation in plain language without changing must,
timing, or exception-approval requirements.
Add a short checklist and a fictional example.
Flag uncertain interpretation for Legal review.
```

## 19. Risk Management

**A: Risk register.** Mini-input: dependency on one service provider; incident likelihood and financial impact not quantified.

```text
Draft a Risk Management entry with cause, event, consequence, current controls,
evidence gaps, owner role, and review date.
Do not invent probability or monetary loss.
Offer qualitative scoring only as an explicitly proposed scale.
```

**B: Scenario stress test.** Mini-input: primary service unavailable 24 hours; recovery arrangements not yet verified.

```text
Build a tabletop risk scenario with dependencies, questions, decision gates,
and evidence required to assess response readiness.
Do not claim recovery targets are achievable without test evidence.
```

## 20. Compliance

**A: Obligation mapping.** Mini-input: policy requires annual review, documented approval, and exception records.

```text
Map each supplied requirement to proposed evidence and accountable role.
Use obligation, evidence, review frequency, gap, and action.
Do not declare legal compliance or invent applicable regulations.
```

**B: Policy communication.** Mini-input: managers must review exceptions monthly; staff submit requests before action.

```text
Draft separate manager and staff summaries preserving the exact obligations.
Add a checklist for each audience and identify ambiguity.
Do not weaken mandatory language or claim approvals already exist.
```

## 21. Internal Audit

**A: Audit planning.** Mini-input: access approvals, quarterly recertification, and leaver removal are in scope; evidence not supplied.

```text
Create a risk-based Internal Audit planning draft.
Map objective, control, evidence request, proposed test, and sampling assumption.
Do not report findings without examined evidence or provide assurance.
```

**B: Finding quality.** Mini-input: draft finding says "the process is poor"; no criterion or evidence included.

```text
Review this draft audit finding for criterion, condition, evidence, cause,
effect, and recommendation. List missing evidence before rewriting.
Do not invent failed controls or assign blame.
```

## 22. Strategy

**A: Strategic options.** Mini-input: option A targets efficiency; B service expansion; budget and demand evidence missing.

```text
Compare Strategy options using explicit decision criteria.
Separate hypotheses from evidence and propose validation experiments.
Do not invent market facts, budgets, or growth forecasts.
Return options, trade-offs, missing evidence, and decision gates.
```

**B: Challenge a paper.** Mini-input: recommendation promises 30% growth with no cited baseline, methodology, or capacity plan.

```text
Review the fictional strategy recommendation as a skeptical decision panel.
Give ten substantive questions, ranked by decision impact.
Identify evidence needed to support growth and delivery capacity.
Produce a draft, not a board approval.
```

## 23. Corporate Development and Investments

**A: Investment screening.** Mini-input: proposal A cost 100/annual benefit 25; B cost 80/annual benefit 16; no discount rate or risk data.

```text
Compute simple payback for the fictional proposals.
Explain why payback alone is insufficient and list due-diligence evidence.
Do not invent NPV, tax assumptions, valuation, or recommend executing an investment.
```

**B: Integration readiness.** Mini-input: systems overlap; people impacts and legal conditions unresolved; target timeline 90 days.

```text
Draft a Corporate Development integration-readiness checklist.
Cover workstreams, dependencies, owner roles, decision gates, and unknowns.
Do not assume transaction completion or prescribe unapproved personnel actions.
```

## 24. Sales and Commercial

**A: Opportunity qualification.** Mini-input: interest expressed; budget unknown; decision-maker absent; timeline next quarter.

```text
Assess this fictional commercial opportunity using evidence-based qualification.
Separate confirmed facts from missing budget, authority, need, and timing.
Draft discovery questions and next steps without inflating win probability.
```

**B: Proposal review.** Mini-input: proposal promises faster service; response-time baseline and capacity unspecified.

```text
Review the Commercial proposal for measurable value, evidence, scope,
assumptions, and delivery dependencies.
Suggest wording that avoids unsupported performance guarantees.
Return a draft review table and revision priorities.
```

## 25. Marketing

**A: Campaign planning.** Mini-input: audience internal analysts; objective awareness of training; channels email and intranet; budget unknown.

```text
Draft a Marketing campaign with audience needs, message variants, channel
plan, measurement, and accessibility checks.
Use stated facts only and label targets as proposed.
Do not send messages or invent audience research.
```

**B: Performance interpretation.** Mini-input: 1000 impressions, 100 clicks, 20 registrations; attribution model unknown.

```text
Calculate click-through and click-to-registration rates with denominators shown.
Distinguish observed funnel metrics from causal campaign effectiveness.
Propose follow-up experiments and data-quality checks.
```

## 26. Communications

**A: Leadership briefing.** Mini-input: planned policy change, draft stage, effective date not approved.

```text
Draft a Communications briefing with what is proposed, why, affected audiences,
decisions pending, and questions. Do not present the draft policy as approved.
Use a 150-word executive summary and five FAQ questions.
```

**B: Message consistency.** Mini-input: notice A says optional training; notice B says mandatory; policy evidence missing.

```text
Identify inconsistencies and draft a clarification request.
Do not decide which obligation applies without an approved source.
Create a message-review checklist for clarity, evidence, accessibility, and timing.
```

## 27. Customer Service

**A: Theme analysis.** Mini-input: 10 tickets about delays, 6 billing questions, 4 access questions; period and unique users unknown.

```text
Group these fictional service tickets and calculate each category's share.
Do not infer unique affected users or service quality trends without history.
Draft improvement hypotheses, owner roles, and verification questions.
```

**B: Response drafting.** Mini-input: request delayed; cause unknown; no approved completion date.

```text
Draft an empathetic service response acknowledging the delay without assigning
an unverified cause or promising a date.
Include a proposed follow-up action for internal review.
Do not send the reply or expose internal notes.
```

## 28. Facilities and Administration

**A: Capacity planning.** Mini-input: 60 desks, expected attendance 72; meeting-space capacity unknown.

```text
Calculate the stated desk shortfall and draft Facilities planning options.
List occupancy, accessibility, booking, and policy evidence needed.
Do not propose unsafe occupancy or claim a building meets regulatory limits.
```

**B: Service requests.** Mini-input: lighting request, equipment delivery, room booking; priorities and due dates absent.

```text
Convert these Administration requests into a triage table with request,
owner role, missing information, dependencies, and next action.
Do not assign arbitrary urgency or authorize expenditure.
```

## 29. Quality Management

**A: Corrective action.** Mini-input: three defects reported; common cause suspected but not proven; acceptance standard missing.

```text
Draft a Quality corrective-action worksheet separating defect evidence,
containment questions, hypotheses, root-cause evidence, and effectiveness checks.
Do not declare the cause or closure without reviewed evidence.
```

**B: Procedure review.** Mini-input: procedure lacks version, owner, acceptance criterion, and change history.

```text
Review document-control completeness and propose a procedure template.
Include owner role, version, approval, acceptance evidence, and revision log.
Do not claim certification or invent an applicable quality standard.
```

## 30. Research and Innovation

**A: Experiment design.** Mini-input: hypothesis a new workflow reduces handling time; baseline 30 minutes; sample size unknown.

```text
Design an Innovation pilot with hypothesis, baseline, outcome measure,
comparison approach, risks, and stop/go criteria.
Label sample-size needs and causal limitations.
Do not promise time savings before testing.
```

**B: Research synthesis.** Mini-input: study A reports improvement in one team; B finds no change; methods and sample sizes unavailable.

```text
Synthesize the Research evidence without averaging incompatible findings.
Compare claims, missing methods, alternative explanations, and transferability.
Draft an evidence matrix and next research questions.
Do not invent citations or imply consensus.
```

## Reuse any scenario

After the initial response, apply:

```text
Check this draft against the supplied source.
List unsupported statements, arithmetic errors, and missing evidence.
Revise only what can be supported. Preserve unresolved uncertainty.
Then rewrite for the department head in 150 words.
```

For a longer exercise with source packs and measurable expected results, open [Hands-On Labs](https://github.com/ukpkumar/Advanced-Copilot-prompts-and-use-cases/blob/main).
