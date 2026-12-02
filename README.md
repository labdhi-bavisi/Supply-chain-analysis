# DataCo Supply Chain Analysis

Which shipping services and regions should a fulfillment manager investigate first? This project uses historical DataCo order-item records to examine where shipping exceeded its scheduled duration and how recorded profit varied with delay.

[View the Python notebook with charts and saved results](notebooks/Supply%20Chain%20Analysis.ipynb)

## What I analyzed

- Checked missing values and duplicate records, removed canceled shipments, and calculated the difference between actual and scheduled shipping time.
- Compared delay patterns across regions and shipping modes, then examined whether those patterns varied by order month, weekday, and hour.
- Analyzed profit by delay duration to explore how delivery performance and profitability were related.

## Predictive analysis

I trained a Random Forest to classify late-delivery risk at the order-item level. The saved evaluation reported **78% precision** and **75% recall** for late-risk items. These results are exploratory because category frequencies were calculated before the train/test split and items from the same order could appear in both sets.

**Tools:** Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, and imbalanced-learn.

Power BI: I built a two-page report. Delivery Performance shows late rates, monthly trends, and delay severity. Profitability compares sales, profit, and margin by delivery status and lets users explore product categories and customer segments.

<img width="1395" height="806" alt="image" src="https://github.com/user-attachments/assets/4038e0e7-8166-4756-9107-0765b6b50638" />

<img width="1390" height="757" alt="image" src="https://github.com/user-attachments/assets/c1e0934a-3dee-45cd-8b00-32ec213e4f15" />

