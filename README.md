# Buy or build: a model of a team's talent budget

Python notebooks that reproduce a Vensim model and analyse where it can rest and when it tips. Simulation runs and time plots are made in Vensim; this repository holds the bifurcation diagram, the stability analysis and the step test. The Vensim model is in `vensim/`; it has the same equations and constants as the Python model.

The decision rule follows the form of rule (6c) in Rahmandad, Henderson & Repenning (2018), "Making the Numbers? 'Short Termism' and the Puzzle of Only Occasional Disaster", *Management Science* 64(3), doi:[10.1287/mnsc.2016.2670](https://doi.org/10.1287/mnsc.2016.2670) ("RHR").

## The model

A team splits a fixed yearly budget between two ways of getting talent.

- **Buying: Recruited Veterans.** They arrive within about a year, are paid the market rate, and cannot be released; they leave when their contracts end.
- **Building: Talent Under Development matures into Internal Developed Veterans.** It is slow, and cheaper per player.
- **Every player costs money each year, so the budget limits the stocks.** Developed veterans are paid first and Talent Under Development gets what is left. When budget moves to veterans, Talent Under Development is pruned.
- **Output is additive:** Internal Developed Veterans + 0.25 x Talent Under Development + Recruited Veterans. Performance is output times (1 + a shock).
- **Budget Fraction to RV** = MIN(1, normal fraction x (Target / Performance)^propensity x (Relative Internal Talent)^(1 - propensity x Baseline RV Share)). Short-term Move Propensity is exogenous. Baseline RV Share, the share of normal output that comes from Recruited Veterans, takes the place of the elasticity in RHR's rule.

**Baseline constants** (time unit: year)

| | Contribution | Cost per year | Time on the roster |
|---|---|---|---|
| Internal Developed Veteran | 1 | 1 | 8 years |
| Recruited Veteran | 1 | 2 | 3 years |
| Player under development | 0.25 | 0.8 | 3 years to mature |

Team Budget 20, normal Budget Fraction to RV 0.2, and one year for each of the three adjustment delays. The full list is in `Functions_Model.ipynb`.

## Notebooks

| Notebook | What it holds |
|---|---|
| `Functions_Model.ipynb` | The model, its parameters, simulation (Euler), rest points and local stability. Every other notebook loads it with `%run Functions_Model.ipynb`. |
| `Fig_Step_Test.ipynb` | What moving a tenth of the budget does to output over time, with the decision rule off (RHR Figure 2). |
| `Fig_Bifurcation_Diagram.ipynb` | Rest points against Short-term Move Propensity, with their stability (RHR Figure 6(a)). |
| `Fig_Rate_Level_Plots.ipynb` | The change in internal talent against internal talent (RHR Figure 4), the same curve for three habits (RHR Figure 6(b)), and Internal Developed Veterans against their own rate of change. |
| `Stability_Analysis.ipynb` | The rest condition, eigenvalues at the normal and tipping points, confirmation by simulation, and the smallest slump that tips the team. |
| `Checks.ipynb` | The model rests at its normal values; steady-state formulas match simulation; a Vensim run reproduced and the shock pair to run next; failure share under random shocks. |

## Running

Python 3.11 with the packages in `requirements.txt`. The figures are shown in the notebooks; running a notebook also saves them as PNG files, which git ignores. Open any notebook and run all cells, or from this folder:

```bash
python -m jupyter nbconvert --to notebook --execute --inplace Fig_Bifurcation_Diagram.ipynb
```
