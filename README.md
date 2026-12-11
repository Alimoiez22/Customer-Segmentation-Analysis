# Customer Segmentation Analysis

**[Project report (PDF)](report/Project_Report.pdf)** · [read it on GitHub](report/Project_Report.md)

Grouping buyers by how recently, how often and how much they buy (RFM), using K-Means and hierarchical clustering on Amazon sales data.

**Important limit:** the sales file has no customer ID, so the "customers" here are delivery locations. The groups describe places, not people.

## Results

I ran the clustering twice, and they give different answers:

| | First run, saved in [customer_segments.csv](customer_segments.csv) | Second run, shown in the charts |
|---|---|---|
| A "customer" is | a city | a city, state and postcode |
| Values | as they are | log of frequency and spend, with extreme spend capped |
| Outcome | 8,704 cities. K-Means puts 8,697 of them in one group | three visibly different groups |

The second run is the better one:

![Recency against spend, by group](download%20%285%29.png)

- **High spend, bought recently:** locations to keep
- **Low spend, bought recently:** room to grow
- **Low spend, long ago:** locations to win back

## Tools

| Tool | What I used it for |
|---|---|
| Python, pandas, NumPy | Cleaning and RFM features |
| scikit-learn | Scaling, K-Means, hierarchical clustering, silhouette score |
| SciPy | Dendrogram |
| Matplotlib, Seaborn | Charts |
| Google Colab | Running the code, exported to [sales_report.py](sales_report.py) |

## How I built it

1. **Cleaned the orders:** parsed dates, removed duplicates and dropped orders with no date or amount.
2. **Built RFM features:** days since the last order, number of orders, total spend.
3. **Reduced the skew:** capped spend at the 99th percentile and took logs, because a few places buy far more than the rest.
4. **Scaled the features** so each one counts equally.
5. **Chose the number of groups** with the elbow chart and a dendrogram.
6. **Compared K-Means and hierarchical clustering,** then described each group.

| Elbow chart | Dendrogram |
|---|---|
| ![Elbow chart](download%20%283%29.png) | ![Dendrogram](download%20%284%29.png) |

## Problems found and how I solved them

| Problem | How it showed up | Solution |
|---|---|---|
| No customer ID | Orders only have a delivery address | Used the location instead, first the city, then city with state and postcode |
| Big cities swamped the groups | In the first run Bengaluru and Hyderabad formed a group of their own | Logs and a cap on spend in the second run |
| A high score that meant little | The first run's K-Means scores 0.96 on silhouette only because nearly everything is in one group. Its hierarchical version scores 0.64 | Looked at group sizes, not just the score. The 0.64 in the [PDF report](Customer%20Segmentation%20Analysis.pdf) is from this first run, not from the charts |
| Saved file does not match the charts | The CSV comes from the first run | Not fixed. The second run needs to be repeated and saved |

## Run it

The source file, `Amazon Sale Report.csv`, is not included. [sales_report.py](sales_report.py) is a Colab export with several attempts in it. The final version is the last part, from the second `files.upload()` of the Amazon file.

## About this page

This is a 2025 learning project. The README was redrafted in December 2026 with an AI assistant (Claude), which checked it against the files in this repository.
