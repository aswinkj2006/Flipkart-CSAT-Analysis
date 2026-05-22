# Flipkart Customer Satisfaction (CSAT) Analysis

End-to-end exploratory data analysis on 85,907 Flipkart customer support interactions to identify the key drivers of customer satisfaction and surface actionable recommendations for the support operations team.

---

## Problem Statement

What factors most significantly influence a customer's satisfaction score after a Flipkart support interaction — and where should the business intervene first?

---

## Dataset

| Property | Detail |
|---|---|
| Rows | 85,907 support tickets |
| Columns | 20 features |
| Target Variable | CSAT Score (1–5) |
| Key Features | Agent name, Supervisor, Manager, Tenure Bucket, Agent Shift, Channel, Response Time, Handling Time, Product Category, City |

---

## Tools & Libraries

- **Python** — pandas, NumPy
- **Visualization** — Matplotlib, Seaborn
- **Environment** — Google Colab

---

## Methodology

Followed the **UBM** analysis framework:

- **Univariate** — Distribution of CSAT scores, individual variable profiling
- **Bivariate** — CSAT vs. Response Time, CSAT vs. Channel, CSAT vs. Tenure Bucket, CSAT vs. Shift
- **Multivariate** — Supervisor + Agent-level breakdowns, combined shift and tenure interactions

### Data Wrangling Steps

1. Converted `Issue_reported_at` and `issue_responded` to datetime format
2. Engineered `response_time_mins` from timestamp difference
3. Removed negative response times (data entry errors)
4. Removed extreme outliers (>10,000 minutes / ~7 days)
5. Filtered dataset to 12 analytically relevant columns

---

## Key Findings

**1. CSAT Distribution is polarised**
Scores are heavily skewed toward 5-star ratings, but 1-star ratings form the second-largest group — indicating service inconsistency rather than a uniformly good experience.

**2. Response time negatively correlates with CSAT**
CSAT 1 ratings show significantly wider spread in response times with outliers reaching 4,000–6,000 minutes. CSAT 5 ratings cluster at lower response times. The regression plot confirms a negative slope.

**3. Email channel consistently underperforms**
Outcall and Inbound channels achieve higher average CSAT scores. Email support lags — likely due to the asynchronous nature of the channel and lack of real-time problem resolution.

**4. Agent tenure matters — but not linearly**
"On Job Training" (0–30 days) agents have the highest 1-star ratio. Agents in the 61–90 day bucket perform best. Agents with >90 days experience show an unexpected uptick in 1-star ratings — suggesting that long-tenure agents may benefit from refresher coaching.

**5. Shift timing impacts volume and quality**
Morning and Evening shifts handle the highest ticket volumes and also generate the most 1-star ratings. Strategic placement of top-performing agents during these windows could reduce negative feedback.

**6. Supervisor quality cascades to agent performance**
Analysis of a below-average supervisor's team (example: Oliver Nguyen) showed that while some individual agents performed well, others consistently dragged down team CSAT — pointing to gaps in supervisory coaching rather than just agent skill.

**7. Handling time is not a reliable satisfaction proxy**
Very short interactions sometimes produced low CSAT (unresolved issues), while very long ones also produced low CSAT (poor experience). Resolution quality matters more than speed.

---

## Recommendations

- **Reduce response time** for pending tickets, especially during peak morning/evening shifts
- **Improve email channel** — better templates, SLA enforcement, and agent training for async communication
- **Target tenure-based coaching**: intensive support for 0–30 day agents; refresher programs for >90 day agents
- **Reallocate top-performing agents** to high-volume shifts to buffer satisfaction scores
- **Supervisor-level intervention** for teams with below-average CSAT — individual agent performance alone is insufficient

---

## Project Structure

```
Flipkart-CSAT-Analysis/
├── Flipkart_Project_Aswin.ipynb   # Full analysis notebook
├── data_analysis_simplified.ipynb   # Simplified analysis notebook
├── README.md                      # This file
└── Customer_support_data.csv      # Dataset (85,907 rows)
```

---

## Author

**Aswin K J** — B.Tech AI & ML, SNS College of Technology  
Completed as part of the AIML/Data Analytics Internship at LabMentix EdTech  
[LinkedIn](https:///www.linkedin.com/in/aswinkj) · [GitHub](https://github.com/aswinkj2006)
