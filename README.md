# Assignment 02 · U.S. Payroll Employment Recovery

A CISC7204 Class F Pair 04 project. The analysis compares seasonally adjusted nonfarm payroll employment across U.S. industries and states from January 2019 through April 2023. National payrolls regained their pre-shock peak by April 2023, with substantial differences across sectors and states.

![Four-panel view of national, industry and state payroll recovery](final_visual.png)

See [findings and limitations](visualization_conclusions.md) and the [analysis notebook](employment-recovery.ipynb). The underlying data are from the [BLS national CES program](https://www.bls.gov/ces/), the [BLS state and metro CES program](https://www.bls.gov/sae/), and [FRED PAYEMS](https://fred.stlouisfed.org/series/PAYEMS).

To run the notebook with the original course materials, install `requirements.txt`, place the supplied `manual_ces.csv`, `manual_sae.csv`, `fred_payems.csv`, and `us-states.json` under `Data/`, then run all cells. The notebook writes the figures and checks to `Results/`.
