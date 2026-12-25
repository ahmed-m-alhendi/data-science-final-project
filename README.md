# HR Attrition Analysis

**Which groups of employees leave most often?** A course final project that cleans and analyzes 1,470 employee records with Python, Pandas and NumPy.

> **About the data:** the [IBM HR Analytics dataset](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) is fictional. It was created by IBM data scientists for practice, so these results describe the dataset, not a real company.

## Key findings

Overall, 237 of 1,470 employees left (**16.1%**).

**1. Sales had the highest attrition rate of the three departments (20.6%).**

![Attrition rate by department](reports/figures/attrition_by_department.png)

**2. Employees who worked overtime left about three times as often (30.5% vs 10.4%).**

![Attrition rate by overtime status](reports/figures/attrition_by_overtime.png)

**3. Pay and tenure differed widely by role.** Managers averaged $17,182 a month and 14.4 years at the company. Sales Representatives averaged $2,626 and 2.9 years.

These are associations. The analysis does not show that overtime, pay or department caused people to leave.

## What I did

- Downloaded the data with the Kaggle API
- Converted column names to `snake_case`, checked for duplicates, removed constant columns and set categorical types
- Compared groups with Pandas and calculated income statistics with NumPy
- Practiced object-oriented design and custom exceptions in `src/`
- Plotted the results with Matplotlib
- Exported the cleaned data and results to a multi-sheet Excel report

## Project structure

| Path | Contents |
|---|---|
| `main.ipynb` | Full analysis, from download to export |
| `src/` | Employee classes, custom exception and helper function |
| `reports/Project_Report.xlsx` | Cleaned data, analysis tables and summary |
| `reports/figures/` | Charts shown above |

## Run it

1. Create a Kaggle API token and save it as `~/.kaggle/kaggle.json`.
2. Clone the project and install the requirements:

   ```bash
   git clone https://github.com/ahmed-m-alhendi/data-science-final-project.git
   cd data-science-final-project
   pip install -r requirements.txt
   ```

3. Open `main.ipynb` in Jupyter or VS Code and run all cells.
