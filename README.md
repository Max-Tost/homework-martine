# homework-martine

Predict **hERG blockade** from a molecule's SMILES. In R.

hERG blockade prolongs QT and causes arrhythmia — a top reason drugs get withdrawn.
Structure in, tox label out. That pattern is the whole field.

The model is not the point. Learning to work with an agent, git, and real data is.

---

## Setup

1. R + RStudio, git, a GitHub account.
2. Open this folder as an RStudio project.
3. Install a coding agent in RStudio — Claude Code, Copilot, Positron, Cursor. Your choice.

One step at a time, and read every line it writes. Code you can't explain isn't yours
yet — that's the only thing worth being strict about.

---

## Task

**1. Get the data.** hERG (Karim et al.), ~13k compounds, SMILES + binary label
(1 = blocks below 10 µM). Source: <https://tdcommons.ai/single_pred_tasks/tox>,
name `herg_karim`. It's a Python package — finding a route into R is part of the task.
Save to `data/`.

**2. Look at it first.** Rows, columns, class balance, duplicate SMILES, duplicates with
conflicting labels, unparseable strings. Most bad models are bad because nobody did this.

**3. Featurize.** Morgan/ECFP fingerprints via `rcdk`. Ask your agent what radius and bit
length mean. Expect the install to fight you.

**4. Split — twice.** Random 80/20, and a scaffold split (Bemis-Murcko). Keep both.

**5. Train.** `xgboost`, `binary:logistic`. Pick rounds by cross-validation, not by guess.
Look up `scale_pos_weight`.

**6. Evaluate.** ROC-AUC, PR-AUC, confusion matrix with sensitivity and specificity
separate — for *both* splits.

---

## Worth thinking about

1. Which split looks better, and which one is honest?
2. Predict "no blocker" for everything — what's your accuracy? So what's accuracy worth here?
3. False positive or false negative: which is worse for safety? What would you change?

---

Layout: `R/` scripts · `data/` untracked · `output/` results. Commit as you go.

Ping me anytime — when something breaks, when an answer surprises you, or when you just
want to talk through the results. Getting stuck is the normal state of this work, and the
interesting conversations usually start there.
