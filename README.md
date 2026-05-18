<div align="center">

# <span style="color:#2563eb">Customer Segmentation (K-Means Clustering)</span>

![Python](https://img.shields.io/badge/Python-3.10%2B-1e293b?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit_Learn-Machine_Learning-f7931e?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Dataframe-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-059669?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-2563eb?style=for-the-badge)

<br/>

<h3>
  <em>"Unveiling Distinct Behavioral Profiles in Retail Audiences via Unsupervised Partitioning"</em><br/>
</h3>

<br/>

[📌 Overview](#-overview) • [✨ Features](#-features) • [🚀 Pipeline Flow](#-pipeline-flow) • [⚙️ Installation](#%EF%B8%8F-installation) • [📊 Target Segment Dictionary](#-target-segment-dictionary) • [🧠 Deep Dive Calculations](#-deep-dive-calculations) • [🤝 Contributing](#-contributing)

</div>

---

## 📌 Overview

**Customer Segmentation** is an unsupervised machine learning repository that applies the **K-Means Clustering** algorithm to group a retail client base into distinct consumer archetypes. Processing structural data parameters like *Annual Income* and *Spending Score*, this project implements complete feature scaling, evaluates optimal grouping indices via the Elbow Method, and partitions multi-dimensional spending habits into actionable groups.

The project visualizes results using a descriptive scatter plot dashboard, empowering retail managers to run precise, data-backed marketing campaigns.

---

## ✨ Features

### 🎯 Core Capabilities
| Feature | Description |
|---|---|
| 📉 **Standardized Feature Scaling** | Normalizes variance using `StandardScaler` to ensure features contribute equally to distance measurements. |
| 📐 **Elbow Method Optimization** | Evaluates a dynamic range of cluster counts ($K=1$ to $10$) to pinpoint the mathematical inflection choice. |
| 🧮 **K-Means++ Centroid Strategy**| Initializes cluster centers using smart positioning controls to speed up mathematical convergence. |
| 🎯 **Automated Class Labeling** | Assigns rows into specific behavior categories (e.g., Careful, VIP/Target, Spendthrifts). |
| 🎨 **Annotated Segmentation Map**| Renders color-coded customer cohorts on a clean, descriptive scatter dashboard. |

### 🌟 Design Highlights
- 🧠 **Unsupervised Profile Extraction** — Sorts demographic traits into logical groups without requiring labeled data.
- ⚡ **Streamlined Data Pipeline** — Automatically streams the public dataset directly from live web sources upon execution.
- 📉 **Inertia Minimization Tracking** — Calculates and displays Within-Cluster Sum of Squares ($WCSS$) metrics to ensure tight, reliable groupings.

---

## 🚀 Pipeline Flow

┌─────────────────────────────────────────────────────────┐│                 LIVE DATASET INGESTION                  ││            (Mall Customers CSV via Github Raw)          │└─────────────────────────────────────────────────────────┘│▼[ Feature Slicing: Income & Spending ]│▼[ Z-Score Standardization Scaling ]│▼┌───────────────────────────────────────────────────────┐│               ELBOW SELECTION OPTIMIZER               ││    Iterate K=1 to 10 and Evaluate Inertia Trendline   │└───────────────────────────┬───────────────────────────┘│▼┌───────────────────────────────────────────────────────┐│               K-MEANS CLUSTERING ENGINE               ││    Execute K=5 Partitioning with K-Means++ Logic      │└───────────────────────────┬───────────────────────────┘│▼[ Behavioral Label Mapping ]│▼┌─────────────────────────────────────────────────────────┐│               SEGMENT COHORT DASHBOARD                  ││                                                         ││   Render: Matplotlib 2D Segment Space Scatter           ││   Metric: 5 Color Distinct Behavior Classes             ││   Labels: VIP, Careful, Spendthrifts, Standard, Sensible│└─────────────────────────────────────────────────────────┘
---

## ⚙️ Installation

### Prerequisites

Ensure you have the following software installed on your local operating system:
- Python 3.10+
- Git

---

### 🔧 Step-by-Step Setup

**1. Clone the Repository**
```bash
git clone [https://github.com/jaweriashakoor/Customer-Segmentation-KMeans-Clustering.git](https://github.com/jaweriashakoor/Customer-Segmentation-KMeans-Clustering.git)
cd Customer-Segmentation-KMeans-Clustering
2. Create a Virtual EnvironmentBashpython -m venv myenv

# Windows (PowerShell)
.\myenv\Scripts\Activate.ps1

# Linux / macOS
source myenv/bin/activate
3. Install DependenciesBashpip install pandas scikit-learn matplotlib
4. Execute the Machine Learning ScriptBashpython kmeans_segmentation.py
📊 Target Segment DictionaryThe application groups consumers into 5 unique profiles based on their financial traits:Segment LabelIncome ProfileSpending HabitsStrategic Action🔴 CarefulHigh IncomeLow Spending ScoreExclusive discount notifications🔵 StandardAverage IncomeAverage Spending ScoreStandard retention newsletters🟢 Target / VIPHigh IncomeHigh Spending ScoreHigh-tier rewards & early access🟡 SpendthriftsLow IncomeHigh Spending ScoreBudget-friendly impulse alerts🟣 SensibleLow IncomeLow Spending ScoreValue-driven promotional updates🧠 Deep Learning & Clustering MathematicsWithin-Cluster Sum of Squares ($WCSS$)To evaluate how tightly grouped the clusters are, the script computes the total internal inertia ($WCSS$), defined as the sum of squared distances between each data point and its assigned cluster center ($Y_k$):$$WCSS = \sum_{k=1}^{K} \sum_{X_i \in C_k} ||X_i - Y_k||^2$$The script plots this metric across multiple cluster counts to create the Elbow Graph. The optimal choice for $K$ is the "elbow" point where adding another cluster no longer significantly decreases the overall $WCSS$.🤝 ContributingContributions make the open-source community an amazing place to learn and build!Bash# 1. Fork the Project Repository
# 2. Setup your feature branch
git checkout -b feature/silhouette-analysis

# 3. Commit changes
git commit -m "Add: Silhouette score evaluation plotting"

# 4. Push branch updates
git push origin feature/silhouette-analysis

# 5. Open a Pull Request
📄 LicenseThis project is open-source software licensed under the MIT License.
