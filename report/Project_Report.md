# Customer Segmentation Analysis

Grouping Amazon buyers by how they buy

**Ali Moiez** | Data analysis project, 2025

[Download as PDF](Project_Report.pdf) | [Repository](https://github.com/Alimoiez22/Customer-Segmentation-Analysis)

I grouped Amazon sales by how recently, how often and how much people buy. The file has no customer ID, so the groups describe delivery locations, not people.

| 3 | 3 | 2 | 2 |
|---|---|---|---|
| groups in the final run | buying measures | clustering methods | runs compared |

## The problem

Treating all buyers the same wastes marketing effort. Grouping them shows where to keep, grow or win back business.

## Results

| Group | What to do |
|---|---|
| High spend, bought recently | Keep them |
| Low spend, bought recently | Room to grow |
| Low spend, long ago | Win them back |

In my first run, K-Means put 8,697 of 8,704 cities into one group. It still had a silhouette score of 0.96, which shows why one score is not enough. Using finer locations, logs and a cap on extreme spend gave three visibly different groups.

## Charts

![Days since last order against spend, by group](../download%20%285%29.png)

*Days since last order against spend, by group*

![Elbow chart used to choose the number of groups](../download%20%283%29.png)

*Elbow chart used to choose the number of groups*

## Data

An Amazon sales report. The source file is not included in the repository.

## Tools

| Tool | What I used it for |
|---|---|
| Python, pandas, NumPy | Cleaning and RFM features |
| scikit-learn | Scaling, K-Means, hierarchical clustering, silhouette score |
| SciPy | Dendrogram |
| Matplotlib, Seaborn | Charts |
| Google Colab | Running the code, exported to sales_report.py |

## How I built it

1. **Cleaned the orders:** parsed dates, removed duplicates and dropped orders with no date or amount.
2. **Built RFM features:** days since the last order, number of orders, total spend.
3. **Reduced the skew:** capped spend at the 99th percentile and took logs, because a few places buy far more than the rest.
4. **Scaled the features** so each one counts equally.
5. **Chose the number of groups** with the elbow chart and a dendrogram.
6. **Compared K-Means and hierarchical clustering,** then described each group.

## Problems found and how they were handled

| Problem | How it showed up | Solution |
|---|---|---|
| No customer ID | Orders only have a delivery address | Used the location instead, first the city, then city with state and postcode |
| Big cities swamped the groups | In the first run Bengaluru and Hyderabad formed a group of their own | Logs and a cap on spend in the second run |
| A high score that meant little | The first run's K-Means scores 0.96 on silhouette only because nearly everything is in one group. Its hierarchical version scores 0.64 | Looked at group sizes, not just the score. The 0.64 in the PDF report is from this first run, not from the charts |
| Saved file does not match the charts | The CSV comes from the first run | Not fixed. The second run needs to be repeated and saved |

## Limits

- No customer ID, so the groups are places.
- The saved CSV file comes from the first run. The second run needs to be repeated and saved.

## How this was built

This is a 2025 learning project. Its README was redrafted in December 2026 with an AI assistant (Claude), which checked it against the files in the repository.

---

Report drafted in December 2026 with an AI assistant (Claude) from this repository's documentation and result files.
