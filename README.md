# Elementary School Progress & Attendance

**Data Analyst / Data Strategist Take-Home Interview Project** · `Python` · `Statistical Modeling` · `Interactive Dashboard`

[← Back to my analytics portfolio](https://github.com/ksitcode00/portfolio-project)

- **Project Type:** Take-Home Interview Case Study (Synthetic Student Information System Dataset)
- **Scope:** 4 K–5 schools · 9 relational SIS tables · 3 academic years (`2023–24` to `2025–26`) · 4,141 student-year records
- **Tools & Verification:** Python (`pandas`, `statsmodels`), Jupyter, JavaScript, PowerPoint · 47 automated tests (`45 pytest` + `2 Node.js`)

**[Live Interactive Dashboard](https://ksitcode00.github.io/elementary-school-progress-analysis/)** · **[Analysis Notebook (with Outputs)](notebooks/fairmont_school_analysis.ipynb)** · **[Notebook PDF Report](notebooks/fairmont_school_analysis.pdf)** · **[Executive PowerPoint Deck](briefing/KaWaiSit_Level_Director_Briefing.pptx)** · **[Methodology](docs/methodology.md)**

---

## The 30-Second Story

- **The Problem:** A new school director overseeing four K–5 schools (`1,401` students) needed a first-30-day briefing before meeting principals. Looking only at raw school averages or pass/fail rates would point leadership toward the wrong conclusions.
- **The Biggest Twist:** **82%–83%** of students who started below Benchmark still missed Benchmark in spring—yet **90.5% (reading)** and **93.0% (math)** of those persistently below-Benchmark students still gained score points. Meanwhile, after jointly adjusting for fall starting scores, grade, school, and year, what looked like a large attendance association (**-2.7 pts**) shrank by **88–93%** to a modest within-year increment, and adjusted school differences against the reference school stayed within **±0.15 SD** with confidence intervals spanning zero.
- **The Outcome:** Instead of blaming individual schools or relying only on chronic-absence lists (which would miss **77%** of identified struggling learners), I delivered a **3-step action plan** for **at least 618 identified students** (an observed lower bound, alongside `205` additional students with incomplete two-subject pairing and no observed persistent-below pattern), a **[Live 5-View Dashboard](https://ksitcode00.github.io/elementary-school-progress-analysis/)**, and a **10-slide executive deck**.

![2025–26 fall-to-spring results: 90.5% of reading students and 93.0% of math students who were below Benchmark at both tests gained score points. Across both subjects, 618 of 1,401 enrolled students were below at both tests in at least one subject.](figures/elementary-school-progress-overview.png)

### Walkthrough Roadmap
- [The Setup: What I Was Handed](#the-setup-what-i-was-handed)
- [Step 1 — Auditing 9 Tables Before Plotting Anything](#step-1--auditing-9-tables-before-plotting-anything)
- [Step 2 — Getting the Lay of the Land: Why Raw Averages Mislead](#step-2--getting-the-lay-of-the-land-why-raw-averages-mislead)
- [Step 3 — First Big Twist: "Below Benchmark" ≠ "No Progress"](#step-3--first-big-twist-below-benchmark--no-progress)
- [Step 4 — Stress-Testing Assumptions with Clustered Models](#step-4--stress-testing-assumptions-with-clustered-models)
- [Step 5 — Finding the Real Leverage: Starting Severity, Overlaps & Grade Handoffs](#step-5--finding-the-real-leverage-starting-severity-overlaps--grade-handoffs)
- [Step 6 — Turning Insights into a 3-Step Director Playbook](#step-6--turning-insights-into-a-3-step-director-playbook)

---

## Step-by-Step Walkthrough

### The Setup: What I Was Handed

Imagine stepping in as a newly hired **Level Director** responsible for four elementary schools (**Cedar Ridge**, **Harper Creek**, **Lincoln Park**, and **Meadowbrook**). Before your first round of principal check-ins, you receive **nine raw tables** from the district's Student Information System (SIS) covering three school years (`2023–24` to `2025–26`) and one broad prompt: *Tell me who our schools serve, how students are progressing, and what I should ask principals first.*

It is tempting in a take-home task to load the test scores, compute school averages, and make a bar chart. Here is why that fails—and the step-by-step reasoning I used to avoid those traps.

---

### Step 1 — Auditing 9 Tables Before Plotting Anything

#### What problem I encountered
When I inspected all nine tables (`students`, `enrollments`, `assessment_results`, `attendance_daily`, `discipline_incidents`, `school_calendar`, `schools`, `teachers`, `teacher_assignments`), four structural traps jumped out immediately:
1. **Different row grains:** `enrollments` has one row per student-year, `attendance_daily` has one row per student-day, and `assessment_results` has multiple test windows and subjects per year. A naive SQL/pandas join multiplies rows and corrupts every denominator.
2. **Midyear mobility & unequal calendars:** Some students enrolled or exited midyear (especially at Cedar Ridge). Dividing missed days by a fixed 180-day year would artificially make transfer students look less absent than they were.
3. **Missing metadata & fixed labels:** Official district testing windows were not supplied, program labels (English Learner, Economic Disadvantage, Special Education) were static across years rather than updated annually, and **14 employed teacher-year records lacked assignment links**.
4. **Unequal testing coverage:** Not every enrolled student took both fall and spring tests, and paired-test students tended to stay enrolled longer than unpaired students.

#### My reasoning & decision
Before running a single model, I built a strict data-cleaning contract:
- **Summarize before joining:** Rolled daily attendance up to the exact days each student was *actually enrolled* (`absent_days / enrolled_instructional_days`), and calculated **between-test absence** strictly between each student's observed fall and spring test dates.
- **Separate the denominators:** Instead of forcing one sample onto every question, I defined three clean populations:
  - *All 1,401 enrolled students (2025–26)* → school profiles and total student support counts.
  - *Spring-tested students* → overall Benchmark proficiency snapshots.
  - *Paired fall + spring records with valid between-test attendance* (`3,653` reading pairs; `3,606` math pairs) → growth and regression models.
- **Keep weak tables honest:** Because 14 teacher-year rows lacked assignments, I treated staffing and discipline as *verification questions for principals* rather than headline findings.

> **Why this led to Step 2:** With clean, leak-free tables in place, I needed to understand *who* each school serves before trying to judge any test score differences between them.

---

### Step 2 — Getting the Lay of the Land: Why Raw Averages Mislead

#### What I found
Exploring the baseline school profiles revealed four very different campus realities:
- **Divergent enrollment trends:** Over three years, Cedar Ridge (`322 → 351`, `+9.0%`) and Lincoln Park (`342 → 376`, `+9.9%`) grew steadily, while Harper Creek (`358 → 349`, `-2.5%`) and Meadowbrook (`342 → 325`, `-5.0%`) shrank.
- **Different student mixes:** Lincoln Park had the highest English Learner share (`15.7%`), Meadowbrook had the highest Special Education share (`15.7%`), and Cedar Ridge had the highest Economic Disadvantage share and midyear turnover.
- **Hidden tail in attendance:** Average absence rates improved at every school down to **`5.2%–5.7%`** in 2025–26—looking healthy on paper. Yet the 90th percentile sat around **`12%–14%`**, showing that attendance problems were concentrated in a smaller high-absence group rather than spread evenly.
- **Raw proficiency gaps:** In spring 2025–26, Reading At/Above Benchmark ranged from **`53.6%` (Lincoln Park)** and **`54.1%` (Meadowbrook)** up to **`56.2%` (Harper Creek)** and **`61.3%` (Cedar Ridge)**; Math ranged from **`52.8%` (Meadowbrook)** up to **`62.2%` (Harper Creek)**.

#### My reasoning → Moving to Step 3
A single spring proficiency rate blends together kindergarteners and fifth graders, students who started far behind in fall, and students who moved in midyear. Before assuming that two schools were "failing" or that low spring proficiency meant students weren't learning, I needed to **follow the exact same students from fall to spring**.

---

### Step 3 — First Big Twist: "Below Benchmark" ≠ "No Progress"

#### What problem I tested
If a student finishes spring still "Below Benchmark," does that mean they stagnated all year? I tracked every student with paired fall and spring scores in 2025–26—looking both at **whether they crossed the Benchmark threshold** and **how many raw score points they gained**.

#### What I found (the first surprise)
- **The pass/fail headline looked bleak:** Among students who started below Benchmark in fall 2025–26, **`82.2%` in Reading** and **`83.1%` in Math** were *still* below Benchmark in spring.
- **The point-gain view flipped the story:** Among the students below Benchmark at *both* fall and spring tests, **`90.5%` in Reading** and **`93.0%` in Math** actually **gained score points**! Even better, median paired growth was positive across **every single school, grade, and subject** (`+4 to +22` points in Reading; `+3.5 to +21.5` points in Math).

![Comparing spring status with fall-to-spring score gains across schools](learning_results/learning_progress_and_status.png)

*How to read this chart:* Left-to-right, students who remained below Benchmark (status) were still overwhelmingly moving upward in score points (growth). Because these scores sit on a vertical K–5 scale (without external growth targets, and alongside some regression to the mean after selecting fall-below cohorts), positive gains show students are *not* stagnating rather than proving growth is fast enough to close the gap—a far fairer starting point for principal conversations than "82% failed."

Next, I broke down *how* students transitioned between fall starting tiers (`Well Below`, `Below`, `At/Above`) and spring tiers:

![Fall to spring performance-level transitions across reading and mathematics](learning_results/fall_spring_status_transitions.png)

*What popped out:* Students who started in **Below** occasionally crossed into **At/Above**, whereas almost nobody starting in **Well Below** crossed the Benchmark bar in a single year—even when they gained points.

> **Why this led to Step 4:** Binary cutoffs hide growth, while raw averages hide starting differences. Next, I needed to stress-test the two biggest assumptions leadership teams make: *(1) Are some schools genuinely outperforming others? (2) Is missing school the main reason scores are lower?*

---

### Step 4 — Stress-Testing Assumptions with Clustered Models

#### What problem I encountered
Looking at raw numbers alone, attendance looked like an overwhelming driver: every **+5 percentage points of absence** between tests was linked to **-2.72 Reading points** and **-2.74 Math points**.

At the same time, I spotted a statistical trap in the 3-year dataset: **`1,211` Reading students** and **`1,204` Math students** appeared in multiple school years. If I ran standard regression (`OLS`), the model would pretend two records from the same child were two completely independent children, artificially shrinking confidence intervals and overstating significance.

#### How I modeled it (in plain English)
Across **`3,653` Reading pairs** (`1,780` students, residual `SD = 5.67` pts) and **`3,606` Math pairs** (`1,779` students, residual `SD = 5.76` pts), I fit two subject-specific regression models using **student-clustered standard errors**:
- **Model 1 (Fair School Comparison):** Compares each school against **Cedar Ridge** (`school_id = 101`) after holding **fall starting score, grade level, and school year** constant.
- **Model 2 (Within-Year Incremental Absence Association):** Adds **between-test absence** (per +5 percentage-point step) on the exact same students. Adding absence increased `R²` by less than **`0.001`** (`0.9314 → 0.9315` in Reading; `0.9363 → 0.9366` in Math, where baseline score and K–5 grade spread already drive `R² ≈ 0.93`).
- I also checked residual plots, leverage points, joint curvature/interaction specification tests (`p > 0.76`), and sensitivity fits adding fixed EL, Economic Disadvantage, and SPED flags (where the within-year absence association remained stable at `-0.25` pts, `p = 0.002` in Reading and `-0.36` pts, `p < 0.001` in Math).

#### Twist 1 — Adjusted school differences were small and uncertain
Once students' fall starting scores, grades, and years were held constant, contrasts **relative to Cedar Ridge** shrank to **between `-0.32` and `+0.20` score points**—and every 95% confidence interval crossed zero (overall school-factor F-test `p = 0.200` in Reading, `0.748` in Math; all contrasts vs. Cedar Ridge `p ≥ 0.23`).

![Adjusted school score contrasts with 95% clustered confidence intervals](model_results/model1_school_contrasts.png)

*Takeaway for the Director:* All 95% confidence intervals vs. Cedar Ridge lie between **`-0.86` and `+0.73` points**—roughly within **`±0.15 SD`** of the `~5.7`-point residual standard deviation. While non-significance does not prove schools are strictly identical, the intervals rule out large school-level performance gaps and show raw spring percentages mainly reflect *who arrived at each school in the fall*.

#### Twist 2 — The within-year attendance association shrank by 88–93%
When comparing students after jointly adjusting for fall score, grade, school, and year, the per-+5pp between-test absence association dropped from **`-2.72` / `-2.74` raw points** down to **`-0.20` Reading points** (`95% CI: [-0.36, -0.04]`, `p = 0.016`) and **`-0.32` Math points** (`[-0.48, -0.15]`, `p < 0.001`).

![Raw vs adjusted association between 5 percentage points higher between-test absence and spring score](model_results/attendance_raw_vs_adjusted.png)

*Why did it shrink so much?* Students who missed more school during the year often **already started further behind in the fall** (reflecting joint adjustment across baseline, grade, school, and year—and prior-year absences can already be baked into fall scores). Model 2 isolates the **within-year between-test incremental association**: current-year absence still shows a modest, statistically significant negative link—especially in Math—but **fixing attendance alone will not make up large academic gaps without direct instructional support**.

> **Why this led to Step 5:** If neither adjusted school contrasts nor within-year attendance alone explains who stays below Benchmark, **what separates students who clear the Benchmark bar within a year—and how can a director turn this into a concrete, student-level action plan?**

---

### Step 5 — Finding the Real Leverage: Starting Severity, Overlaps & Grade Handoffs

#### 5A. Starting tier separates one-year threshold-crossing risk (`+26.2 pp` gap)
To quantify what I noticed in Step 3's transition chart, I fit a student-clustered logistic model across three years of fall-below records (`1,690` Reading pairs / `967` students; `1,637` Math pairs / `938` students) and standardized the risk across all 72 school-grade-year combinations:
- **Fall *Below* Benchmark:** Adjusted probability of remaining below in spring was **`70.8%` (Reading)** and **`70.5%` (Math)**.
- **Fall *Well Below* Benchmark:** Adjusted probability jumped to **`97.0%` (Reading)** and **`96.7%` (Math)**—a **`+26.2 percentage-point` gap** (`95% CI: 22.9–29.5 pp` in Reading; `22.8–29.6 pp` in Math; Holm-adjusted log-odds `p < 0.001`).

![Adjusted probability of remaining below Benchmark by fall starting group](learning_results/adjusted_starting_group_probabilities.png)

*Why this matters (and an important caveat):* This `+26.2 pp` gap measures **whether students cross a fixed pass/fail bar within one year**, not slower raw-point growth—*Well Below* students simply begin much further from the threshold. Grouping "Below" and "Well Below" together conceals an almost-certain (`~97%`) one-year persistence risk for the lowest starting tier.

#### 5B. Stop double-counting: Deduplicating across subjects (at least `618` unique students)
In 2025–26, counting Reading and Math problems separately double-counts students who struggle in both. By rolling records up to **one row per enrolled student (`1,401` total)**:
- **At least `618` students (`44.1%` observed lower bound)** were below Benchmark at both tests in *at least one* subject.
- **`254` students** showed that persistent pattern in **both Reading and Math**.
- **`76` students** had a persistent pattern in one subject and **incomplete testing** in the other—while **`205` additional students (`14.6%`)** had no observed persistent-below pattern and incomplete two-subject pairing (**68** missing paired tests in both subjects and **137** missing paired tests in one subject while not persistent-below in the other; **281 total** with incomplete two-subject pairing, making testing follow-up visible rather than treating `44.1%` as a complete district prevalence).

![Cross-subject overlap of persistent below-Benchmark needs](learning_results/subject_needs_overlap.png)

#### 5C. The 77% blind spot: Crossing learning needs with attendance
Many districts trigger academic interventions off chronic-absence lists (`≥10%` missed days). When I crossed the **`618` identified students** against a `10%` annual absence cutoff, I found:
- **`143` students (`23.1%`)** had **both** persistent learning needs *and* `≥10%` annual absence.
- **`475` students (`76.9%`)** had persistent learning needs while attending school **`>90%` of the time**.

![Learning needs crossed with 10% annual absence threshold](learning_results/learning_needs_and_attendance.png)

*The punchline:* If leadership only supports students flagged by chronic absence, **more than three-quarters (`475` of `618`) of struggling learners get missed completely.**

#### 5D. Who actually returns next fall? (Grade-level handoffs)
Finally, breaking the `618` students down by grade separates **returning K–4 cohorts** (whom principals can support directly next year) from **Grade 5 students** (who are graduating to middle school and require a cross-level handoff instead).

![Persistent below-Benchmark student counts by grade level](learning_results/persistent_below_by_grade.png)

---

### Step 6 — Turning Insights into a 3-Step Director Playbook

Everything above translates directly into three concrete actions for the Level Director's first principal meetings:

1. **Verify Current Rosters & Grade-5 Handoffs:** Reconcile the **618** historically identified students against fall enrollment—separating returning K–4 students for elementary support from outgoing Grade 5 students for middle-school transition planning.
2. **Prioritize Highest-Risk Tiers & Close Testing Gaps:** Focus progress-monitoring questions on the ***Well Below*** tier (`~97%` persistence risk), the **254** dual-subject students, and the **76** students with incomplete two-subject testing.
3. **Run Dual-Track Support (Don't Miss the 475):** Coordinate attendance barrier removal + academic tutoring for the **143** overlapping students (`≥10%` annual absence), while protecting an **academic-first pathway** for the **475** lower-absence students.

---

## Deliverables & Repository Structure

| Deliverable | What It Gives You |
| --- | --- |
| **[Live Interactive Dashboard](https://ksitcode00.github.io/elementary-school-progress-analysis/)** ([source](dashboard/README.md)) | Self-contained 5-view HTML briefing tool deployed on GitHub Pages (`docs/index.html`)—filter schools, years, grades, and subjects alongside fixed three-year model results. |
| **[Executed Notebook](notebooks/fairmont_school_analysis.ipynb)** & **[PDF Report](notebooks/fairmont_school_analysis.pdf)** | Complete Python workflow covering all 9-table QC checks, EDA, OLS/logistic modeling, diagnostics, sensitivity analyses, and 63 inline figures with outputs preserved. |
| **[Executive PowerPoint Deck](briefing/KaWaiSit_Level_Director_Briefing.pptx)** | Ten-slide Level Director presentation with editable charts and speaker notes ready for principal meetings. |
| **[Aggregate Outputs](learning_results/)** & **[Model Tables](model_results/)** | All 33 exported summary CSVs, regression coefficients, contrasts, diagnostics, and standalone charts. |
| **[Methodology](docs/methodology.md)** & **[AI Disclosure](docs/ai_disclosure.md)** | Exact sample definitions, statistical specifications, analytical ownership, and AI tool disclosure. |

---

## Reproduce & Verify

All **47 automated tests** (`45 Python pytest` + `2 Node.js dashboard checks`) run without the raw source CSVs to verify transition denominators, clustered model alignment, logistic standardization, and dashboard aggregations:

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

- **Take-Home Interview Context:** Completed as a Data Analyst / Data Strategist take-home interview performance task on a synthetic multi-school SIS dataset. School names and IDs are synthetic/anonymized; regression estimates describe historical observational associations rather than causal program effects.
- **Role & AI Disclosure:** I owned the analytical framing, 9-table QC design, denominator rules, statistical modeling choices, diagnostic checks, and leadership recommendations. OpenAI Codex assisted with Python/JS implementation, dashboard scripting, and slide formatting; see [docs/ai_disclosure.md](docs/ai_disclosure.md).
