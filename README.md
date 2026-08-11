# 🤖 Machine Learning Basics

This project is part of my Machine Learning learning journey. The goal of this task is to understand the fundamental concepts of **Supervised Learning, Train-Test Split, and Linear Regression** using Python and Scikit-learn.

## 📌 Objectives

* Understand the basics of Machine Learning.
* Learn what Supervised Learning means.
* Understand the difference between Regression and Classification.
* Learn about Features and Target variables.
* Understand the purpose of Training and Testing datasets.
* Implement `train_test_split()`.
* Build a Linear Regression model.
* Train the model using `.fit()`.
* Make predictions using `.predict()`.
* Evaluate the model using R² Score.
* Visualize the Linear Regression line using Matplotlib.

## 🧠 Concepts Covered

### 1. Supervised Learning

Supervised Learning is a type of Machine Learning where the model learns from data containing known input and output values.

Example:

```text
Hours Studied → Exam Score
```

The input is called the **Feature (X)** and the value we want to predict is called the **Target (y)**.

### 2. Regression

Regression is used when the target is a numerical value.

Examples:

* House price prediction
* Salary prediction
* Sales forecasting
* Exam score prediction

### 3. Classification

Classification is used when the target belongs to a category.

Examples:

* Spam / Not Spam
* Pass / Fail
* Cat / Dog

### 4. Train-Test Split

The dataset is divided into two parts:

```text
Dataset
   │
   ├── Training Data → Used to train the model
   │
   └── Testing Data  → Used to evaluate the model
```

In this project, **80% of the data is used for training and 20% for testing**.

### 5. Linear Regression

Linear Regression is a supervised learning algorithm used to predict a continuous numerical value by learning a linear relationship between the input and output.

In this project, the model learns the relationship between:

```text
Hours Studied → Exam Score
```

## 📊 Dataset

For this beginner project, a small sample dataset was created manually.

| Hours Studied | Exam Score |
| ------------: | ---------: |
|             1 |         35 |
|             2 |         40 |
|             3 |         50 |
|             4 |         55 |
|             5 |         65 |
|             6 |         70 |
|             7 |         78 |
|             8 |         85 |

The objective is to use **Hours Studied** to predict the **Exam Score**.

## 🛠️ Technologies Used

* Python
* Pandas
* Matplotlib
* Scikit-learn
* Jupyter Notebook

## 📂 Project Structure

```text
Machine-Learning-Basics/
│
├── machine_learning_basics.ipynb
├── README.md
└── requirements.txt
```

## 🚀 Implementation Workflow

The Machine Learning workflow used in this project is:

```text
Dataset
   ↓
Select Features (X)
   ↓
Select Target (y)
   ↓
Train-Test Split
   ↓
Create Linear Regression Model
   ↓
Train Model
   ↓
Make Predictions
   ↓
Evaluate Model
   ↓
Visualize Results
```

## 💻 Main Python Code

### Import Libraries

```python
import pandas as pd
import matplotlib.pyplot as plt

from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import r2_score
```

### Create Dataset

```python
data = {
    "Hours": [1, 2, 3, 4, 5, 6, 7, 8],
    "Score": [35, 40, 50, 55, 65, 70, 78, 85]
}

df = pd.DataFrame(data)
```

### Define Features and Target

```python
X = df[["Hours"]]
y = df["Score"]
```

### Train-Test Split

```python
X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42
)
```

### Create and Train the Model

```python
model = LinearRegression()

model.fit(X_train, y_train)
```

### Make Predictions

```python
y_pred = model.predict(X_test)

print("Predicted values:", y_pred)
```

### Evaluate the Model

```python
r2 = r2_score(y_test, y_pred)

print("R² Score:", r2)
```

### Visualize the Regression Line

```python
plt.scatter(X, y)

plt.plot(X, model.predict(X))

plt.xlabel("Hours Studied")
plt.ylabel("Exam Score")
plt.title("Linear Regression")

plt.show()
```

## 📈 Expected Outcome

After completing this project, I should be able to:

* Explain the basic concept of Machine Learning.
* Explain Supervised Learning.
* Differentiate between Regression and Classification.
* Identify Features and Target variables.
* Explain why datasets are divided into training and testing sets.
* Implement a Train-Test Split.
* Build and train a Linear Regression model.
* Generate predictions.
* Evaluate a regression model using R² Score.
* Visualize the regression line.

## 📦 Installation

Install the required libraries using:

```bash
pip install pandas matplotlib scikit-learn
```

Or install them from `requirements.txt`:

```bash
pip install -r requirements.txt
```

## 🎯 Learning Outcome

This project helped me build a foundation in **Machine Learning** and understand the basic workflow of training and evaluating a supervised learning model.

It also provided practical experience with **Scikit-learn**, which will be used for more advanced Machine Learning algorithms in future projects.

## 🔮 Next Steps

After completing this task, I plan to learn:

* Multiple Linear Regression
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* Mean Absolute Error (MAE)
* Feature Scaling
* Polynomial Regression
* Classification Algorithms
* Decision Trees
* Model Evaluation

---

### 👨‍💻 Author

**Parthasarathi Sahoo**

Machine Learning & Data Science Learner
