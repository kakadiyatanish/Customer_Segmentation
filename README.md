# Customer Segmentation Using Python

## Project Overview

This project uses **K-Means clustering** to group customers into segments based on their annual income, spending score, and annual visit frequency. The goal is to identify groups of customers with similar purchasing and visiting patterns.

The project uses a **synthetic practice dataset of 500 customers**. It is not real company or customer data.

## Objectives

- Understand the customer dataset through basic analysis.
- Explore customer age, income, spending score, and gender.
- Clean missing values and duplicate records.
- Cap extreme numeric values using the Interquartile Range (IQR) method.
- Scale clustering features with `StandardScaler`.
- Explore possible cluster counts using the Elbow Method.
- Apply K-Means clustering and visualize the resulting segments.
- Summarize the characteristics of each customer segment.
- Export the dataset with assigned cluster labels.

## Dataset

File: `customer_data.csv`

The dataset contains 500 rows and 7 columns.

| Column | Description |
|---|---|
| `CustomerID` | Unique customer identifier |
| `Age` | Customer age |
| `AnnualIncome` | Customer's annual income |
| `SpendingScore` | Customer spending score |
| `AnnualVisits` | Number of annual visits |
| `Gender` | Customer gender category |
| `City` | Customer city |

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. **Import libraries** – Load the Python libraries used in the analysis.
2. **Load the dataset** – Read `customer_data.csv` into a Pandas DataFrame.
3. **Understand the data** – Check dataset dimensions, data types, descriptive statistics, missing values, and duplicate rows.
4. **Exploratory Data Analysis (EDA)** – Plot distributions for age, annual income, and spending score; examine gender counts and the relationship between income and spending score.
5. **Data cleaning** – Remove duplicate rows and fill missing values in numeric columns with their respective medians.
6. **Outlier handling** – Use the IQR method to cap extreme values in `AnnualIncome`, `SpendingScore`, and `AnnualVisits`.
7. **Feature selection and scaling** – Use `AnnualIncome`, `SpendingScore`, and `AnnualVisits` as clustering features and standardize them with `StandardScaler`.
8. **Choose the number of clusters** – Plot inertia for K values from 1 to 10 using the Elbow Method.
9. **K-Means clustering** – Fit a K-Means model with `K=3` and assign a cluster label to each customer. The notebook notes that K can be adjusted after reviewing the Elbow plot.
10. **Visualization and segment analysis** – Plot the clusters and calculate customer counts, average age, average income, average spending score, average annual visits, and customer percentages for each cluster.
11. **Export results** – Save the dataset with cluster assignments to `customer_segments_output.csv`.

## Requirements

Install the required packages:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## How to Run

1. Download or clone this project repository.
2. Keep `Customer_Segmentation.ipynb` and `customer_data.csv` in the same folder.
3. Install the required packages.
4. Open a terminal in the project folder and run:

   ```bash
   jupyter notebook
   ```

5. Open `Customer_Segmentation.ipynb`.
6. Run the notebook cells from top to bottom.

After the final cell runs successfully, the notebook creates `customer_segments_output.csv` in the working directory.

## Output

**`customer_segments_output.csv`** contains the customer records along with a `Cluster` column showing the cluster assigned by K-Means.

The notebook also displays:
- Exploratory data analysis charts.
- An Elbow Method plot.
- Customer cluster scatter plots.
- A segment summary table with customer counts and average characteristics.

## Notes and Limitations

- The dataset is synthetic and intended for learning and practice.
- K-Means uses only `AnnualIncome`, `SpendingScore`, and `AnnualVisits` for clustering. `Age`, `Gender`, and `City` are explored or retained in the data but are not clustering features.
- The notebook starts with `K=3`; review the Elbow plot and adjust the value if appropriate.
- Cluster numbers are arbitrary labels, not customer rankings. Use the segment summary to interpret and name the groups.
- Results depend on the dataset and selected features, so they should not be treated as verified business findings.

## Repository Structure

```text
Customer-Segmentation/
├── Customer_Segmentation.ipynb
├── customer_data.csv
├── customer_segments_output.csv   # generated when the notebook is run
└── README.md
```

