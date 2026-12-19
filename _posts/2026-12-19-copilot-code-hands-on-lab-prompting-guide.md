---
layout: post
title: "Prompting Guide for Copilot Code"
date: 2026-12-19 08:00:00 +0400
description: "Prompting Guide for Copilot Code Copilot Code can read your project, run commands, write and edit files, and run tests. Good prompts give it a clear goal, the right context, and a way to check"
tags: ["copilot", "lab", "guide"]
source_repo: "Copilot-Code-Hands-On-Lab"
source_url: "https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs/prompting-guide.md"
---

> **Source:** [Original article in `Copilot-Code-Hands-On-Lab`](https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs/prompting-guide.md)

# Prompting Guide for Copilot Code

Copilot Code can read your project, run commands, write and edit files, and run tests. Good prompts give it a clear goal, the right context, and a way to check its own work.

## The CORE pattern

Use **C-O-R-E** as a checklist when writing a prompt:

| Letter | Meaning | Example |
|--------|---------|---------|
| **C**ontext | Who you are, what the data is, where it lives | "I'm in Contoso Group Finance. Transactions are in `data/transactions.csv`." |
| **O**utcome | The concrete deliverable | "Create `fx.py` with a `convert()` function and an Excel summary." |
| **R**ules | Constraints, standards, and non-goals | "Use pandas only. Do not change the input files. Use type hints." |
| **E**vidence | How you will know it works | "Add pytest tests, including the known-answer case below, and run them." |

### Weak prompt
```text
Calculate IRR for my portfolio.
```

### Strong prompt
```text
I'm an analyst in Contoso Investments. data/cash_flows.csv has columns fund, investment,
date, type (contribution/distribution/nav), amount_usd. Contributions are negative.

Create portfolio_metrics.py that calculates XIRR, MOIC, TVPI and DPI per investment and per fund.
Treat the latest NAV as a terminal cash flow on its date. Use only pandas and the standard library.

Add tests in tests/test_portfolio_metrics.py, including this known answer:
-100 on 2020-01-01 and +150 on 2023-01-01 gives MOIC 1.50 and XIRR of about 14.46%.
Run the tests and show me the results.
```

## Working in steps

For anything non-trivial, split the work into steps and review between them:

1. **Plan:** "Before writing code, propose a plan and the file structure. Wait for my approval."
2. **Build:** "Implement step 1 only."
3. **Verify:** "Run the tests and explain any failures."
4. **Refine:** "Now add Excel export and handle missing NAVs."
5. **Document:** "Update the README with usage instructions."

## Useful prompt patterns

| Pattern | Example |
|---------|---------|
| Explain first | "Explain what `legacy_app/report.py` does before changing anything." |
| Known answer | "Here is a hand-calculated example. Add it as a test." |
| Edge cases | "List the edge cases this function should handle, then add tests for them." |
| Constrain scope | "Only modify `screening.py`. Don't touch the data files." |
| Self-review | "Review your change for bugs and security issues and summarize the risks." |
| Compare options | "Give me two approaches with pros and cons, then recommend one." |
| Teach me | "Explain this code as if I'm a finance analyst new to Python." |

## Reviewing Copilot's work

- **Read the diff.** Make sure every change is intended.
- **Run the code yourself**, as well as the tests Copilot ran.
- **Check numbers** against a hand calculation or a trusted spreadsheet.
- **Ask why.** "Why did you choose a 3-sigma threshold?" will surface assumptions.
- **Watch for invented facts** such as library functions, regulations, or methodology details that don't exist. Ask for sources and verify them.

## Common pitfalls

| Pitfall | Fix |
|---------|-----|
| The prompt is too vague, so the result is generic | Add context, file names, columns, and an example |
| Too much in one prompt | Break the work into steps |
| No tests, so errors go unnoticed | Always ask for tests and a known-answer case |
| Copilot changed files you didn't expect | State the scope explicitly |
| Secrets appear in code | Require environment variables, and review before committing |
