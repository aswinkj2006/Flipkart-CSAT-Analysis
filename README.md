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

## Heres the summary of the analysis.

Based on the analysis of the customer support data, the following key findings have been identified regarding factors influencing CSAT scores:

*   **Overall CSAT Distribution:** The majority of CSAT scores are at the highest level (5), but there is also a significant number of the lowest scores (1), indicating a polarization in customer satisfaction. There is a similar amount of (4) followed by (3) and (2) indicating some unprecedented mixed reviews.

*   **Response Time:** There is a general trend of decreasing CSAT scores with increasing response time, suggesting that faster responses tend to lead to higher customer satisfaction.

*   **Channel of Communication:** Email channel has a lower average CSAT score compared to Outcall and Inbound channels, indicating potential areas for improvement in handling email-based support.

*   **Agent Performance:** There is a clear distinction in CSAT scores between top and bottom performing agents. Addressing the performance of agents with consistently low CSAT scores by giving them the required training is crucial for overall improvement.

*   **Manager Performance:** While most managers have relatively good average CSAT scores, there are variations. Further investigation into the practices of managers with lower average scores could be beneficial.

*   **Agent Tenure Bucket:** The analysis of CSAT ratios by tenure shows that agents in "On Job Training" have the highest ratio of 1-star ratings and the lowest ratio of 5-star ratings. Agents in the "61-90" tenure bucket appear to perform best in terms of minimizing 1-star and maximizing 5-star ratings. Experienced agents (>90 tenure) show a slightly higher ratio of 1-star ratings compared to the 0-90 tenure groups. Supervising the experienced and giving better training to the new ones can significantly improve the CSAT scores.

*   **Agent Shift:** The Morning and Evening shifts have the highest volume of interactions and also a notable number of 1-star CSAT scores. Putting Top Performers in those shifts can improve the CSAT score by a huge amount reducing 1-star scores

*   **Handling Time:** While quick handling times can sometimes result in low CSAT (potentially due to unresolved issues), longer handling times don't necessarily guarantee high CSAT. Quality of resolution seems more impactful than just the duration of the interaction. The analysis of 1-star CSAT scores with short handling times showed that both trainees and experienced agents contribute significantly to this category.

*   **Supervisor Performance (Oliver Nguyen Example):** The detailed look into agents under a specific supervisor (Oliver Nguyen) with a lower average CSAT score highlighted that while some agents under this supervisor perform well, others have significantly low CSAT scores, impacting the team's overall average. This suggests the importance of targeted support and training for underperforming agents, and potentially supervisory coaching.


*   **Addition Research:** From extended analysis of the supervisors of >90 Tenure Bucket and the worse perfoming agents in that category the supervisors and agents who should be trained the most have been marked and once they are taken care of, the overall CSAT scores should see improvement

In conclusion, improving CSAT scores requires a multi-faceted approach focusing on reducing response times, optimizing the email channel, providing targeted training and support to lower-performing agents and those in training, potentially adjusting agent shifts based on performance, emphasizing quality of resolution over speed, and providing effective supervision, especially for experienced agents who may be contributing to low scores with quick handling times.
