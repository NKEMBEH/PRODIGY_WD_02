# PRODIGY_WD_02

Create a K-Means clustering algorithm to group customers of a retail store based on their purchase History

## Data

`Mall_Customers.csv` – 200 mall customers with these columns: `CustomerID`, `Gender`, `Age`, `Annual Income (k$)`, `Spending Score (1-100)`.

## What the notebook does

1. Loads the data and keeps three features: **Age**, **Annual Income** and **Spending Score**.
2. Scales the features with `StandardScaler` so they all count equally.
3. Uses the **elbow method** (k = 1 to 9) to choose the number of clusters.
4. Trains K-Means with **k = 4** and adds a `cluster` column to each customer.
5. Shows the groups with a 2D scatter plot, a 3D plot and a pair plot.

## Results

The four customer groups found (based on the cluster centres):

| Group | Age | Income | Spending |
|---|---|---|---|
| A | Younger | Lower | Above average |
| B | Older | Below average | Below average |
| C | Middle | Higher | Low |
| D | Younger to middle | Higher | High |

Group D (high income, high spending) is the most useful group for targeted marketing.

Note: K-Means starts from random points, so the group numbers can change each time you run it. Add `random_state=42` to `KMeans(...)` if you want the same result every time.

## How to run

```bash
pip install pandas scikit-learn matplotlib seaborn notebook
jupyter notebook PRODIGY_WD_02.ipynb
```

Run the notebook from this folder so it can find `Mall_Customers.csv`.
