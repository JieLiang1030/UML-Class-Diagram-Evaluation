# Replication Package — README

## 1. Provenance of the Reference Class Diagrams

The three public reference class diagrams (Parking Lot, Online Movie, and Stack Overflow)
originate from the publicly available professional portfolio of **Mr. Rajat Srivastava**:
- Portfolio: https://rajat19.github.io/
- System-design section (source of the three reference diagrams):
  https://rajat19.github.io/system-design/system-designs/parking-lot.html
 https://rajat19.github.io/system-design/system-designs/movie-booking.html
https://rajat19.github.io/system-design/system-designs/stack-overflow.html

According to the portfolio (accessed December 2026), the creator is a practicing software
engineer with **more than eight years of software-development experience**, holding senior and
lead engineering positions at multiple technology companies:

| Period | Position | Company (Location) |
|---|---|---|
| Dec 2026 – present | Principal Engineer | Atlassian (Bangalore, India) — cloud-migration performance prediction for JIRA and Confluence (Kotlin/Spring/Python/Databricks/MLOps/LLM) |
| May 2024 – Dec 2026 | Staff Software Engineer | Indeed.com (Hyderabad, India) — recommendation system for Indeed Talent Scout; led a team of 7 (Java/Spring/React/MongoDB/LLM) |
| May 2022 – Apr 2024 | Senior Software Engineer | Indeed.com — international business unit; led a team of 5; designed the Indian language detection and indexing module (Java/React/Kafka) |
| Aug 2021 – Apr 2022 | Senior Software Engineer | Myntra (Bangalore) — storefront performance at millions of concurrent users (Golang/Redis/Postgres) |
| Dec 2020 – Jul 2021 | Senior Software Engineer | Paytm (Noida) — reward distribution systems; cashback and scratch-card features; Paytm Rockstar award |
| Aug 2018 – Dec 2020 | Software Engineer | Paytm — core reward engine (millions of transactions); fraud detection |
| Jun 2017 – Aug 2018 | Software Developer | Smartprix (Noida) — price-comparison engine; mobile app |

Education: B.Tech in Computer Science, Ajay Kumar Garg Engineering College, Ghaziabad, India
(2013–2017; aggregate 80.72%). Relevant coursework: data structures, algorithms, software
engineering, web development.

Selected recognitions (per the portfolio): Paytm Rockstar Award (2019, 2020); Indeed Fall
Hackathon Runner-Up (2024, 2025); Letter of Appreciation from the Governor of Uttar Pradesh
(2016, state-level project).

The fourth reference diagram (SoC Learning Platform) was developed by the authors of this
study and was not publicly available before the experiments.

Quality assessment: the three public cases were evaluated by the three authors of this paper
using the criteria and Likert-scale protocol described in Section 3.1 of the manuscript; only
cases scoring above 4.5 on average were selected (scores reported in Table 1).

## 2. Package Contents

For each of the four cases (`Parking Lot`, `Online Movie`, `Stack Overflow`,
`SoC Learning Platform`):

| Item | Description |
|---|---|
| `Prompt(SystemRequirement).txt` | The standardized initial-generation prompt (instruction + full requirement text) submitted to every model, verbatim |
| `ExpertPlantUML.txt` / `ExpertClassDiagram.png` / `expert-class-diagram.xmi` | Reference (gold-standard) diagram in PlantUML, rendered PNG, and XMI formats |i
| `LLMs(ClassDiagram)/` | Each model's initial one-shot output (PNG + PlantUML), no selection or filtering applied |
| `afterRepair/` | Repaired diagrams (PNG + PlantUML) per model for each applicable repair task: core-class repair, coupling repair, inheritance repair, and design-rule repair |

## 3. Coverage

The evaluation comprises 15 model–case pairs (GPT-4.0, o1-preview, DeepSeek-R1 on all four
cases; GPT-6 Sol on the three cases of the follow-up collection). Repair tasks were applied
only where applicable (see Sections 4.2.1 and 4.2.3 of the manuscript for the eligibility
rules); pairs without an applicable repair stage are omitted from the corresponding folders.

## 4. Interaction Logs

Complete interaction logs (prompts, model responses, timestamps) are included for the
follow-up sessions conducted in the 2026-10-30 to 2026-11-25 collection window.
Logs from the 2025 first-round sessions could not be recovered: the web-proxy platforms and
the API provider (SiliconFlow) do not retain session histories. All input/output artifacts
(diagrams) for every run are preserved in this package.

## 5. Note on Prompt Language

Prompts are presented in English in the manuscript for readability; the original interaction
logs preserve the exact wording as executed (occasionally mixed-language).
