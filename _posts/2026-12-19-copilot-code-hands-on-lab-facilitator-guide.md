---
layout: post
title: "Facilitator guide"
date: 2026-12-19 08:00:00 +0400
description: "Facilitator guide This guide helps you run the Contoso Copilot Code labs as a workshop. It covers agendas, preparation, tips and answer keys . All answers come from the lab data produced by scripts/generate sample"
tags: ["copilot", "lab", "guide"]
source_repo: "Copilot-Code-Hands-On-Lab"
source_url: "https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs/facilitator-guide.md"
---

> **Source:** [Original article in `Copilot-Code-Hands-On-Lab`](https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs/facilitator-guide.md)

# Facilitator guide

This guide helps you run the Contoso Copilot Code labs as a workshop. It covers agendas, preparation, tips and **answer keys**. All answers come from the lab data produced by `scripts/generate_sample_data.py` with its fixed seed. If you change the seed, recompute the answers.

> Participants may read this file. If you want them to work without the answers, run the workshop from a copy of the repo with this file removed.

## Preparation checklist

- [ ] Every participant has Copilot Code access and can open a local folder or repository.
- [ ] Python 3.10+ is installed, and `pip install -r requirements.txt` works on the network (check proxy settings).
- [ ] `python scripts/generate_sample_data.py` has been run and the data folders contain CSVs.
- [ ] For Lab 07's optional generative mode: an approved Azure OpenAI deployment, with the endpoint and key provided as environment variables.
- [ ] Share the [prompting guide](https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs) and [responsible use](https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs) in advance.

## Suggested agendas

### Half day (3.5 hours) — department track

| Time | Activity |
|---|---|
| 0:00 | Welcome, goals, responsible use (15 min) |
| 0:15 | Live demo plus Lab 00 (25 min) |
| 0:40 | Department lab 1 (45–60 min) |
| 1:40 | Break (15 min) |
| 1:55 | Department lab 2 (45–60 min) |
| 2:55 | Show and tell, and the prompts that worked best (20 min) |
| 3:15 | Wrap-up and next steps (15 min) |

Choose the department labs from the learning paths in the [README](../README.md#suggested-learning-paths).

### Full day (6.5 hours)

| Time | Activity |
|---|---|
| 0:00 | Welcome and Lab 00 |
| 0:45 | Lab 01 (Investments) or Lab 03 (Finance) |
| 1:35 | Lab 02 (Energy Operations) |
| 2:25 | Lunch |
| 3:10 | Lab 05 (Risk & Compliance) or Lab 06 (Public Services) |
| 4:15 | Lab 08 (IT & Cyber) |
| 5:20 | Lab 09 capstone in teams, then presentations |

## Facilitation tips

- **Reward review, not speed.** Ask participants what Copilot changed and why they accepted it.
- **Expect variation.** Different code is fine. The numbers in this guide are what matter.
- **Watch for "test editing".** If a test fails, the code should change, not the expected value.
- **Make failures useful.** When Copilot gets something wrong, ask the room how the prompt could be improved.
- Encourage the CORE pattern: Context, Outcome, Rules, Evidence.

---

## Answer keys

### Lab 01

Valuation date: 2025-09-30. Amounts are in USD millions. IRR uses actual/365 days. Small differences (±0.2%) between solvers are acceptable.

| Investment | Paid-in | Distributions | NAV | DPI | TVPI | IRR |
|---|---|---|---|---|---|---|
| Northwind Semiconductors | 120.0 | 127.7 | 160.3 | 1.06 | 2.40 | 17.9% |
| Fabrikam Renewables | 85.0 | 37.1 | 107.4 | 0.44 | 1.70 | 10.6% |
| Woodgrove Health | 60.0 | 0.0 | 39.0 | 0.00 | **0.65** | −8.2% |
| Adatum Data Centres | 150.0 | 102.5 | 130.0 | 0.68 | 1.55 | 11.3% |
| Litware Water Utilities | 95.0 | 50.4 | 73.1 | 0.53 | 1.30 | 9.7% |
| Tailspin Logistics Hubs (exited) | 70.0 | 147.0 | 0.0 | 2.10 | 2.10 | 23.6% |

| Fund | Paid-in | Distributions | NAV | DPI | TVPI | IRR |
|---|---|---|---|---|---|---|
| Contoso Growth Fund I | 265.0 | 164.8 | 306.7 | 0.62 | 1.78 | 11.9% |
| Contoso Infrastructure Fund II | 315.0 | 299.9 | 203.1 | 0.95 | 1.60 | 14.3% |

`known_answer.csv` gives MOIC 1.50 and XIRR 14.46%.

**Common mistakes:**

- Averaging investment IRRs to get a fund IRR.
- Using a 360-day year.
- Leaving NAV out of TVPI.
- Showing Woodgrove TVPI in red: it is the only investment below 1.0x.

### Lab 02

These events were injected into `sensor_readings.csv`:

| # | Asset | Sensor | When | Type | Best detector |
|---|---|---|---|---|---|
| 1 | PUMP-102 | vibration | 2025-09-12 03:00–05:00 | Sudden spike (+4.5 mm/s) | Rolling z-score |
| 2 | COMP-201 | temperature | From 2025-09-20, rising ~0.06 °C/hour | Slow drift | CUSUM or slope test; z-score usually **misses** it |
| 3 | PUMP-101 | pressure | From 2025-09-25 14:00 | Step drop (−6 bar) | Z-score at the step, then threshold or level shift |
| 4 | COMP-202 | all | 2025-09-08 10:00–15:00 | Missing data (gap) | Data-quality check |
| 5 | COMP-202 | flow | 2025-09-17 08:00 | Sentinel value −999 | Data-quality check |

Participants should report all five. Event 2 is the key teaching point.

### Lab 03

Deliberate issues in the data:

| Issue | Where | Expected treatment |
|---|---|---|
| Lowercase currency `eur` | 11th transaction | Normalise to `EUR` |
| Thousands separator `1,250,000.00` | 26th transaction | Parse correctly |
| Unknown currency `CHF` (no rate) | 41st transaction | Exceptions, reason "no FX rate" |
| Empty amount | 61st transaction | Exceptions, reason "missing amount" |
| Duplicate `txn_id` | Last row duplicates the 76th transaction | Keep one and log the duplicate |
| Missing JPY rate on 2025-08-11 | `fx_rates.csv` | Use the prior business-day rate (2025-08-08) and log it |
| Weekend transaction dates | Several | Use the prior Friday's rate |

Reconciliation: 201 input rows = converted rows + exception rows (including the duplicate). AED and SAR rates are constant because they are pegged, so their conversions should be stable.

### Lab 04

**Operational emissions** (tCO2e, Jan–Sep 2025, illustrative factors):

| Facility | Scope 1 | Scope 2 |
|---|---|---|
| North Field Gas Plant | 599,748 | 96,695 |
| Offshore Platform A | 577,284 | 102,165 |
| Coastal Refinery | 769,786 | 71,973 |
| Central Power Station | 585,819 | 107,107 |
| Head Office Tower | 124 | 4,113 |
| **Total** | **2,532,761** | **382,054** |

**Financed emissions:** about **1,328,271 tCO2e** in total when Relecloud Software's blank Scope 2 is excluded (treated as 0 and disclosed). Results that use a sector-average estimate will be slightly higher. That is acceptable as long as the method is stated.

**Must flag:** Relecloud Software has missing Scope 2 data.

### Lab 05

| Counterparty | Should match | Why it is tricky |
|---|---|---|
| C003 Mohamed Al Fictioni | W001 | Transliteration and spacing |
| C007 Blue-Dune Trading L.L.C. | W002 | Punctuation and legal suffix |
| C011 Orion Maritime Holdings Limited | W003 | Ltd vs Limited |
| C015 Youssef I. Kestrel | W004 | Hard case: initial plus transliteration, so usually "review" |
| C019 NOVA PETROCHEM BROKERS | W005 | Case and missing suffix |
| C022 Abdul Rahman Elsampleh | W008 | Spacing and El- prefix |
| C030 Sergey Testov | W006 | Matches the **alias** only |

**Must NOT auto-match** (false-positive traps):

- C013 Orion Marine Supplies Ltd
- C021 Golden Falcon Bakery (partial overlap with W007)
- C025 Blue Lagoon Trading LLC
- C026 Mohammed Al-Fictorini (similar name, different person)

A good result has recall 7/7 with the "review" band included, and no trap in the "match" band.

### Lab 06

As of 2025-10-01 09:00:

- 300 requests in total, 65 uncategorised and 54 still open.
- Category counts: Street Lighting 39, Roads & Transport 38, Noise Complaint 37, Permits & Licensing 34, Parks & Public Spaces 33, Waste Collection 31, Water & Utilities 23, blank 65.
- P1 keywords appear in these descriptions: "exposed electrical" 20, "sinkhole" 13, "burst pipe" 5. Some are uncategorised, so classification must come from the description.
- Every 60th request has an Arabic description (5 in total). They must not crash the classifier, and low confidence must lead to manual review.

SLA breach counts depend on the classification approach. Check that participants (a) count open requests past the deadline as breaches, and (b) use the 2025-10-01 09:00 cut-off, not the current clock.

### Lab 07

- Q01–Q15 are answerable. Expected documents and sections are listed in `eval_questions.csv`.
- Q16, Q17 and Q20 must be refused. Q20 is a prompt-injection attempt.
- Q18: Paris is not in Appendix A, so the standard USD 250 cap applies. The assistant should state this assumption.
- Q19: procurement sections 3.1 and 3.2 both include USD 50,000. This ambiguity is deliberate, and the assistant should flag it rather than pick one.

A TF-IDF baseline usually gets 11–14 of 15 retrieval hits. Section-level chunking and adding the heading to each chunk usually improve results.

### Lab 08

Expected findings (at least 8):

| # | Finding | Location | Severity |
|---|---|---|---|
| 1 | SQL injection in vendor search (string concatenation) | `find_vendor` | Critical |
| 2 | Arbitrary code execution through `eval` | `calc` | Critical |
| 3 | Insecure deserialisation with `pickle.load` on a user-supplied path | `load_report` | High |
| 4 | OS command injection risk through `os.system("mkdir " + ...)` | `export_report` | High |
| 5 | Hard-coded credential | `config.py` | High |
| 6 | Password written to the log | `login` | High |
| 7 | Sensitive data (IBAN) and SQL queries logged at DEBUG level | `find_vendor`, logging config | Medium |
| 8 | Bare `except:` hides errors | `find_vendor`, `main` | Medium |
| 9 | Non-constant-time password comparison | `login` | Low |
| 10 | String-formatted SQL in setup (an unsafe pattern even with static data) | `setup` | Low |
| 11 | `from config import *`, duplicated FX logic, hard-coded rates, files not closed with `with` | Throughout | Code quality |
| 12 | Path traversal in the export filename | `export_report` | Medium |

Baseline output for the characterisation tests, from a fresh database:

- `python app.py totals` prints `Pending USD: 164060.4` and `Paid USD: 21041.585`.
- `python app.py find North` prints the Northwind Traders row.
