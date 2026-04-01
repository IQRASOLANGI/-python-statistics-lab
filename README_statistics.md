# Python Statistics Lab

A hands-on Jupyter Notebook covering core descriptive statistics concepts implemented from scratch in Python, with real-world student marks data and visualization using `pandas` and `matplotlib`.

---

## File

| File | Description |
|------|-------------|
| `statistics_lab.ipynb` | Main Jupyter Notebook with all steps and outputs |

---

## What's Covered

The notebook walks through 10 steps:

| Step | Topic |
|------|-------|
| Step 1 | Importing libraries (`pandas`, `matplotlib`, `math`) |
| Step 2 | Creating a real-life dataset (student marks) |
| Step 3 | Mean (Average) — calculated manually |
| Step 4 | Median — calculated manually |
| Step 5 | Mode — calculated manually |
| Step 6 | Variance — calculated manually |
| Step 7 | Standard Deviation — using `math.sqrt()` |
| Step 8 | Using Pandas — industry-standard method (`.mean()`, `.median()`, `.std()`) |
| Step 9 | Distribution Visualization — histogram using `matplotlib` |
| Step 10 | Outlier Effect — how outliers impact mean vs. median |

---

## Key Concepts Demonstrated

- **Mean** vs **Median** vs **Mode** and when to use each
- **Variance** and **Standard Deviation** — measuring data spread
- **Manual vs pandas** implementation — understanding before using shortcuts
- **Outlier sensitivity** — why median is more robust than mean when outliers exist
- **Data visualization** — histogram to understand marks distribution

---

## How to Run

**Requirements:** Python 3.x, pandas, matplotlib

```bash
pip install pandas matplotlib
```

**Open the notebook:**

```bash
jupyter notebook statistics_lab.ipynb
```

---

## Sample Results

Dataset: `[45, 50, 55, 60, 65, 70, 75, 80, 85, 90, 100]`

| Statistic | Value |
|-----------|-------|
| Mean | 70.45 |
| Median | 70 |
| Variance | 274.79 |
| Std Dev | 16.58 |

**Outlier effect:** Adding a score of 500 pushes the mean to 106.25, while the median stays at 75 — demonstrating why median is preferred for skewed data.

---

## Tools Used

- Python 3.x
- pandas
- matplotlib
- math (standard library)
- Jupyter Notebook
