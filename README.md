# Flipkart Customer Satisfaction Classification

A comprehensive machine learning project aimed at analyzing customer reviews from Flipkart, performing detailed Exploratory Data Analysis (EDA), and building predictive models to classify customer satisfaction.

---

## 📌 Overview
This project focuses on classifying customer satisfaction (satisfied/unsatisfied) based on review text and metadata. It includes:
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Feature engineering
- Model building and evaluation
- Business impact insights

---

## 📂 Project Structure

```
├── Customer_support_data.csv   # Raw customer support dataset
├── Flipkart_csat.ipynb         # Main Jupyter notebook (EDA, modeling, results)
├── Images/                     # Visualizations and plots used in analysis
├── best_logistic_model.joblib  # Saved best ML model
├── requirements.txt            # Python dependencies
└── README.md                   # Project documentation
```

---

## 🛠️ Tech Stack
- **Python**
- **Pandas**, **NumPy**
- **Matplotlib**, **Seaborn**
- **Scikit-learn**
- **NLTK / SpaCy** for text preprocessing

---

## 🔍 Exploratory Data Analysis (EDA)

### 📊 Average CSAT by Category
![Average CSAT by Category](Images/avg_csat_by_category.png)
Shows which complaint types (e.g., Delivery, Refund, Payment) have the highest and lowest customer satisfaction scores. Helps identify areas needing improvement.

### 📊 CSAT by Support Channel
![CSAT by Channel](Images/channel_csat.png)
Visualizes customer satisfaction across different support channels (e.g., Email, Chat, Phone). Reveals which channels perform best and where to focus training/resources.

### 📊 Distribution of Tickets by Channel
![Distribution by Channel](Images/distribution_by_channel.png)
Shows the volume of support tickets handled by each channel, helping allocate resources and understand customer preferences.

### 📊 Missing Values Heatmap
![Missing Values](Images/missing_values.png)
Highlights missing data across features, guiding data cleaning and imputation strategies for robust modeling.

### 📊 Monthly CSAT Trend
![Monthly CSAT Trend](Images/monthly_csat_trend.png)
Tracks customer satisfaction scores over time, revealing seasonality, trends, and the impact of business changes or campaigns.

### 📊 Pairplot of Key Metrics
![Pairplot Key Metrics](Images/pairplot_key_metrics.png)
Displays relationships and correlations between important features, supporting feature selection and understanding of data structure.

### 📊 CSAT vs. Resolution Time
![Time vs CSAT](Images/time_vs_csat.png)
Analyzes how resolution time affects customer satisfaction, emphasizing the importance of quick issue resolution.

### 📊 Top 10 Agents by CSAT
![Top 10 Agents](Images/top10_agents.png)
Ranks support agents by their average CSAT scores, identifying top performers and opportunities for coaching.

### 📊 Random Forest Classification Results
![RandomForest Classification](Images/RandomForest_Classification.png)
Shows the confusion matrix and evaluation metrics for the Random Forest model, illustrating its predictive power and areas for improvement.

### 📊 Model-3 Evaluation Metrics
![Model-3 Evaluation Metrics](Images/Model-3 Evaluation Metrics.png)
Final model performance chart (XGBoost/RandomForest), summarizing accuracy, precision, recall, F1-score, and business impact. Demonstrates the effectiveness of the deployed solution.

---

## 🧼 Data Preprocessing
The preprocessing pipeline includes:
- Handling missing values
- Text cleaning (lowercasing, punctuation removal, stopword removal)
- Lemmatization/Stemming
- TF-IDF vectorization

---

## 🤖 ML Models Evaluated
Several classification models were trained:
- Logistic Regression
- Random Forest
- XGBoost
- SVM

Each model was evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

---

## 🏆 Final Model Selection
**XGBoost** was selected as the final model due to its:
- Higher accuracy
- Robust handling of text feature sparsity
- Better generalization performance

---

## 📈 Feature Importance & Explainability
Using **SHAP**, the most influential features included:
- Words with strong sentiment polarity
- Review length
- Presence of product defect keywords

*(Insert shap summary plot here)*

---

## 📉 Business Impact
This model supports stakeholder goals by enabling:
- Proactive handling of dissatisfied customers
- Better product quality monitoring
- Enhanced customer experience with actionable insights

---

## 🚀 How to Run
```bash
# Clone repo
git clone https://github.com/your-repo/flipkart-csat.git
cd flipkart-csat

# Install dependencies
pip install -r requirements.txt

# Run Jupyter notebook
jupyter notebook
```

---

## 🤝 Contributions
Contributions are welcome! Feel free to open issues and submit PRs.

---

## 📧 Contact
For queries, reach out at **sgcheryy757@gmail.com**.

