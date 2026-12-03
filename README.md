# Abundance trap: a buy-versus-build model of a team's talent budget

Python notebooks that reproduce a Vensim model and analyse where it can rest and when it tips. The Vensim model is in `vensim/Abundance Trap CLD V3.mdl` (snapshot saved 2026-12-02); simulation runs and time plots are made in Vensim, and this repository holds the bifurcation diagram and the stability analysis.

The decision rule follows the form of rule (6c) in Rahmandad, Henderson & Repenning (2018), "Making the Numbers? 'Short Termism' and the Puzzle of Only Occasional Disaster", *Management Science* 64(3), doi:[10.1287/mnsc.2016.2670](https://doi.org/10.1287/mnsc.2016.2670) ("RHR").

## The model

A team splits a fixed yearly budget between two ways of getting talent.

- **Buying: Recruited Veterans.** They arrive within about a year, are paid the market rate, and cannot be released; they leave when their contracts end.
- **Building: Talent Under Development matures into Internal Developed Veterans.** It is slow, and cheaper per player.
- **Every player costs money each year, so the budget limits the stocks.** Developed veterans are paid first and Talent Under Development gets what is left. When budget moves to veterans, Talent Under Development is pruned.
- **Output is additive:** Internal Developed Veterans + 0.5 x Talent Under Development + Recruited Veterans. Performance is output times (1 + a shock).
- **Budget Fraction to RV** = MIN(1, normal fraction x (Target / Performance)^propensity x (Relative Internal Talent)^(1 - propensity x Baseline RV Share)). Short-term Move Propensity is exogenous. Baseline RV Share, the share of normal output that comes from Recruited Veterans, takes the place of the elasticity in RHR's rule.

Time unit is the year. The constants are those of the Vensim model and are listed in `Functions_Model.ipynb`.

## Notebooks

| Notebook | What it holds |
|---|---|
| `Functions_Model.ipynb` | The model, its parameters, simulation (Euler), rest points and local stability. Every other notebook loads it with `%run Functions_Model.ipynb`. |
| `Fig_Bifurcation_Diagram.ipynb` | Rest points against Short-term Move Propensity, with their stability (the analogue of RHR Figure 6(a)). |
| `Fig_Rate_Level_Plots.ipynb` | The change in internal talent against internal talent (RHR Figure 4), the same curve for a normal fraction 30% lower and higher (RHR Figure 6(b)), and Internal Developed Veterans against their own rate of change. |
| `Stability_Analysis.ipynb` | The rest condition, eigenvalues at the normal and tipping points, confirmation by simulation, and the smallest temporary shock that tips the team. |
| `Checks.ipynb` | The model rests at its normal values; steady-state formulas match simulation; the two shock experiments run in Vensim give the same outcomes; failure share under random shocks. |

## What the analysis shows

**The propensity runs from 0 to 7.** In the decision rule the exponent on Relative Internal Talent is 1 - propensity x Baseline RV Share, and it has to stay non-negative: a positive exponent means a team with little internal talent holds back from buying, and a negative one would mean low internal talent alone makes it buy more. The exponent reaches zero at 1 / Baseline RV Share, which is 7 with the constants of the Vensim model. This is the counterpart of RHR's limit of 1 / beta.

Within that range:

- **Below a propensity of about 6.1** the normal point is the only rest point. No shock of any size tips the team.
- **From about 6.1 to 7** there are two stable states, the normal point and a state with all (or nearly all) of the budget on Recruited Veterans, separated by a tipping point. All in means no internal talent and output at 71% of target.
- **The normal point is locally stable across the whole range.** It is approached with a damped oscillation, and recovery slows as propensity rises: about 15 years at propensity 6.5.
- **A habit or a target tilted towards buying removes the healthy state.** At propensity 6.5, raising the rule's normal fraction by 26%, which is the same as a target 3.7% too high, leaves all in as the only rest point. Lowering it by 24% removes the trap.
- **Inside the trap region the team is fragile.** At propensity 6.5 a 3-year shock of 6.4% of output, or a 5-year shock of 4.4%, is enough to tip it. A one-year shock does not tip the team at any size below a propensity of about 6.65.

## Things to know before using the results

- **Buying veterans lowers output immediately with these constants.** One unit of budget buys 0.67 of a veteran but prunes developing talent worth 1.0. There is no better-before-worse pattern.
- **The stock of Internal Developed Veterans does not drive the trap.** A unit of internal budget buys the same effective talent as a developing player (half the contribution at half the cost) or a developed one, so once Talent Under Development has adjusted, that stock does not enter performance or the decision. The tipping happens in the budget split; the maturation lag and the life of developed veterans barely shape it.
- **The trap needs a high propensity** because output is additive: realized performance never falls far, so the pressure to buy stays moderate.
- **Spending can exceed the budget** after a team tips, because Internal Developed Veterans are not released when their cost exceeds the internal budget.
- **Team Budget only scales the model.** A rich and a poor team behave identically in relative terms; Market Resource Level is not yet a separate channel.
- **The Python model matches the Vensim runs by outcome and by values read off the Vensim graphs.** The output files have not been compared number by number.

## Running

Python 3.11 with the packages in `requirements.txt`. Open any notebook and run all cells, or from this folder:

```bash
python -m jupyter nbconvert --to notebook --execute --inplace Fig_Bifurcation_Diagram.ipynb
```
