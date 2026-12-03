# Buy or build: a model of a team's talent budget

Python notebooks that reproduce a Vensim model and analyse where it can rest and when it tips. Simulation runs and time plots are made in Vensim; this repository holds the bifurcation diagram, the stability analysis and the step test.

The decision rule follows the form of rule (6c) in Rahmandad, Henderson & Repenning (2018), "Making the Numbers? 'Short Termism' and the Puzzle of Only Occasional Disaster", *Management Science* 64(3), doi:[10.1287/mnsc.2016.2670](https://doi.org/10.1287/mnsc.2016.2670) ("RHR").

> **Status, 2026-12-03.** The Python model uses the constants chosen on this date (table below), including a new constant for the contribution of recruited veterans. The Vensim file in `vensim/` still has the earlier constants and no such constant. Until it is updated, the Python results have not been compared with Vensim runs for this set.

## The model

A team splits a fixed yearly budget between two ways of getting talent.

- **Buying: Recruited Veterans.** They arrive within about a year, are paid the market rate, and cannot be released; they leave when their contracts end.
- **Building: Talent Under Development matures into Internal Developed Veterans.** It is slow, and cheaper per player.
- **Every player costs money each year, so the budget limits the stocks.** Developed veterans are paid first and Talent Under Development gets what is left. When budget moves to veterans, Talent Under Development is pruned.
- **Output is additive:** Internal Developed Veterans + 0.3 x Talent Under Development + 1.2 x Recruited Veterans. Performance is output times (1 + a shock).
- **Budget Fraction to RV** = MIN(1, normal fraction x (Target / Performance)^propensity x (Relative Internal Talent)^(1 - propensity x Baseline RV Share)). Short-term Move Propensity is exogenous. Baseline RV Share, the share of normal output that comes from Recruited Veterans, takes the place of the elasticity in RHR's rule.

**Baseline constants** (time unit: year)

| | Contribution | Cost per year | Time on the roster |
|---|---|---|---|
| Internal Developed Veteran | 1 | 1 | 8 years |
| Recruited Veteran | 1.2 | 2 | 3 years |
| Player under development | 0.3 | 0.8 | 3 years to mature |

Team Budget 20, normal Budget Fraction to RV 0.2, and one year for each of the three adjustment delays. The full list is in `Functions_Model.ipynb`.

## Notebooks

| Notebook | What it holds |
|---|---|
| `Functions_Model.ipynb` | The model, its parameters, simulation (Euler), rest points and local stability. Every other notebook loads it with `%run Functions_Model.ipynb`. |
| `Fig_Step_Test.ipynb` | What moving a tenth of the budget does to output over time, with the decision rule off (RHR Figure 2). |
| `Fig_Bifurcation_Diagram.ipynb` | Rest points against Short-term Move Propensity, with their stability (RHR Figure 6(a)). |
| `Fig_Rate_Level_Plots.ipynb` | The change in internal talent against internal talent (RHR Figure 4), the same curve for three habits (RHR Figure 6(b)), and Internal Developed Veterans against their own rate of change. |
| `Stability_Analysis.ipynb` | The rest condition, eigenvalues at the normal and tipping points, confirmation by simulation, and the smallest slump that tips the team. |
| `Checks.ipynb` | The model rests at its normal values; steady-state formulas match simulation; shock runs to reproduce in Vensim; failure share under random shocks. |

## What the analysis shows

**The propensity runs from 0 to about 6.7.** In the decision rule the exponent on Relative Internal Talent is 1 - propensity x Baseline RV Share, and it has to stay non-negative: a positive exponent means a team with little internal talent holds back from buying, and a negative one would mean low internal talent alone makes it buy more. The exponent reaches zero at 1 / Baseline RV Share. This is the counterpart of RHR's limit of 1 / beta.

- **Buying is slightly better at first and worse for good.** Moving a tenth of the budget to veterans raises output by 0.3% for about a year and a half, then lowers it by 3.2%. Moving it to development does the reverse, with a much larger dip first: 2.2% for about three and a half years.
- **Below a propensity of about 6.3** the normal point is the only rest point.
- **From about 6.3 to 6.7** there are two stable states, the normal point and a state with all (or nearly all) of the budget on Recruited Veterans, separated by a tipping point. All in means no internal talent and output at 75% of target.
- **The tipping point is far from the normal point.** The team has to lose about three-quarters or more of its internal talent before it tips.
- **Short slumps do not tip the team.** No slump of up to five years does, at any size. A ten-year slump of 10% to 17% does at the top of the range, and fifteen- to twenty-year slumps of 6% to 10% do from a propensity of about 6.4.
- **A permanent shortfall of a few percent does tip it,** and at lower propensities too: 6% at a propensity of 6, 4.4% at 6.5. The same is true of a habit or a target tilted towards buying: at propensity 6.5 a target 4.5% above what the budget supports leaves all in as the only rest point.
- **Random shocks matter.** With a standard deviation of 10% of output, about a quarter of teams see their internal talent fall below 30% of normal at some point at a propensity of 6, and three-quarters at 6.7.
- **The normal point is locally stable across the whole range,** and recovery slows as propensity rises: roughly 20 years at 6.5.

## Things to know before using the results

- **The short-term gain from buying is small.** It is there, and it comes from believable constants, but it is 0.3% of output.
- **The trap needs a high propensity** because output is additive: realized performance never falls far, so the pressure to buy stays moderate.
- **Spending can exceed the budget** after a team tips, because Internal Developed Veterans are not released when their cost exceeds the internal budget.
- **Team Budget only scales the model.** A rich and a poor team behave identically in relative terms; market resources are not yet a separate channel.
- **The rate-level curves assume the faster stocks have settled.** Rest points are exact; speeds between them are approximate.

## Running

Python 3.11 with the packages in `requirements.txt`. Open any notebook and run all cells, or from this folder:

```bash
python -m jupyter nbconvert --to notebook --execute --inplace Fig_Bifurcation_Diagram.ipynb
```
