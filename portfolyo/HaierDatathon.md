# Haier Europe 2025 Datathon - 4th Place Solution

## 🎯 Project Overview

**Competition:** Haier Europe 2025 Demand Forecasting Datathon  
**Platform:** Kaggle  
**Result:** 🏆 **4th Place**  
**Team:** Seyfullah Korkmaz & Doğukan Taha Tıraş  
**Date:** December 2025

---

## 📋 Problem Statement

Haier Europe, one of the world's leading home appliance manufacturers, challenged competitors to develop a **robust demand forecasting solution** capable of generating accurate **12-month demand forecasts** for their extensive product portfolio. The challenge required predictions at both **SKU (Stock Keeping Unit)** level and aggregated **product line** level.

### Business Requirements

| Requirement | Description |
|-------------|-------------|
| **12-Month Horizon** | Monthly frequency forecasts with fixed prediction window |
| **SKU-Level Granularity** | Predictions at the most detailed level for operational planning |
| **Hierarchical Consistency** | Aggregated forecasts must align across product categories |
| **Phase-Out Detection** | Models must recognize product discontinuation patterns |
| **Production-Ready** | Explainable, robust solutions for real-world deployment |

---

## 📊 Dataset Overview

| Dataset | Records | Features |
|---------|---------|----------|
| Training Data (train.csv) | 278,901 | 4 |
| Product Master (product_master.csv) | 14,351 | 10 |
| Merged Dataset | 278,901 | 13 |

**Key Characteristic:** ~96% sparse dataset (majority of time-series entries are zero)

---

## 🔬 Technical Approach

### Part 1: Comprehensive Exploratory Data Analysis (EDA)

Our analysis covered 10 critical dimensions:

1. **Data Integrity Analysis**
   - Missing value patterns
   - Data quality assessment
   - Anomaly detection

2. **Time Series Dynamics**
   - Seasonality decomposition
   - Trend analysis
   - Autocorrelation patterns (ACF/PACF)

3. **Product Lifecycle Analysis ("Zombie Sales")**
   - "Death curve" modeling for discontinued products
   - End-of-life pattern recognition
   - Decay rate estimation

4. **New Product Introduction (NPI)**
   - Ramp-up pattern analysis
   - Cold-start prediction strategies
   - Launch curve modeling

5. **Demand Classification (Syntetos-Boylan Matrix)**
   - Smooth demand patterns
   - Intermittent demand
   - Erratic demand
   - Lumpy demand

6. **Hierarchical Stability**
   - Volatility reduction at aggregated levels
   - Cross-category correlations

7. **Pareto Analysis**
   - 80/20 rule identification
   - Sample weighting strategy development

8. **Lag Correlation Analysis**
   - Feature importance preview
   - Optimal lag selection

9. **Market Dynamics**
   - Volume vs. Risk bubble chart analysis
   - Market segment profiling

10. **Product Age Distribution**
    - Portfolio health assessment
    - Lifecycle stage classification

---

### Part 2: Modeling & Forecasting Pipeline

#### Technology Stack

| Category | Technology | Purpose |
|----------|------------|---------|
| Data Processing | **Polars** | High-performance data manipulation (10x faster than Pandas) |
| Machine Learning | **LightGBM** | Gradient boosting framework |
| Validation | **XGBoost, CatBoost** | Ensemble validation |
| Scientific | **NumPy, SciPy** | Numerical computations |
| Visualization | **Matplotlib, Seaborn** | Data visualization |

#### Why Polars over Pandas?

Given the dataset's extreme sparsity (~96%) and size, we leveraged **Polars** for:
- **10x faster processing** than traditional Pandas
- **Memory efficiency** for large sparse matrices
- **Lazy evaluation** for optimized query execution

#### Feature Engineering

```
├── Lag Features
│   ├── t-1  (Previous month)
│   ├── t-3  (Quarterly lag)
│   └── t-12 (Annual seasonality)
│
├── Rolling Window Features
│   ├── Moving averages (3, 6, 12 months)
│   └── Rolling standard deviation
│
└── Hierarchical Features
    ├── Category-level historical performance
    └── Brand-level aggregated patterns
```

#### Model Architecture: Hybrid Ensemble

We implemented a **Two-Stage Hybrid Model** with **10-Seed Ensemble**:

```
Stage 1: Classification (LGBMClassifier)
├── Predicts: Will the product sell? (Binary: 0 vs >0)
├── Purpose: Handle extreme sparsity
└── Output: Probability of sale

                    ↓

Stage 2: Regression (LGBMRegressor - Tweedie)
├── Predicts: Quantity for non-zero sales
├── Loss Function: Tweedie (handles zero-inflated data)
└── Output: Expected demand quantity
```

**10-Seed Ensemble Strategy:**
- Train 10 models with different random seeds
- Average predictions to reduce variance
- Improve generalization and reduce overfitting

#### Strategic Interventions

| Strategy | Description | Impact |
|----------|-------------|--------|
| **NPI Boost (+15%)** | New products receive 15% boost during first 3 months | Captures launch momentum |
| **Zombie Decay** | Phase-out products' predictions decay towards zero | Prevents over-forecasting |
| **Recursive Forecasting** | Sequential month-by-month predictions using prior outputs | Maintains temporal coherence |
| **Volume Calibration** | Final scaling to match expected market volume (~20.8M units) | Ensures practical feasibility |

---

## 📈 Evaluation Metric

**Regularized WMAPE (rWMAPE)** - A robust metric with anti-gaming mechanisms:

### Formula Components:
- **Mass-bias penalty (λ):** Ensures balanced totals between actuals and forecasts
- **Zero-collapse penalty (γ):** Prevents exploitation through artificially low predictions

### Scoring:
```
Score = 1 / rWMAPE
```
- Baseline score ≈ 1.0
- Higher scores indicate better performance
- Our solution significantly outperformed baseline

---

## 🏆 Key Results & Achievements

| Metric | Achievement |
|--------|-------------|
| **Final Ranking** | 4th Place |
| **Competition** | Haier Europe 2025 Datathon |
| **Baseline Score** | ~1.0 |
| **Our Score** | Significantly above baseline |

### Success Factors:

✅ **Data Efficiency:** Polars-powered processing enabled rapid iteration on large sparse datasets

✅ **Ensemble Stability:** 10-Seed strategy reduced prediction variance and overfitting risk

✅ **Domain Knowledge Integration:** Strategic interventions for Phase-Out and NPI products aligned with business reality

✅ **Hierarchical Learning:** Leveraging category/brand patterns improved SKU-level predictions through knowledge transfer

---

## 🛠️ Technical Skills Demonstrated

### Data Science & Analytics
- Time Series Analysis & Forecasting
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Demand Classification (Syntetos-Boylan)
- Hierarchical Forecasting

### Machine Learning
- Gradient Boosting (LightGBM, XGBoost, CatBoost)
- Ensemble Methods
- Two-Stage Classification-Regression Pipeline
- Tweedie Regression for Zero-Inflated Data
- Cross-Validation Strategies

### Programming & Tools
- Python 3.11
- Polars (High-Performance DataFrame)
- NumPy, SciPy
- Matplotlib, Seaborn
- Jupyter Notebooks

### Business Acumen
- Demand Forecasting
- Supply Chain Optimization
- Product Lifecycle Management
- Phase-Out/Discontinuation Modeling

---

## 📁 Project Structure

```
haier-datathon-2025-4th-place/
├── README.md                    # Project documentation
├── haier-datathon-tr.ipynb      # Main notebook (Turkish)
├── haier-datathon-en.ipynb      # Main notebook (English)
└── haier_overview.txt           # Competition overview
```

---

## 🔗 Links

- **Competition:** [Haier Europe 2025 Datathon on Kaggle](https://www.kaggle.com/competitions/haier-europe-2025-datathon)
- **GitHub Repository:** [haier-datathon-2025-4th-place](https://github.com/dodovlski/haier-datathon-2025-4th-place)

---

## 💡 Key Takeaways

1. **Sparse Data Requires Special Attention:** With 96% sparsity, traditional methods fail. Our two-stage approach (classify then regress) was crucial.

2. **Domain Knowledge is Invaluable:** Understanding product lifecycles (NPI, Phase-Out) allowed us to implement strategic interventions that boosted performance.

3. **Ensemble Stability Matters:** In competitions, reducing variance through multi-seed ensembles can make the difference between good and great.

4. **Technology Choice Impacts Iteration Speed:** Using Polars instead of Pandas accelerated our development cycle significantly.

---

## 📞 Contact

**Doğukan Taha Tıraş**  
- GitHub: [@dodovlski](https://github.com/dodovlski)  
- LinkedIn: [Doğukan Taha Tıraş](https://linkedin.com/in/dogukan-taha-tiras)

---

*This project demonstrates expertise in time series forecasting, machine learning, and business-oriented demand prediction for enterprise-scale applications.*
