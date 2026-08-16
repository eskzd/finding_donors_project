# Finding Donors for CharityML

A supervised-learning project that identifies likely donors to the fictitious CharityML organization from US Census data. The goal is to predict whether a person's annual income exceeds $50,000, helping the organization target its outreach more efficiently.

## Project contents

- `finding_donors.ipynb` — completed analysis, model evaluation, and optimization.
- `report.html` — rendered notebook report for convenient viewing without Jupyter.
- `census.csv` — source dataset.
- `visuals.py` — visualization helpers supplied with the Udacity project.
- `requirements.txt` — Python dependencies used in the original workspace.

## Methods

The notebook covers data exploration and preprocessing, establishes a naive-predictor benchmark, evaluates several supervised-learning algorithms, tunes the selected model, and examines feature importance.

## Run locally

1. Create and activate a Python 3.10 virtual environment.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Start Jupyter and open the notebook:

   ```bash
   jupyter notebook finding_donors.ipynb
   ```

## Credits

Project prompt, starter notebook, dataset, and visualization helpers originate from Udacity's Supervised Learning curriculum.
