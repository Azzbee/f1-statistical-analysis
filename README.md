# F1 Statistical Analysis

A statistics and machine learning project applying hypothesis testing, Maximum Likelihood Estimation, and regression modeling to Formula 1 racing data. Produced as coursework for the AIDAMS program at ESSEC/CentraleSupelec (June 2025). The repository also includes a parallel chess game analysis and a formal LaTeX scribe assignment on statistical hypothesis testing theory.

## Project Contents

| File | Description |
|---|---|
| `f1-analysis-notebook.json` | Jupyter notebook (JSON format) containing the full F1 analysis |
| `f1-statistical-analysis-notebook.ipynb` | Notebook variant for direct Jupyter use |
| `F1.html` | Interactive HTML dashboard with Plotly visualizations |
| `Name.tex` | LaTeX scribe assignment on statistical hypothesis testing theory |
| `Statssss.tex` | Supporting LaTeX document |
| `Read_Me.md` | Original project overview |

## F1 Analysis

### Data

The analysis uses simulated F1 race data generated to reflect realistic performance patterns. The dataset covers 10 drivers across 6 teams over a 20-race season, with fields for `race`, `driver`, `team`, `grid_position`, `finish_position`, and `points`. Driver skill factors and team performance multipliers (Red Bull: 0.95, Mercedes: 0.90, Ferrari: 0.85, etc.) are incorporated into the data generation process.

### Research Question

Can a driver's finishing position be predicted from their qualifying (grid) position and historical performance data?

### Statistical Methods

**Hypothesis Test 1: Correlation between grid position and finishing position**

- H0: correlation coefficient = 0 (no relationship between qualifying and race result)
- H1: correlation coefficient != 0
- Result: strong positive correlation, p < 0.001

**Hypothesis Test 2: Chi-square test for team performance independence**

- Tests whether constructor (team) significantly affects race outcomes
- Result: chi-square statistic indicates top teams consistently achieve better results, p < 0.001

**Maximum Likelihood Estimation**

- Driver performance parameters are estimated via MLE using `scipy.optimize.minimize`
- The model treats finishing position as: Position_finish = f(Position_start, driver_skill) + error, where error is normally distributed
- MLE produces clear separation between top-tier and midfield driver parameter estimates

**Predictive Model**

- A linear regression model (scikit-learn `LinearRegression`) is trained on grid position and team/driver features to predict finishing position
- The dataset is split into training and test sets
- Evaluated with RMSE and MAE; grid position is identified as the strongest predictor

**Model Validation**

- Shapiro-Wilk test applied to model residuals to check the normality assumption
- Q-Q plot and residuals-vs-predicted plot produced for visual inspection
- Asymptotic confidence intervals computed for estimated parameters

### Key Findings

1. Strong positive correlation between qualifying and finishing positions
2. Constructor affiliation significantly affects race outcomes (top teams dominate)
3. MLE successfully estimates driver skill parameters with clear tier separation
4. Grid position is the strongest single predictor in the regression model
5. Model residuals are approximately normally distributed, supporting the linear regression assumptions

## LaTeX Scribe Assignment (Name.tex)

A formal theoretical document covering:

- Statistical hypothesis testing framework (null/alternative hypotheses, test statistics, decision rules)
- Type I and Type II errors, test level, power functions, and consistency
- Asymptotic theory and p-value interpretation
- Specific test constructions: Wald test, Likelihood Ratio Test (Wilks' theorem), chi-squared goodness-of-fit, Kolmogorov-Smirnov test, independence testing
- Worked exercises: A/B testing, t-tests, chi-squared tests, KS normality testing, power analysis and sample size calculation, Poisson likelihood ratio test, two-sample t-test, variance testing, Bonferroni correction, sequential testing with O'Brien-Fleming boundaries, Bayesian vs. frequentist comparison, non-parametric tests (sign test and Wilcoxon signed-rank), and robust testing in the presence of outliers

## Libraries Used

| Library | Purpose |
|---|---|
| `numpy` | Array operations and random data generation |
| `pandas` | Data manipulation |
| `matplotlib` / `seaborn` | Static charts and distribution plots |
| `scipy` | Statistical tests (Shapiro-Wilk, Pearson correlation, chi-square) |
| `scipy.optimize` | MLE parameter optimization |
| `sklearn` | Linear regression, train/test split, error metrics |

## Interactive Dashboard

Open `F1.html` directly in any browser to view the interactive Plotly visualization of F1 performance, MLE results, AI predictions, and statistical test outputs.

## Compiling the LaTeX Report

```bash
pdflatex Name.tex
bibtex Name
pdflatex Name.tex
pdflatex Name.tex
```
