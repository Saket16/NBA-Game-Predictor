# 🏀 NBA Game Predictor

This project is an end-to-end data science pipeline that predicts the winners of NBA games using machine learning. It leverages historical game log data to engineer predictive features and trains a gradient boosting model to forecast outcomes. The final model achieves **74.2% accuracy** on unseen data from the 2023-2024 season, demonstrating the effectiveness of advanced feature engineering in a sports analytics context.

## Key Features & Findings

* **End-to-End Pipeline:** Covers the entire data science workflow from data scraping and cleaning to feature engineering, modeling, and evaluation.
* **Advanced Feature Engineering:** The model's predictive power is driven by engineered features such as 10-game rolling averages for team performance, rest day calculations, and home/away statistical splits.
* **Predictive Modeling:** An **XGBoost Classifier** was selected after outperforming baseline models like Logistic Regression and Random Forest.
* **Feature Importance Analysis:** The analysis reveals that recent offensive efficiency (rolling points per game) and defensive strength (opponent's rolling field goal percentage) are the most significant factors in predicting game outcomes.


---

## 🛠️ Tech Stack

* **Data Manipulation & Analysis:** Python, Pandas, NumPy
* **Machine Learning:** Scikit-learn, XGBoost
* **Data Visualization:** Matplotlib, Seaborn
* **Development Environment:** Jupyter Notebook

---

## 📈 Methodology

The project follows a structured data science workflow to ensure robust and reproducible results.

### 1. Data Collection
Game-by-game data for every team from the 2018-2024 NBA seasons was scraped from **Basketball-Reference**. The dataset includes standard box score statistics for each game.

### 2. Feature Engineering
This was the most critical phase. To provide the model with predictive context beyond simple season averages, the following features were engineered for each team before a game:
* **Rolling Averages:** 10-game rolling averages for key stats (Points, Field Goal %, 3-Point %, Assists, Rebounds, Turnovers) to capture a team's recent form.
* **Opponent Averages:** 10-game rolling averages for opponent stats to quantify a team's recent defensive performance.
* **Rest Days:** The number of days of rest a team had since their last game was calculated, as fatigue can be a significant factor.
* **Home Court Advantage:** A binary feature was created to indicate if a team was playing at home or away.

### 3. Modeling & Evaluation
The data was split chronologically, training on the 2018-2023 seasons and using the entire 2023-2024 season as a final, unseen test set to simulate real-world prediction. After tuning, the **XGBoost Classifier** was chosen for its performance and interpretability. The primary evaluation metric was **accuracy**, representing the percentage of games the model correctly predicted.

---

## 🚀 How to Run

To clone and run this project locally, follow these steps:

```bash
# 1. Clone the repository
git clone [https://github.com/](https://github.com/)[Your-Username]/NBA-Game-Predictor.git

# 2. Navigate to the project directory
cd NBA-Game-Predictor

# 3. Install the required dependencies
pip install -r requirements.txt

# 4. Open the Jupyter Notebook to view the analysis
jupyter notebook Game_Prediction_Analysis.ipynb
