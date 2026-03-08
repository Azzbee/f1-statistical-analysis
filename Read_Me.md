# Statistical Analysis & AI Prediction Project

This repository contains coursework and interactive analyses applying **statistical hypothesis testing**, **Maximum Likelihood Estimation (MLE)**, and **AI prediction models** to real and simulated datasets in **Formula 1** and **Chess** contexts.

---

## Contents

| File | Description |
|------|-------------|
| `chess_hypothesis_testing.ipynb` | Jupyter Notebook applying statistical tests to chess game outcomes |
| `games.csv` | Dataset of chess games (used in the notebook above) |
| `f1-analysis-notebook.json` | Raw JSON of a notebook analyzing F1 data with hypothesis tests, MLE, and AI modeling |
| `F1.html` | Interactive HTML dashboard visualizing F1 performance, MLE results, AI predictions, and statistical tests |
| `circuits.csv` | Dataset of F1 circuits (notebook-ready) |
| `Hypothesis_Testing_Zeraiki.tex` | LaTeX document on hypothesis testing (scribe assignment) |
| `packages_notes.tex`, `commandes_guillaume.tex` | Support packages for LaTeX compilation |
| `biblio.bib` | BibTeX file with references for the LaTeX report |

---

## Project Highlights

### Formula 1 Analysis
- Simulated driver and team data across 20 races
- Hypothesis tests:
  - Correlation between qualifying and final positions
  - Chi-squared test for team performance independence
- MLE estimation of driver performance parameters
- Linear regression model to predict race results
- Confidence intervals for predictions and estimated parameters
- Live HTML visualization: `F1.html`

### Chess Game Testing
- Hypothesis testing on chess game outcomes (white vs black win rates, opening impact, etc.)
- Dataset: `games.csv`

---

## Technologies Used

- Python 3.8
- Jupyter Notebooks (via `.ipynb` and `.json`)
- `numpy`, `pandas`, `scipy`, `matplotlib`, `seaborn`, `sklearn`
- D3.js and HTML/CSS for interactive F1 dashboard

---

## How to Use

1. Clone or download the repo.
2. Open JupyterLab or VS Code and explore:
   - `chess_hypothesis_testing.ipynb`
   - Convert `f1-analysis-notebook.json` to `.ipynb` to open it.
3. To view the dashboard, simply open `F1.html` in a browser.
4. To compile the LaTeX report:
   ```bash
   pdflatex Hypothesis_Testing_Zeraiki.tex
   bibtex Hypothesis_Testing_Zeraiki
   pdflatex Hypothesis_Testing_Zeraiki.tex
   pdflatex Hypothesis_Testing_Zeraiki.tex
