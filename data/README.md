# Data Availability

The case study uses nine synthetic SIS tables for a seven-school district across 2023–24, 2024–25 and 2025–26. The four elementary schools are the focus of the briefing. The publicly included result tables and briefing figures contain aggregate statistics.

The nine original synthetic CSVs and task prompt documents remain local. The public repository includes the executed notebook with rendered outputs, the exported PDF report (`notebooks/fairmont_school_analysis.pdf`), the aggregate tables and figures, the PowerPoint briefing, and the published interactive HTML dashboard (`docs/index.html`, built with factorized numeric student keys). The dashboard source and tests are also included.

If you already have the supplied data, place these filenames in `data/source/`:

- `assessment_results.csv`
- `attendance_daily.csv`
- `discipline_incidents.csv`
- `enrollments.csv`
- `school_calendar.csv`
- `schools.csv`
- `students.csv`
- `teacher_assignments.csv`
- `teachers.csv`

Open `notebooks/fairmont_school_analysis.ipynb` and run all cells. The notebook reads the CSVs and regenerates the aggregate results and local HTML dashboard. The public result tables, figures and tests can be reviewed without the source files.
