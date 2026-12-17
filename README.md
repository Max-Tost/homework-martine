# homework-martine

A first hands-on project in computational toxicology: predict **hERG channel blockade**
from a molecule's chemical structure, in R.

The point of this exercise is not the model. The point is that you learn to work with
a coding agent, a git repository, and a real toxicological dataset at the same time.

---

## 0. The scientific question

The hERG potassium channel controls repolarisation of the cardiac action potential.
Compounds that block it can prolong the QT interval and cause arrhythmia, which is one
of the most common reasons drugs are withdrawn from the market. hERG blockade is
therefore a standard *in silico* endpoint in next-generation risk assessment, and it is
a good first example of the general pattern you will meet again and again:

> a chemical structure goes in, a toxicological label comes out.

Your task: train a model that takes a molecule, written as a SMILES string, and predicts
whether it blocks hERG.

---

## 1. Set up your tools

1. Install **R** and **RStudio** if you do not have them.
2. Install **git** and make a free **GitHub** account.
3. Clone this repository to your machine (your agent can show you how).
4. Install a **coding agent of your choice** inside RStudio. Any of these is fine:
   - Claude Code (terminal, works inside the RStudio terminal pane)
   - GitHub Copilot (built into recent RStudio versions)
   - Positron + an agent extension
   - Cursor or VS Code with the R extension, if you prefer to leave RStudio

   Pick one, get it running, and make sure it can read the files in this folder.

**How to work with the agent.** Do not ask it to "do the homework". Ask it one step at a
time, read every line of code it writes, and when you do not understand a line, ask it to
explain that line. If you cannot explain the script to me afterwards, the exercise has
failed, even if the code runs.

---

## 2. Get the data

The dataset is **hERG (Karim et al.)**, roughly 13,000 compounds, each with a SMILES
string and a binary label: 1 = blocks hERG below 10 µM, 0 = does not.

Canonical source: Therapeutics Data Commons, <https://tdcommons.ai/single_pred_tasks/tox>
(dataset name `herg_karim`). The original paper is Karim et al., *CardioTox net*,
J Cheminform 2021.

TDC is a Python package, so finding a route into R is part of the task. Ask your agent to
work one out and to explain the trade-offs. Save whatever it downloads into `data/`.

Then **inspect it before you model it**:

- How many rows? How many columns? What is in each column?
- How many actives and how many inactives? What fraction is positive?
- Are there duplicate SMILES? Do duplicates ever carry conflicting labels?
- Are any SMILES strings empty or unparseable?
- Print ten molecules of each class and look at them.

Write these answers down. This step is not optional and it is not busywork; nearly every
bad model I have seen was bad because nobody looked at the data first.

---

## 3. From molecule to numbers

A model cannot read `CC(=O)Oc1ccccc1C(=O)O`. You need to turn each molecule into a vector
of numbers. The standard first choice is a **Morgan / ECFP fingerprint**: a fixed-length
binary vector where each position records the presence or absence of a particular
circular substructure.

In R, the `rcdk` package can parse SMILES and compute fingerprints. Ask your agent to set
this up, and ask it what the radius and the bit length mean. Expect this step to be the
fussiest part of the whole exercise; cheminformatics installs are often painful.

---

## 4. Split the data

Split into training and test sets **before** you train anything.

Do it twice:

1. a **random split** (80/20), and
2. a **scaffold split**, where molecules sharing the same core structure are kept
   together on one side of the split.

Ask your agent what a Bemis-Murcko scaffold is and why this matters. Keep both splits,
you will compare them in step 6.

---

## 5. Train an XGBoost classifier

Use the `xgboost` package in R. Train on the training set, predict on the test set.

Things to get right:

- This is binary classification, so the objective is `binary:logistic`.
- Use a validation set or cross-validation to decide how many boosting rounds to use,
  rather than guessing.
- The classes are imbalanced. Look up what `scale_pos_weight` does and decide whether
  you want it.

---

## 6. Evaluate honestly

Report, on the test set:

- **ROC-AUC** and **PR-AUC** (the `pROC` and `PRROC` packages)
- a confusion matrix, with sensitivity and specificity stated separately
- the same numbers for the random split and for the scaffold split

Then answer, in writing, in `output/`:

1. Which split gives the better-looking numbers, and why is the other one closer to the truth?
2. If you predicted "not a blocker" for every single compound, what accuracy would you get?
   What does that tell you about accuracy as a metric here?
3. Which is worse for a safety assessment, a false positive or a false negative? What
   would you change in the model if you took that answer seriously?

---

## 7. Commit your work

Commit as you go, with messages that say what changed. Push to your fork or to a branch.
Keep the raw data out of git; `.gitignore` is already set up for that.

---

## Suggested layout

```
R/        your scripts, numbered in the order they run
data/     downloaded data (not tracked by git)
output/   figures, metrics, your written answers
```

---

## What to bring to our next meeting

- Your scripts, running end to end.
- The two sets of metrics, random split and scaffold split.
- Your written answers to the three questions in step 6.
- A list of the things that broke, and what you or the agent did about them. This list is
  genuinely the most useful part.

Ask me whenever you are stuck. Getting stuck is the normal state of this work.
