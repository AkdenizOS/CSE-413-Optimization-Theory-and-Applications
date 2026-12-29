# CSE 413 — Optimization Theory and Applications

Akdeniz University, Faculty of Engineering, Computer Engineering (English)
Semester 7 · 4 credits · 6 ECTS · Elective · Language: English

**Instructor:** Arş. Gör. Dr. Taha Yiğit Alkan — [avesis](https://avesis.akdeniz.edu.tr/yigitalkan) · yigitalkan@akdeniz.edu.tr

This repository is my working environment for the course: weekly notes, from-scratch
Python implementations, assignments, exam prep, and the term project.

## Course goal

Model engineering problems as mathematical optimization problems, recognize their
structure (convexity, discreteness, network structure), pick a matching solution
method, and either **prove** the solution is optimal or **honestly measure** its
quality when a proof is impossible. Every method is implemented from scratch in Python.

## Weekly plan

| # | Topic |
|---|-------|
| 1 | Introduction to optimization: modeling |
| 2 | Mathematical foundations: norms, gradient, Taylor, convexity |
| 3 | Linear programming I: geometry and simplex |
| 4 | Linear programming II: duality and sensitivity |
| 5 | Unconstrained I: gradient descent, line search |
| 6 | Unconstrained II: Newton, BFGS, L-BFGS, Gauss-Newton |
| 7 | Lagrange multipliers and KKT conditions |
| 8 | Convex optimization I: sets, functions, hierarchy |
| 9 | Convex optimization II: CVXPY and DCP |
| 10 | Stochastic gradient methods: SGD, momentum, Adam, ISTA |
| 11 | Optimization in ML and deep learning |
| 12 | Discrete I: integer programming, branch and bound |
| 13 | Discrete II: dynamic programming and networks |
| 14 | Metaheuristics and VLSI applications |

## Grading

| Component | Count | Weight |
|-----------|-------|--------|
| Midterm | 1 | 25% |
| Assignments | 4 | 10% |
| Term project | 1 | 25% |
| Final exam | 1 | 40% |

Tracked in [course-info.md](course-info.md#grading-tracker). Assignment and project
briefs: [assignments/README.md](assignments/README.md), [assignments/project.md](assignments/project.md).

The table is the official syllabus. In **Fall 2026-2027** the instructor's
[syllabus](resources/2026-2027-fall/27G_CSE413_5013_Optimization_Theory_Syllabus.pdf) sets different weights and has no separate assignments:

| Component | Weight | Scope |
|-----------|--------|-------|
| Midterm | 30% | Week 8; topics of weeks 1–7; one handwritten A4 formula sheet allowed |
| Project | 30% | Presented in week 15: 15 minutes plus a live demo |
| Final exam | 40% | Final exam week; weeks 1–14; one handwritten A4 formula sheet allowed |

AI tools are welcome for learning; any use in the project must be declared in the
report, and all AI tools are prohibited in exams.
Exam preparation: [exams/README.md](exams/README.md).

## Instructor material — Fall 2026–2027

The instructor decks cover weeks 1–6, 11 and 14. Use the syllabus and Lab01/02 alongside
them; the study guide starts from the basic concepts.

| Week | Instructor deck | Main preparation target |
|------|-----------------|-------------------------|
| 1 | [Modeling](resources/2026-2027-fall/27G_CSE413_5013_Optimization_Theory_Week_01.pdf#page=4) | Formulation, classification |
| 2 | [Mathematical foundations](resources/2026-2027-fall/27G_CSE413_5013_Optimization_Theory_Week_02.pdf#page=4) | Norms, derivatives, Taylor, convexity, numerical pitfalls |
| 3 | [LP and simplex](resources/2026-2027-fall/27G_CSE413_5013_Optimization_Theory_Week_03.pdf#page=4) | Job-mix, tableau pivots, special cases |
| 4 | [Duality and sensitivity](resources/2026-2027-fall/27G_CSE413_5013_Optimization_Theory_Week_04.pdf#page=3) | Prices, dual, ranges, data-center case |
| 5 | [Gradient descent](resources/2026-2027-fall/27G_CSE413_5013_OptimizationTheory_Week05.pdf#page=4) | Simple updates, backtracking, rescaling, stopping |
| 6 | [Newton](resources/2026-2027-fall/27G_CSE413_5013_OptimizationTheory_Week06.pdf#page=5) | Scalar Newton, square roots, curvature risk, BFGS/L-BFGS idea |
| 11 | [Optimization in machine learning](resources/2026-2027-fall/27G_CSE413_5013_OptimizationTheory_Week_11.pdf#page=3) | Error as the objective, log loss, neural networks, training in practice |
| 14 | [Metaheuristics and VLSI](resources/2026-2027-fall/27G_CSE413_5013_OptimizationTheory_Week_14.pdf#page=3) | Simulated annealing, genetic algorithms, particle swarms, bee colony, floorplanning, gate sizing |

Lab01 and Lab02 are in the same resource folder. Slides for weeks 7–10, 12 and 13 and Lab03–06
notebooks are not available in the resource folder. Availability of a deck does not prove all its
content was taught. Start midterm review with [exams/midterm-review.md](exams/midterm-review.md).

## Layout

```
README.md        This page
course-info.md   Syllabus summary, grading tracker, resource map (page offsets), glossary
exams/           Past papers, a practice midterm (EXAMPLE/), midterm and final prep
assignments/     Assignment and term-project briefs; your own work in <term>-<you>/
src/optlib/      From-scratch implementations reused across weeks
resources/       Syllabus PDF, books/, slides/, papers/, 2026-2027-fall/ (instructor material)
```

Per-week scratch code goes in `code/week-NN/` and exploratory Jupyter notebooks in
`notebooks/` — create them when the first file lands.

Topics build on each other: simplex (week 3) feeds branch-and-bound (week 12) and
max-flow (week 13), duality (week 4) feeds KKT (week 7).

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Learning outcomes

- **Ö01** Model a problem; analyze its structure; justify the chosen method.
- **Ö02** Explain and implement core algorithms from scratch; use SciPy, CVXPY, PuLP/CBC, PyTorch.
- **Ö03** Certify optimality via duality/KKT; where impossible, measure heuristic performance with a proper experiment design (equal budget, multiple seeds, statistics).
- **Ö04** Apply optimization to ML, network routing, and VLSI design; deliver an end-to-end term project with a written report and oral presentation.

## Taking notes

Keep your notes in `assignments/<term>-<you>/`, one file per week, and never edit
someone else's folder.

## Notes — <Name> (<term>)
### Lecture
### Worked out by hand
### Questions
### Exam-worthy
```

Add your heading below the existing ones and never edit someone else's section —
different sections merge in git without conflicts.

## Who changes what

| What | Who edits it | When |
|------|-------------|------|
| `course-info.md`, `exams/README.md`, `assignments/README.md`, `assignments/project.md` | **anyone** | When you learn something durable: a new exam pattern, a better source. |
| `assignments/<term>-<you>/` | **only you** | Your assignments, projects, submissions. |
| `resources/<term>/` | **anyone in that term** | Slides, syllabus and lab sheets the instructor issued. |
| `exams/` | **anyone** | When you get hold of a new paper — blank or answered. Put the writer's surname in the filename (`2026-2027-final-answered-altungoz.pdf`). |

Two students in different years never touch the same file except to improve the
shared pages — which is the point.

## Terms

| Term | Instructor | Schedule | Midterm | Final | Notes |
|------|-----------|----------|---------|-------|-------|
| Fall 2026-2027 | Arş. Gör. Dr. Taha Yiğit Alkan | TBD | Week 8 | TBD | [Lab lessons](https://akdenizos.org/lec/cse-413/); syllabus, slides and lab notebooks in [resources/2026-2027-fall/](resources/2026-2027-fall/) |

Grading in Fall 2026-2027: Midterm 30% · Project 30% · Final 40%

Nothing is filed by term yet; this course has no archived material from previous
cohorts.

## CSE 413 research project — Yahya Efe Kuruçay

[Evidence Under Budget](https://efekurucay.com/evidence-under-budget/) · [Course paper, slides and configuration demo](https://efekurucay.com/evidence-under-budget/course/)
