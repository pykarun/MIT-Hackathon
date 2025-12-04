# 🚄 Shinkansen Bullet Train Passenger Satisfaction Prediction

[![MIT Hackathon](https://img.shields.io/badge/MIT-Hackathon-red)](https://github.com/pykarun/MIT-Hackathon)
[![Python](https://img.shields.io/badge/Python-3.11+-blue)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)](https://jupyter.org/)
[![Machine Learning](https://img.shields.io/badge/ML-Classification-green)](https://scikit-learn.org/)

## 🏆 Achievement

**Runner-Up Project** at the MIT Hackathon

![Runner-Up Certification](1752870094544.jpeg)

---

## 📋 Project Overview

This project analyzes passenger satisfaction for the Shinkansen Bullet Train in Japan using machine learning techniques. The goal is to predict passenger satisfaction based on various travel parameters and service quality metrics, helping identify key factors that influence overall travel experience.

### Problem Statement

The Shinkansen Bullet Train dataset contains information about passengers' travel experiences. Each passenger was surveyed about various aspects of their journey, including:
- On-time performance
- Service quality (WiFi, catering, cleanliness, etc.)
- Comfort metrics (seat comfort, legroom, etc.)
- Travel details (distance, delays, class, etc.)

The objective is to predict whether a passenger is satisfied or dissatisfied with their overall travel experience.

---

## 🎯 Key Features

- **Comprehensive EDA**: Univariate, bivariate analysis, and correlation heatmaps
- **Feature Engineering**: Created 7 new features including delay metrics, travel profiles, and intensity scores
- **Class Imbalance Handling**: SMOTE (Synthetic Minority Over-sampling Technique)
- **Multiple Model Comparison**: Evaluated 5 different ML algorithms
- **Professional Visualization**: Interactive charts and styled performance tables

---

## 🔬 Machine Learning Pipeline

### 1. **Data Preprocessing**
   - Merged travel and survey datasets
   - Handled missing values using mean imputation
   - One-hot encoding for categorical variables

### 2. **Feature Engineering**
   - `Total_Delay`: Combined departure and arrival delays
   - `Delay_Per_Mile`: Delay intensity per distance traveled
   - `Travel_Profile`: Combination of travel type and class
   - `Is_Business_Eco`: Flag for business travelers in economy
   - `Customer_Class_Tier`: Customer type and travel class combination
   - `Delay_Severity`: Categorized delays (None/Minor/Severe)
   - `Trip_Intensity`: Travel efficiency metric

### 3. **Model Training & Evaluation**
   Compared 5 machine learning algorithms:
   - Random Forest Classifier
   - XGBoost Classifier
   - AdaBoost Classifier
   - Logistic Regression
   - CatBoost Classifier

---

## 📊 Model Performance Results

| Model | Accuracy | Precision | Recall | F1-Score |
|-------|----------|-----------|--------|----------|
| **Random Forest** | **0.9495** | **0.9497** | **0.9495** | **0.9495** |
| **XGBoost** | **0.9495** | **0.9495** | **0.9495** | **0.9495** |
| **CatBoost** | **0.9476** | **0.9477** | **0.9476** | **0.9476** |
| AdaBoost | 0.9153 | 0.9163 | 0.9153 | 0.9151 |
| Logistic Regression | 0.8770 | 0.8810 | 0.8770 | 0.8771 |

### 🏅 Best Model
**Random Forest** and **XGBoost** achieved the highest accuracy of **94.95%**, with excellent precision, recall, and F1-scores across all metrics.

---

## 🛠️ Technologies Used

- **Python 3.11+**
- **Data Analysis**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn
- **Machine Learning**: 
  - Scikit-learn (Random Forest, Logistic Regression, AdaBoost)
  - XGBoost
  - CatBoost
  - LightGBM
- **Class Imbalance**: Imbalanced-learn (SMOTE)
- **Development**: Jupyter Notebook

---

## 📁 Project Structure

```
MIT-Hackathon/
├── Simplified.ipynb           # Main Jupyter notebook with complete analysis
├── Traveldata_train.csv       # Training travel data
├── Traveldata_test.csv        # Test travel data
├── Surveydata_train.csv       # Training survey data
├── Surveydata_test.csv        # Test survey data
├── requirements.txt           # Python dependencies
├── predictions.csv            # Generated predictions (output)
├── README.md                  # Project documentation
└── 1752870094544.jpeg        # Runner-up certification
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11 or higher
- Jupyter Notebook or VS Code with Jupyter extension

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/pykarun/MIT-Hackathon.git
   cd MIT-Hackathon
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the notebook**
   ```bash
   jupyter notebook Simplified.ipynb
   ```
   Or open `Simplified.ipynb` in VS Code

4. **Execute all cells** to:
   - Perform exploratory data analysis
   - Train and compare models
   - Generate predictions on test data
   - View performance visualizations

---

## 📈 Results & Insights

### Key Findings

1. **Delay Impact**: Total delay and delay per mile are strong predictors of satisfaction
2. **Service Quality**: WiFi, cleanliness, and onboard service significantly affect satisfaction
3. **Travel Class**: Business class passengers have different satisfaction patterns than economy
4. **On-time Performance**: Critical factor in overall passenger experience

### Model Insights

- **Random Forest** and **XGBoost** performed exceptionally well with 94.95% accuracy
- **SMOTE** effectively handled class imbalance, improving model performance
- Feature engineering provided significant boost to prediction accuracy
- All models showed consistent performance across precision, recall, and F1-score

---

## 📊 Visualizations

The notebook includes:
- Distribution plots for all numerical features
- Count plots for categorical features
- Bivariate analysis with box plots and grouped bar charts
- Correlation heatmap
- Model performance comparison charts (4-panel visualization)
- Styled performance tables with color gradients

---

## 🤝 Contributing

This is a hackathon project, but suggestions and feedback are welcome! Feel free to open an issue or submit a pull request.

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👨‍💻 Author

**Karun** - MIT Hackathon Runner-Up

- GitHub: [@pykarun](https://github.com/pykarun)

---

## 🙏 Acknowledgments

- MIT Hackathon organizers for the opportunity
- Shinkansen dataset providers
- Open-source ML community for amazing tools and libraries

---

**⭐ If you found this project helpful, please consider giving it a star!**