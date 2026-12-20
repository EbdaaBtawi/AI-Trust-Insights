# 🔍 AI Trust Insights

**How much do people trust AI-generated answers, and what drives that trust? A full data collection and preprocessing pipeline on 1,000 user-rated responses from 6 AI models.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-154F5B)

> Course project for **Data Collection and Preprocessing**, College of Computing, Umm Al-Qura University (team of 6).

## 📂 Dataset
- 1,000 AI responses rated by real users (Kaggle), across 23 attributes
- **Models:** Claude, GPT-4, Gemini, ChatGPT-3.5, Llama and Mistral
- **12 query categories**, including math, creative writing, financial advice and opinion-based questions
- Key fields include AI confidence, answer accuracy, trust score (out of 10), verification time, and whether the answer cited sources, hedged or included a disclaimer

## 🔧 What we did

| Stage | Steps |
|---|---|
| **Exploration** | Inspected the data, handled duplicates, added IDs, sampled rows, and summarized with `groupby` and `pivot_table` |
| **Missing values** | Imputed 935 missing cells, choosing a method for each column type |
| **Outliers** | Detected outliers with boxplots and the IQR rule, then reviewed and treated them |
| **Scaling and encoding** | Checked skewness, then applied MinMaxScaler and RobustScaler, plus one-hot and label encoding |
| **Feature selection** | Used a correlation filter, RFE (top 3 features) and PCA (2 components keep 99.42% of the variance) |
| **Reshaping** | Used pivot / melt, stack / unstack, crosstab and `cut()` binning to produce tidy data |
| **Text preprocessing** | Normalized text, removed punctuation and stopwords, tokenized, applied stemming and lemmatization, and counted word frequencies |

## 💡 Key finding
**AI confidence is the strongest signal of user trust:**
- Confidence ↔ accuracy: **r = 0.86**
- Confidence ↔ trust: **r = 0.70**

When a model sounds more confident, users trust it more, and in this data confident answers were also more accurate.

## 🛠️ Tools
Python · Pandas · NumPy · Scikit-learn · NLTK · Matplotlib · Seaborn · Jupyter

## 👩‍💻 Team
Ebdaa Btawi · Eejab Ali · Ensherah Alghamdi · Dina Rummani · Nouf bin Taleb · Rivan Alnabati

Supervised by Dr. Maram Barifah · College of Computing, Umm Al-Qura University
