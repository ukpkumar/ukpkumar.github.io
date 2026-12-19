---
layout: post
title: "Contoso Prompt Library for Copilot Code"
date: 2026-12-19 08:00:00 +0400
description: "Contoso Prompt Library for Copilot Code These 30 prompts are ready to copy and paste, organized by Contoso department. Replace anything in brackets with your own details. > Before you start: use synthetic or approved"
tags: ["copilot", "lab", "guide"]
source_repo: "Copilot-Code-Hands-On-Lab"
source_url: "https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs/prompt-library.md"
---

> **Source:** [Original article in `Copilot-Code-Hands-On-Lab`](https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs/prompt-library.md)

# Contoso Prompt Library for Copilot Code

These 30 prompts are ready to copy and paste, organized by Contoso department. Replace anything in `[brackets]` with your own details.

> **Before you start:** use synthetic or approved data only. Never paste confidential deal data, personal information, credentials, or classified material into a prompt. See [responsible-use.md](https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs).

**Contents**

- [Investments: Private Equity & Infrastructure](#investments-private-equity--infrastructure) (1–5)
- [Investments: Due Diligence & Research](#investments-due-diligence--research) (6–8)
- [Energy: Operations & Asset Integrity](#energy-operations--asset-integrity) (9–13)
- [Corporate: Risk, Compliance & Sustainability](#corporate-risk-compliance--sustainability) (14–17)
- [Corporate: Group Finance & Treasury](#corporate-group-finance--treasury) (18–20)
- [Public Services: Citizen Services Directorate](#public-services-citizen-services-directorate) (21–24)
- [Technology: Data & Platforms](#technology-data--platforms) (25–27)
- [Technology: Code Quality & Cyber Security](#technology-code-quality--cyber-security) (28–30)

---

## Investments: Private Equity & Infrastructure

### 1. Portfolio return calculator (IRR, MOIC, TVPI, DPI)
```text
Build a Python tool that reads a CSV of cash flows (columns: fund, investment, date, type [contribution/distribution/nav], amount_usd) and calculates XIRR, MOIC, TVPI, DPI and RVPI per investment, per fund, and for the total portfolio. Export the results to Excel with one sheet per level, add pytest unit tests with known-answer examples, and include a short README explaining each metric.
```
*Hands-on version: [Lab 01](https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs)*

### 2. DCF valuation model
```text
Create a Python DCF valuation module for a [sector, e.g. semiconductors / renewable energy / district cooling] company. Inputs: five-year revenue forecast, EBITDA margin, capex, change in working capital, tax rate, WACC, and terminal growth rate. Output enterprise value, equity value, and a sensitivity table of WACC versus terminal growth. Add a command-line interface, docstrings, and tests that check the terminal value formula.
```

### 3. Deal pipeline tracker
```text
Build a lightweight web app (FastAPI backend + React frontend) for the Contoso Investments deal pipeline. Each deal has: name, sector, geography, stage (Origination, Screening, Due Diligence, Investment Committee, Closed, Declined), ticket size in USD, deal lead, and next steps. Include a Kanban board, filters by sector and geography, and a summary dashboard. Use SQLite for local storage, seed it with 20 fictional deals, and include setup instructions in a README.
```

### 4. Scenario and stress testing
```text
Write a Python script that stress-tests a multi-asset portfolio (private equity, infrastructure, real estate, private credit, public equities) under these scenarios: oil price shock of -40%, interest rates +300bps, USD strengthening 15%, and a global recession. Read portfolio weights and sensitivities from a YAML config, output the NAV impact per asset class and in total, and create matplotlib charts. Make it easy to add new scenarios in the config without code changes.
```

### 5. Cap table and exit waterfall
```text
Create a Python module that models a cap table across funding rounds (common shares, preferred with 1x liquidation preference, participating and non-participating, and an option pool) and calculates the exit waterfall payout per shareholder for a list of exit values. Include tests covering edge cases (exit below total preference, conversion decisions) and a Jupyter notebook that walks through an example.
```

## Investments: Due Diligence & Research

### 6. Due diligence document summarizer
```text
Build a Python tool that takes a folder of PDF and Word due diligence documents, extracts the text, and produces a structured markdown summary per document with these sections: key financials, risks, legal red flags, management team, and open questions. Call a configurable Azure OpenAI endpoint whose settings are read from environment variables. Never hard-code keys. Add logging, handle unreadable files gracefully, and include a --dry-run flag that skips the model call.
```

### 7. Comparable companies screener
```text
Write a script that loads a CSV of public company financials and screens comparable companies for a target by sector, region, revenue range, and growth rate. Calculate EV/EBITDA, EV/Revenue, and P/E multiples with median, mean, and interquartile range, exclude outliers beyond a configurable threshold, and export a formatted Excel comps table.
```

### 8. Bilingual (English/Arabic) investment summary
```text
Create a Python tool that generates a one-page PDF investment summary in both English and Arabic from a JSON input (company name, sector, investment thesis, key metrics, risks). Render right-to-left Arabic text correctly with proper shaping, use a consistent Contoso template with a header and footer, and include a sample JSON file with fictional data.
```

## Energy: Operations & Asset Integrity

### 9. Equipment sensor anomaly detection
```text
Build a Python tool that reads hourly sensor readings (asset_id, timestamp, temperature_c, vibration_mm_s, pressure_bar, flow_m3_h) for pumps and compressors, detects anomalies using a rolling z-score and a configurable threshold per sensor, and writes an alerts CSV with asset, time, sensor, value, and severity. Plot each asset's readings with anomalies highlighted, and add tests using a small synthetic series with known anomalies.
```
*Hands-on version: [Lab 02](https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs)*

### 10. Predictive maintenance scoring
```text
Using the sensor dataset in [path], engineer features (rolling means, rates of change, time since last maintenance) and train a simple, explainable model that estimates the probability of failure in the next 7 days for each asset. Compare a logistic regression baseline with a gradient-boosted model, report precision and recall, explain the top features, and save the model and a scoring script.
```

### 11. Production and downtime daily report
```text
Create a Python script that reads daily production volumes and downtime events per facility from Excel, calculates uptime percentage, production versus plan, and the top 5 downtime causes by lost volume, then generates an HTML daily operations report with tables and charts that can be emailed to the operations leadership team.
```

### 12. Permit-to-work and HSE incident analyzer
```text
Build a Streamlit app that loads HSE incident records (date, site, category, severity, description, corrective_action, status) and shows incident trends by site and category, overdue corrective actions, and the lost-time injury frequency rate (LTIFR). Add a text search over descriptions and a CSV export of filtered records. Use fictional sample data.
```

### 13. Pipeline integrity inspection tracker
```text
Design a data model and FastAPI service to track pipeline integrity inspections: segments, inspection type (ILI, visual, ultrasonic), date, findings, wall-loss percentage, and remediation due date. Add endpoints to list segments by risk (wall loss above a threshold or overdue inspection), validation with pydantic, and tests. Seed it with fictional data.
```

## Corporate: Risk, Compliance & Sustainability

### 14. ESG scoring dashboard
```text
Build a Streamlit dashboard that loads ESG data for portfolio companies (Scope 1, 2 and 3 emissions, board diversity, governance incidents, renewable energy share) and calculates a weighted ESG score per company and per sector. Let users adjust the weights in the UI, show trends over time, and highlight companies below a configurable threshold.
```

### 15. Financed emissions calculator (PCAF)
```text
Write a Python module that calculates financed emissions using the PCAF approach (attribution factor = outstanding investment / EVIC). The input is a CSV of holdings with company Scope 1 and 2 emissions, and the output is total financed emissions, carbon intensity per USD million invested, and a breakdown by sector. Document every assumption in the README and include tests.
```
*Hands-on version: [Lab 04](https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs)*

### 16. Counterparty watchlist screening
```text
Design and implement a Python service that screens counterparty names against a watchlist CSV using fuzzy matching. Handle transliteration variants (for example Mohammed / Mohamed / Muhammad, Al / El, hyphens and spacing) and company suffixes (LLC, Ltd, FZE, PJSC). Return match scores, flag results above a configurable threshold for manual review, and write an append-only audit log of every screening request.
```
*Hands-on version: [Lab 05](https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs)*

### 17. Concentration and exposure limits report
```text
Create a script that reads holdings data and reports concentration by sector, country, currency, and single counterparty. Flag every exposure that breaches the limits defined in a YAML config, and generate an HTML report with tables and charts suitable for a risk committee pack.
```

## Corporate: Group Finance & Treasury

### 18. Quarterly portfolio report automation
```text
Automate the quarterly portfolio report: read valuation data from the Excel files in a folder, consolidate them, compute quarter-over-quarter NAV changes, and generate a PowerPoint deck with python-pptx containing a title slide, a portfolio summary table, a NAV bridge (waterfall) chart, and the top 10 contributors and detractors.
```

### 19. Multi-currency FX consolidation
```text
Write a Python module that converts multi-currency transactions (AED, USD, EUR, GBP, JPY and others) into USD and a configurable reporting currency, using historical daily FX rates from a CSV. Support spot, month-end, and monthly-average rate methods. When a date has no rate (weekends, holidays), use the most recent previous rate and log it. Include tests for each method and for missing rates.
```
*Hands-on version: [Lab 03](https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs)*

### 20. Excel model auditor
```text
Build a tool using openpyxl that scans an Excel financial model and reports: hard-coded numbers inside formulas, broken references (#REF!), formulas that are inconsistent across a row, circular references, and hidden sheets. Output a markdown findings report with sheet and cell references and a severity for each finding.
```

## Public Services: Citizen Services Directorate

### 21. Service request triage API
```text
Build a FastAPI service for citizen service requests. Each request has id, submitted_at, channel (app, web, call centre, walk-in), category, description, and district. Classify uncategorized requests with keyword rules, assign a priority and an SLA (e.g. Critical 4h, High 24h, Medium 72h, Low 7 days), and expose endpoints to submit, list, and filter requests and to report SLA breaches. Add pydantic validation and tests.
```
*Hands-on version: [Lab 06](https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs)*

### 22. Accessible public-facing web form
```text
Create an accessible, bilingual (English and Arabic, with right-to-left support) web form for submitting a service request. Meet WCAG 2.2 AA: proper labels, keyboard navigation, visible focus states, error messages linked to fields, and sufficient colour contrast. Validate on the client and server, and add automated accessibility checks with axe-core.
```

### 23. Open data publishing pipeline
```text
Write a pipeline that takes an internal dataset of [service usage statistics], removes or aggregates any personal data (k-anonymity of at least 10 per group), validates the schema, and publishes CSV and JSON files with a metadata file (title, description, licence, update frequency, column definitions). Add tests proving that no group in the output has fewer than 10 records.
```

### 24. Service performance dashboard
```text
Build a dashboard that reports, by service and district, the request volumes, the median and 90th-percentile resolution times, the SLA compliance percentage, and customer satisfaction scores. Include month-over-month trends and allow export of each view to CSV. Use the synthetic data in [path].
```

## Technology: Data & Platforms

### 25. Portfolio KPI data pipeline
```text
Create a Python data pipeline that ingests portfolio company KPIs from CSV and Excel uploads, validates them with a schema (pandera or pydantic), stores them in a SQL database, and flags anomalies such as revenue changes of more than 30% quarter-over-quarter. Structure the project with clear modules, configuration, logging, and tests.
```

### 26. Power BI–ready star schema
```text
Design a star schema for investment portfolio reporting: fact tables for cash flows and valuations, and dimension tables for fund, company, sector, geography, date, and currency. Generate the SQL DDL, a Python script that populates it with synthetic data, and sample DAX measures for IRR, MOIC, and NAV.
```

### 27. Internal policy knowledge assistant (RAG)
```text
Build a retrieval-augmented assistant that answers questions over the Contoso policy documents in [folder]. Start with local keyword or embedding retrieval, then add an optional Azure OpenAI and Azure AI Search backend configured through environment variables. Every answer must cite the source document and section, and the assistant must reply "I don't know based on the available policies" when the answer is not in the documents. Include an evaluation set of 10 questions with expected sources.
```
*Hands-on version: [Lab 07](https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs)*

## Technology: Code Quality & Cyber Security

### 28. Legacy code modernization
```text
Review this codebase [or folder path] and create a modernization plan that identifies outdated libraries, security vulnerabilities, missing tests, and duplicated logic, ranked by risk and effort. Then write characterization tests that capture the current behaviour, refactor the highest-priority module, and explain every change.
```
*Hands-on version: [Lab 08](https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs)*

### 29. Security code review
```text
Perform a security review of this repository. Look for hard-coded credentials, SQL injection, command injection, insecure deserialization, use of eval, missing input validation, overly permissive access, and sensitive data written to logs. Present the findings in a table with severity, file, line, and recommended fix, then fix the critical and high issues and add tests that prove they are fixed.
```

### 30. Documentation and onboarding generator
```text
Analyse this repository and generate onboarding documentation: an architecture overview with a Mermaid diagram, setup steps, how to run the tests, the main modules and what they do, configuration and environment variables, and a "first good tasks" list for new engineers. Do not invent features. Only describe what exists in the code.
```

---

## Tips for better results

- **Be specific:** name the language, framework, inputs, outputs, and file formats.
- **Give context:** say who the output is for (e.g. Investment Committee, Risk Committee, operations leadership, citizens).
- **Ask for tests:** known-answer tests catch financial and logic errors early.
- **Iterate:** start small, review the result, then ask for refinements.
- **Verify:** always check generated calculations against a known example before relying on them.

More guidance: [prompting-guide.md](https://github.com/ukpkumar/Copilot-Code-Hands-On-Lab/blob/main/docs).
