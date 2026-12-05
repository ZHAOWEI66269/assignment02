# Assignment 02 · U.S. Payroll Employment Recovery

A CISC7204 Class F Pair 04 project. The analysis compares nonfarm payroll employment across U.S. industries and states from January 2019 through April 2023. National payrolls regained their pre-shock peak by April 2023, with substantial differences across sectors and states. Check the originating series for seasonal adjustment before comparing across sources.

![Four-panel view of national, industry and state payroll recovery](Results/final_visual.png)

See [findings and limitations](Results/visualization_conclusions.md) and the [analysis notebook](CISC7204-Assgn02-Pair04-Analysis.ipynb). The underlying data are from the [BLS national CES program](https://www.bls.gov/ces/), the [BLS state and metro CES program](https://www.bls.gov/sae/), and [FRED PAYEMS](https://fred.stlouisfed.org/series/PAYEMS).

## Run the notebook

1. Install the dependencies with `python -m pip install -r requirements.txt` and install Jupyter Notebook if needed.
2. Download the [Folium U.S. state boundaries](https://raw.githubusercontent.com/python-visualization/folium/main/tests/us-states.json) as `us-states.json` into this project's `Data/` folder.
3. Open `CISC7204-Assgn02-Pair04-Analysis.ipynb` from this project folder and run all cells. The notebook reads the three CSVs from `Data/` and writes its results to `Results/`.

The public extracts are [national CES](Data/manual_ces.csv) and [state CES](Data/manual_sae.csv) from BLS, and [PAYEMS](Data/fred_payems.csv) from BLS via FRED. See the [BLS reuse guidance](https://www.bls.gov/opub/copyright-information.htm). The submitted [data quality report](Results/data_quality_report.json) and [visual design notes](Results/visual_justification.md) accompany the final figure.
