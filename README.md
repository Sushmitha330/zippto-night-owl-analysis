# Zippto Night Owl Analysis

## 1. Project Overview
This project analyzes Zippto's night-time delivery operations to evaluate business performance after the night delivery launch on September 28, 2026.

The analysis focuses on customer behaviour, order trends, delivery performance, refunds, contribution margins, and the free-delivery experiment.

## 2. Business Objectives
- Evaluate night versus day order performance.
- Compare net GMV across cities.
- Measure average order value and on-time delivery.
- Calculate contribution margin per order.
- Understand customer repeat behaviour.
- Evaluate refund rates.
- Analyze the free-delivery experiment.

## 3. Tools and Technologies
- Python
- Pandas
- Google Colab
- Jupyter Notebook
- GitHub

## 4. Key Findings

| Metric | Result |
|---|---:|
| Delivered orders (all periods) | 316,981 |
| Night order share since launch | 16.89% |
| Day average order value | ₹575.30 |
| Night average order value | ₹475.08 |
| Day on-time delivery | 66.58% |
| Night on-time delivery | 80.31% |
| Day contribution per order | ₹94.88 |
| Night contribution per order | -₹24.36 |
| Night repeat rate | 85.72% |
| Day refund rate | 1.81% |
| Night refund rate | 2.72% |

## 5. City-Level Insights

Bengaluru recorded the highest net GMV since launch.

Hyderabad recorded the most negative night contribution margin per order at -₹54.67.

## 6. Free-Delivery Experiment

| Group | Night Orders per Assigned User |
|---|---:|
| Control | 0.6501 |
| Free Delivery | 0.7467 |

Observed lift: +14.86%.

This is a descriptive result and does not establish statistical significance.

## 7. Project Files

- `Zippto_Night_Owl_Analysis.ipynb` – Data cleaning, transformation, and analysis.

## 8. Business Recommendation

Night delivery has positive customer engagement, but the current night contribution margin is negative.

The business should review rider costs, store operating costs, and pricing strategies, particularly in Hyderabad and Gurugram, before expanding night operations.

## 9. Conclusion

The analysis highlights opportunities to improve the profitability of night-time delivery while maintaining customer engagement and service quality.
10. Looker Studio Dashboard

"View Zippto Business Performance Dashboard" (https://datastudio.google.com/reporting/2ff84a28-e57b-44bb-97bf-b9006c81ca27)
