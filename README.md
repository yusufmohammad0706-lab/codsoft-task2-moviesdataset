# 🎬 Movie Rating Prediction with Python

A machine learning project that predicts IMDb ratings of Indian movies based on features like Genre, Director, Actors, Votes, and more. Built as **Task 2** of the CodSoft Data Science Internship.

---

## 📌 Project Overview

The goal of this project is to analyze historical IMDb movie data and develop a regression model that accurately estimates the rating given to a movie by users. This project covers data cleaning, feature engineering, exploratory data analysis, cross-validation, and machine learning modeling using regression techniques.

---

## 📁 Dataset

- **File:** `IMDb_Movies_India_1_.csv`
- **Source:** [Kaggle - IMDb Movies India](https://www.kaggle.com/)
- **Shape:** 15,509 rows × 10 columns

| Column | Description |
|---|---|
| `Name` | Movie name |
| `Year` | Release year |
| `Duration` | Movie duration (in minutes) |
| `Genre` | Movie genre |
| `Rating` | IMDb rating ⭐ (Target variable) |
| `Votes` | Number of user votes |
| `Director` | Director name |
| `Actor 1` | Lead actor |
| `Actor 2` | Supporting actor 1 |
| `Actor 3` | Supporting actor 2 |

---

## 🛠️ Technologies Used

- **Python 3**
- **Pandas** – Data manipulation
- **NumPy** – Numerical operations
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Machine learning models & evaluation

---

## ⚙️ Installation & Setup

1. **Clone the repository**
```bash
git clone https://github.com/your-username/movie-rating-prediction.git
cd movie-rating-prediction
```

2. **Install required libraries**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. **Run the script**
```bash
python movie_rating_prediction_v2.py
```

---

## 🔄 Project Workflow

```
SECTION 1 : Load Dataset
         ↓
SECTION 2 : Data Cleaning
   → Drop rows with missing Rating
   → Extract Year, Duration, Votes as numbers
   → Create new features: Decade, LogVotes
   → Fill missing values
         ↓
SECTION 3 : Feature Engineering
   → Label encode Genre, Director, Actors
   → Group rare values as 'Other'
         ↓
SECTION 4 : Exploratory Data Analysis (EDA)
   → 6 different visualizations
         ↓
SECTION 5 : Model Training
   → MinMaxScaler for feature scaling
   → Train/Test Split (80% / 20%)
   → 3 Regression Models + 5-Fold Cross Validation
         ↓
SECTION 6 : Result Visualization
   → Actual vs Predicted
   → Error Distribution
   → MAE Comparison
         ↓
SECTION 7 : Final Summary Report
```

---

## ✨ New Features Created

| Feature | Description |
|---|---|
| `Decade` | Decade of movie release (e.g. 1990, 2000, 2010) |
| `LogVotes` | Log-transformed Votes to handle skewness |

---

## 🤖 Models Used & Results

| Model | MAE | RMSE | R² Score | CV R² (5-fold) |
|---|---|---|---|---|
| Decision Tree | 0.9276 | 1.2361 | 0.1970 | 0.2085 |
| K-Nearest Neighbors | 0.9098 | 1.1710 | 0.2794 | 0.2512 |
| **Support Vector (SVR)** ✅ | **0.8673** | **1.1471** | **0.3086** | **0.3105** |

> 🏆 **Support Vector Regressor (SVR)** performed best with **R² Score of 0.3086** and lowest MAE of **0.8673**

### 📐 Metrics Explained

| Metric | Meaning |
|---|---|
| **MAE** | Mean Absolute Error — average prediction error, lower is better |
| **RMSE** | Root Mean Squared Error — penalizes large errors, lower is better |
| **R²** | How well model explains variance in ratings, higher is better (max = 1.0) |
| **CV R²** | Average R² across 5 folds — shows model consistency |

---

## 📊 Output Charts

### 1. EDA Analysis (`eda_movies_v2.png`) — 6 Plots
- Rating distribution by top genres (Boxplot)
- Average rating by decade (Bar chart)
- Genre vs Decade heatmap
- Log(Votes) vs Rating with trend line
- Duration vs Rating scatter
- Rating density curve (KDE) with mean & median

### 2. Model Results (`model_results_v2.png`) — 3 Plots
- Actual vs Predicted ratings scatter
- Prediction error distribution histogram
- MAE comparison across all models

---

## 💡 Key Findings

- **Log(Votes)** is the strongest predictor — more votes = more reliable and higher ratings
- **Director & Actor** encoding helped capture quality patterns
- **Decade** feature revealed that older movies tend to have higher average ratings
- **SVR with RBF kernel** handled non-linear relationships best among the three models
- **5-Fold Cross Validation** confirmed model stability — CV R² closely matched test R²

---

## 📂 Project Structure

```
movie-rating-prediction/
│
├── IMDb_Movies_India_1_.csv          # Dataset
├── movie_rating_prediction_v2.py     # Main Python script
├── eda_movies_v2.png                 # EDA visualization (6 plots)
├── model_results_v2.png              # Model evaluation charts
└── README.md                         # Project documentation
```

---

## 🙋‍♂️ Author

**Your Name**
- GitHub: [Mohammad Yusuf](https://github.com/yusufmohammad0706-lab)
- LinkedIn: [Yusuf Mohammad](https://www.linkedin.com/in/yusuf-mohammad-50a142381?utm_source=share_via&utm_content=profile&utm_medium=member_android)

---



---

⭐ If you found this project helpful, please give it a star!
