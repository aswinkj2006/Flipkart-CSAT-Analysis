<p align="center">
  <img src="assets/readme/hero.svg" alt="Flipkart CSAT Analysis — Customer Support Satisfaction EDA" width="100%" />
</p>

<p align="center">
  <strong>Exploratory data analysis of 85,907 Flipkart customer support interactions to uncover key CSAT drivers.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter Notebook" />
  <img src="https://img.shields.io/github/last-commit/aswinkj2006/Flipkart-CSAT-Analysis" alt="Last Commit" />
</p>

---

## Overview

This project analyzes **85,907** Flipkart customer support tickets (`Customer_support_data.csv`, 20 features) using the **Univariate, Bivariate, and Multivariate (UBM)** framework to identify what drives Customer Satisfaction (CSAT 1–5) and where support operations should intervene first.

## Key Findings

- **Polarized CSAT Distribution**: Scores skew toward 5-star ratings, with 1-star ratings forming the second-largest group.
- **Response Time**: Longer response times negatively correlate with CSAT; 1-star ratings exhibit wide outlier spreads (up to 4,000–6,000 minutes).
- **Channel Gap**: Inbound and Outcall channels outperform Email support.
- **Agent Tenure**: On-Job-Training (0–30 days) agents have the highest 1-star ratio, 61–90 day agents perform best, and >90-day agents show a slight uptick in 1-star ratings.
- **Shift & Supervisor Effects**: Morning/Evening shifts carry peak volume and most 1-star ratings; supervisor coaching quality cascades directly to team CSAT.
- **Handling Time**: Neither very short nor very long handling times guarantee high CSAT—resolution quality matters more than raw speed.

## Tech Stack

| Layer | Technology |
|---|---|
| Data Wrangling | Python, `pandas`, `numpy` |
| Visualization | `matplotlib`, `seaborn` |
| Preprocessing / ML | `scikit-learn` (`LabelEncoder`, `StandardScaler`, `train_test_split`) |
| Environment | Jupyter Notebook / Google Colab |

## Getting Started

```bash
git clone https://github.com/aswinkj2006/Flipkart-CSAT-Analysis.git
cd Flipkart-CSAT-Analysis
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook Flipkart_Project_Aswin.ipynb
```

## Project Structure

```text
├── assets/readme/                   # README hero SVG
├── Customer_support_data.csv        # Support tickets dataset (85,907 rows)
├── Flipkart_Project_Aswin.ipynb     # Full UBM & preprocessing notebook
└── data_analysis_simplified.ipynb   # Concise EDA notebook
```

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Aswin K J** — [@aswinkj2006](https://github.com/aswinkj2006) · [LinkedIn](https://www.linkedin.com/in/aswinkj2006/)
