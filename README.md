# Elementary School Progress & Attendance

**Data Analyst / Data Strategist Take-Home Interview Project** · `Python` · `Statistical Modeling` · `Interactive Dashboard`

[← Back to my analytics portfolio](https://github.com/ksitcode00/portfolio-project)

- **Project Type:** Take-Home Interview Case Study (Synthetic SIS Dataset)
- **Scope:** 4 K–5 schools · 9 relational SIS tables · 3 academic years (`2023–24` to `2025–26`) · 4,141 student-year records
- **Tools & Verification:** Python (`pandas`, `statsmodels`), Jupyter, JavaScript, PowerPoint · 47 automated tests (`45 pytest` + `2 Node.js`)

---

## Executive Summary: From Messy SIS Data to Day-30 Leadership Decisions

### The Decision Problem
A newly appointed Level Director overseeing four elementary schools (**1,401** latest-year students) needed an actionable briefing before their first round of principal meetings. Surface-level district reporting creates three common traps for leadership:
1. Ranking schools on raw score averages without accounting for prior achievement or grade mix.
2. Relying on binary pass/fail proficiency cutoffs that conceal real student point gains.
3. Using chronic absence alone as the trigger for student support.

### Bottom-Line Impact
By auditing all **9 relational SIS tables**, enforcing strict denominator rules across enrollment and testing cohorts, and fitting **student-clustered OLS and logistic models**, this analysis **overturned two misleading surface headlines** and translated three years of historical records into a **prioritized 3-track action plan for 618 students (44.1% of enrollment)**:

- **Proved growth is happening beneath low proficiency:** While **82.2% (reading)** and **83.1% (math)** of students who started below Benchmark remained below in spring 2025–26, **90.5%** and **93.0%** of students below at both tests actually gained score points.
- **Prevented misallocated interventions:** Controlling for fall baseline, school, grade, and year (`R² = 0.931` / `0.937`) **shrank the apparent absence penalty by 88–93%** (from `-2.72 / -2.74` raw points to `-0.20 / -0.32` points per +5 pp absence) and showed **adjusted school-level differences were statistically indistinguishable from zero** (`p ≥ 0.23`).
- **Delivered end-to-end decision tools:** Packaged the findings into a **[Live 5-View Interactive Dashboard](https://ksitcode00.github.io/elementary-school-progress-analysis/)**, a **10-slide Executive Briefing Deck**, an **executed Notebook & PDF Report**, and a **unit-tested Python pipeline**.

**[Live Interactive Dashboard](https://ksitcode00.github.io/elementary-school-progress-analysis/)** · **[Analysis Notebook (with Outputs)](notebooks/fairmont_school_analysis.ipynb)** · **[Notebook PDF Report](notebooks/fairmont_school_analysis.pdf)** · **[Executive PowerPoint Deck](briefing/KaWaiSit_Level_Director_Briefing.pptx)** · **[Methodology](docs/methodology.md)**

![In 2025–26, 90.5% of reading students and 93.0% of math students who were below Benchmark at both tests gained score points. Across both subjects, 618 of 1,401 enrolled students were below at both tests in at least one subject.](figures/elementary-school-progress-overview.png)

---

## Results & Decision Impact at a Glance

| Analytical Question | Surface-Level Risk | Verified Result (Clustered Models) | Decision Impact |
| --- | --- | --- | --- |
| **Are struggling learners making progress?** | Binary proficiency rates (`82.2%` reading / `83.1%` math still below Benchmark) look stagnant. | **90.5% (reading)** and **93.0% (math)** of students below at both tests gained points, while **618 of 1,401 (44.1%)** still need sustained support (**254** in both subjects; **76** with incomplete two-subject testing). | Frame principal reviews around **accelerating existing growth** while concentrating support on the **618** identified students. |
| **Is attendance driving the score gap?** | Unadjusted regression shows a large drop (**-2.72** reading / **-2.74** math pts per +5 pp absence). | Adjusting for fall score, school, grade, and year shrinks the independent between-test absence association by **88–93%** to **-0.20 pts** (`95% CI: [-0.36, -0.04]`) and **-0.32 pts** (`[-0.48, -0.15]`). | Attendance campaigns alone will not close academic gaps—**pair barrier removal with direct instructional support**. |
| **Are some schools underperforming peers?** | Raw school averages invite school-level blame and league tables. | Adjusted Model 1 school contrasts vs. reference school are small (**-0.32 to +0.20 pts**), with all 95% CIs spanning zero (`p ≥ 0.23`). | Shift leadership focus from **school ranking** to **cross-school student risk tiers**. |
| **How should limited support be triaged?** | Treating all below-Benchmark or high-absence students identically dilutes capacity. | Standardized clustered logistic models show a **+26.2 pp persistence gap** (`p < 1e-25`, Holm-adjusted): **97.0% / 96.7%** for *Well Below* vs. **70.8% / 70.5%** for *Below*. Crossing the 618 students with a 10% annual absence threshold splits them into **143 overlap** vs. **475 academic-first** students. | Deploy a **dual-track support model** so the **475** lower-absence struggling learners are not missed by chronic-absence cutoffs. |

---

## Analytical Approach & Data Quality Audit

1. **Multi-table Relational Audit & Join Protection:** Checked keys, date overlaps, and coverage across all 9 SIS tables (`students`, `enrollments`, `assessment_results`, `attendance_daily`, `discipline_incidents`, `school_calendar`, `schools`, `teachers`, `teacher_assignments`). Aggregated daily attendance to student-year grain prior to joining to prevent denominator inflation, and surfaced data-governance limits upfront (14 employed teacher-year records missing assignment links; static program flags; inferred testing windows) so staffing and discipline remained qualified context rather than overstated headline claims.
2. **Strict Denominator Separation:** Used all **1,401** enrolled students for latest-year school profiles, spring-tested students for Benchmark status, and paired fall/spring records with valid between-test attendance (**3,653** reading pairs across **1,780** students; **3,606** math pairs across **1,779** students) for score-growth modeling.
3. **Confounding-Aware Modeling & Diagnostics:** Fit subject-specific OLS models (Model 1: fall baseline + school + grade + year; Model 2: + between-test absence) and exploratory logistic persistence models with **student-clustered standard errors** to handle repeated students across years. Verified functional form, residuals, leverage points, and demographic/program-label sensitivity checks, backed by **47 automated tests**.

---

## Recommended 3-Step Leadership Action Plan

1. **Verify Current Rosters & Grade-5 Handoffs:** Reconcile the **618** historically identified students against current-year enrollment—separating returning K–4 cohorts from former Grade 5 students transitioning to middle school.
2. **Prioritize Highest-Risk Tiers & Close Testing Gaps:** Focus progress-monitoring reviews on the *Well Below* tier (~97% spring persistence risk), the **254** dual-subject students, and the **76** students with incomplete two-subject testing.
3. **Run Dual-Track Support:** Coordinate attendance and instructional teams for the **143** overlapping students (≥10% annual absence), while preserving an academic-first intervention track for the **475** lower-absence students.

---

## Deliverables & Repository Structure

| Deliverable | Purpose |
| --- | --- |
| **[Live Interactive Dashboard](https://ksitcode00.github.io/elementary-school-progress-analysis/)** ([source](dashboard/README.md)) | Self-contained 5-view HTML briefing dashboard deployed via GitHub Pages (`docs/index.html`) for filtering schools, years, grades, and subjects alongside fixed three-year model estimates. |
| **[Executed Notebook](notebooks/fairmont_school_analysis.ipynb)** & **[PDF Report](notebooks/fairmont_school_analysis.pdf)** | Full Python workflow covering 9-table QC, EDA, OLS/logistic modeling, diagnostics, sensitivity checks, and interpretation—with rendered outputs and charts preserved. |
| **[Executive PowerPoint Deck](briefing/KaWaiSit_Level_Director_Briefing.pptx)** | Ten-slide Level Director briefing with editable charts and speaker notes ready for principal meetings. |
| **[Aggregate Outputs](learning_results/)** & **[Model Tables](model_results/)** | Exported CSV summary tables, regression coefficients, contrasts, diagnostics, and publication-ready charts. |
| **[Methodology](docs/methodology.md)** & **[AI Disclosure](docs/ai_disclosure.md)** | Detailed sample rules, statistical definitions, analytical ownership, and AI assistance disclosure. |

---

## Reproduce & Verify

The automated test suite (**45 Python `pytest` checks** + **2 Node.js dashboard checks**) validates transition denominators, clustered regression alignment, logistic standardization, and dashboard aggregation without requiring the raw CSVs:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt pytest
python -m pytest tests dashboard/test_export.py dashboard/test_model_export.py
node dashboard/test_dashboard.mjs
node dashboard/test_learning_needs.mjs
```

To re-run the full notebook from scratch (`Python 3.11+`), place the nine synthetic SIS CSVs listed in [Data Availability](data/README.md) inside `data/source/` and execute `notebooks/fairmont_school_analysis.ipynb`.

## Scope, Limitations & Ownership

- **Take-Home Interview Context:** Built as a Data Strategist take-home performance task using a synthetic multi-school SIS dataset. School names and keys are anonymized/synthetic; historical associations describe observed patterns rather than causal intervention effects.
- **Role & AI Disclosure:** I owned the analytical framing, multi-table QC strategy, statistical model choices, result verification, and leadership recommendations. OpenAI Codex assisted with implementation, dashboard scripting, and presentation formatting; see [docs/ai_disclosure.md](docs/ai_disclosure.md).
