# AI in Practice, Homework 38: Auto-graded exercise bank for classical ML

30 scikit-learn exercises in one Jupyter notebook, with hidden tests and staged hints.
Deadline: 7 December 2026 (Moodle: https://edu.vik.bme.hu).

**Links:** [Notebook](hw38_exercise_bank.ipynb) · [Project page](https://bme-ai-practice-test.github.io/aip26-hw38-student01/)

## Assignment at a glance
- **Course:** AI in Practice, BME MSc 2026. **Assignment:** #38, Auto-graded exercise bank for classical ML.
- **Data source:** OpenML, as listed in the assignment. Datasets: WDBC (breast cancer) and wine.
  The data is loaded from a snapshot taken once by the instructor, so every grading run uses identical data.
- **Time spent:** TO FILL IN (hours), against the 15–20 hour budget.
- **Demo video (optional):** not made.
- **Analysis component and oral defence preparation:** [docs/oral_defence.md](docs/oral_defence.md)

## How to work
1. Open `hw38_exercise_bank.ipynb`. Each exercise has a task description, then a code cell tagged `solution-exNN`.
2. Write code only in the tagged cells. Keep function names and arguments exactly as in the stub.
3. Clear all outputs before you commit (Edit → Clear All Outputs).
4. Commit and push. The teacher runs the grading workflow on all submissions.

## Hints
Open a new issue with the title `hint exNN L` (for example `hint ex01 1`). Levels must be requested in
order: level 2 only after level 1 for the same exercise, and level 3 only after level 2. The bot replies
with the hint and closes the issue. Only repository members and collaborators get replies.

## Grading
Each exercise is reported as **pass**, **fail** (some hidden tests failed), **invalid** (syntax error or no
solution cells), or **timeout** (120 seconds). Only the tagged cells are graded.

## Repository layout
- `hw38_exercise_bank.ipynb`: the 30 exercises.
- `.github/workflows/hints.yml`: forwards hint requests to the bot.
- `.github/hint-bot/`: the bot code (`run_bot.py`, `hint_logic.py`). Hints themselves are not in this repository.
- `.github/ISSUE_TEMPLATE/hint.yml`: the hint request form.
- `docs/`: the GitHub Pages site.

## Lessons learned
See the course deliverable. Main points: verify every exercise three ways (reference passes, stub fails,
wrong solution fails); structural tests are not enough on their own; issue labels are not reliable
triggers, so the bot decides by title; and public repositories need an author check on the bot.
