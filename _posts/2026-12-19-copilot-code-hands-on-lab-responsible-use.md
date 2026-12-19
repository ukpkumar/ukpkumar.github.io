---
layout: post
title: "Responsible Use of Copilot Code at Contoso"
date: 2026-12-19 08:00:00 +0400
description: "Responsible Use of Copilot Code at Contoso This guide sets out practical guardrails for using AI coding assistants in regulated, high-trust environments such as investment management, energy operations, and public services...."
tags: ["copilot", "lab", "guide"]
source_repo: "Copilot-Code-Hands-On-Lab"
source_url: "https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs/responsible-use.md"
---

> **Source:** [Original article in `Copilot-Code-Hands-On-Lab`](https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs/responsible-use.md)

# Responsible Use of Copilot Code at Contoso

This guide sets out practical guardrails for using AI coding assistants in regulated, high-trust environments such as investment management, energy operations, and public services. Adapt it to your organization's own policies, which always take precedence.

## 1. Data protection

| Do | Don't |
|----|-------|
| Use synthetic or approved sample data for prototypes | Paste real deal terms, valuations, or investment committee papers into prompts |
| Use approved, classified-appropriate environments for real data | Paste personal data such as national IDs, passport numbers, health or salary data |
| Mask or aggregate data before analysis where possible | Paste classified operational data such as reservoir, security, or critical-infrastructure details |
| Check your data classification policy first | Assume that "internal" means "safe for any tool" |

## 2. Secrets and credentials

- Store keys in environment variables or a secrets manager such as Azure Key Vault.
- Add `.env` to `.gitignore`. This repo already does.
- Ask Copilot Code to "check for hard-coded secrets" before every commit.
- If a secret is ever committed, **rotate it immediately**. Deleting the commit is not enough.

## 3. Human review and accountability

- You are accountable for every line you commit, whoever wrote it.
- Financial, emissions, and compliance logic must be checked against known answers and reviewed by a subject-matter expert.
- Generated code that affects customers, citizens, or safety-critical systems must go through your standard change management, testing, and approval process.

## 4. Fairness and transparency in public services

When building citizen-facing or decision-support tools:

- Avoid using protected characteristics (nationality, gender, religion, age) in prioritization rules unless there is a lawful, documented reason.
- Make rules explainable. A citizen or auditor should be able to understand why a request got its priority.
- Provide accessible interfaces (WCAG 2.2 AA) and support the languages your users need.
- Keep a human in the loop for decisions with significant impact on individuals.

## 5. Grounding and citations

For assistants that answer questions over documents (see Lab 07):

- Answers must cite their source document and section.
- The assistant must say it doesn't know when the documents don't contain the answer.
- Evaluate with a fixed question set before rollout and after every change.

## 6. Open-source and licensing

- Check the licenses of any packages Copilot Code suggests before using them in production.
- Prefer well-maintained packages and pin their versions.

## 7. Pre-commit checklist

- [ ] No real or confidential data in code, tests, notebooks, or outputs
- [ ] No secrets or connection strings
- [ ] Tests pass, including known-answer tests
- [ ] Diff reviewed line by line
- [ ] Assumptions documented in the README
- [ ] Dependencies and licenses checked
