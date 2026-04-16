### **Project Title: Housing Price Prediction via Linear Regression**

This project focuses on the implementation of a supervised machine learning model to predict the median value of owner-occupied homes. By analyzing various socio-economic and geographical factors, the model identifies key drivers in the real estate market and provides quantitative price estimates.

---

### **Overview**
Using the classic Boston Housing dataset, this project explores the relationship between neighborhood characteristics and housing prices. The primary objective is to build a reliable **Linear Regression** model while conducting deep Exploratory Data Analysis (EDA) to understand feature importance and data distribution.

---

### **Technical Workflow**

#### **1. Exploratory Data Analysis (EDA)**
* **Correlation Mapping:** Utilized Seaborn heatmaps to identify strong linear relationships between features (e.g., the positive correlation between average rooms and price).
* **Data Visualization:** Created scatter plots and distribution histograms to detect outliers and understand the variance within the dataset.

#### **2. Feature Selection**
The model analyzes several critical features, including:
* **CRIM**: Per capita crime rate.
* **RM**: Average number of rooms per dwelling.
* **LSTAT**: Percentage of lower status population.
* **DIS**: Weighted distances to employment centers.
* **PTRATIO**: Pupil-teacher ratio by town.

#### **3. Model Implementation**
* **Algorithm:** Linear Regression via `Scikit-Learn`.
* **Data Split:** 80/20 train-test split to ensure unbiased evaluation.
* **Normalization:** Investigated feature scaling to improve gradient descent performance.

#### **4. Evaluation Metrics**
The model's accuracy is measured using standard regression metrics:
* **Mean Absolute Error (MAE):** Average magnitude of the errors.
* **Root Mean Squared Error (RMSE):** Measure of how spread out these residuals are.
* **R-Squared Score:** To determine how much of the variance in the price is explained by our features.

---

### **Key Results**
* Successfully identified that **RM (Rooms)** and **LSTAT (Social Status)** are the most significant predictors of home value.
* Developed a visualization of **Actual vs. Predicted** prices to demonstrate the model’s reliability in a real-world scenario.

---

### **Technologies Used**
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-Learn
* **Visualization:** Matplotlib, Seaborn
* **Environment:** Google Colab / Jupyter Notebooks