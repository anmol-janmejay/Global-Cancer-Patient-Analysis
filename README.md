# 🧠 Global Cancer Patients Analysis & Severity Prediction

## 📌 Project Overview

This project focuses on analyzing a global cancer patient dataset (2015–2024) and building a Machine Learning model to predict the **Target Severity Score** of cancer patients using demographic and medical-related features.

The project includes:

* Data Collection using Kaggle API
* Data Cleaning & Preprocessing
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Machine Learning Model Training
* Model Evaluation
* Data Visualization

---

# 📂 Dataset

Dataset Source: Kaggle
Dataset Name: **Global Cancer Patients 2015–2024**

The dataset contains information such as:

* Patient Age
* Gender
* Country/Region
* Cancer Type
* Cancer Stage
* Survival Years
* Treatment Cost
* Target Severity Score

---

# 🚀 Technologies & Libraries Used

## 🐍 Programming Language

* Python

## 📚 Libraries

* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn
* kaggle API
* zipfile

---

# 📊 Project Workflow

## 1️⃣ Dataset Download

The dataset is downloaded directly from Kaggle using the Kaggle API.

```python
!kaggle datasets download -d zahidmughal2343/global-cancer-patients-2015-2024
```

---

## 2️⃣ Data Extraction

The downloaded ZIP file is extracted using Python’s zipfile module.

---

## 3️⃣ Data Exploration

Performed:

* Dataset overview
* Data type inspection
* Duplicate value checking
* Descriptive statistics

---

## 4️⃣ Exploratory Data Analysis (EDA)

Visualization techniques used:

* Histogram
* KDE Plot
* Bar Plot
* Pie Chart

### Insights Explored

* Age Distribution
* Gender Distribution
* Country-wise Distribution
* Cancer-related trends

---

# 🤖 Machine Learning Model

## Model Used

* Random Forest Regressor

## Objective

Predict the **Target Severity Score** based on patient and cancer-related information.

---

# ⚙️ Preprocessing Steps

### Label Encoding

Categorical columns converted into numerical format:

* Gender
* Country_Region
* Cancer_Type
* Cancer_Stage

### Train-Test Split

* 80% Training Data
* 20% Testing Data

---

# 📈 Model Evaluation

The model was evaluated using:

* R² Score

The project compares training and testing performance to analyze model accuracy and generalization.

---

# 📁 Project Structure

```bash
├── analysis.ipynb
├── global_cancer_patients_2015_2024.csv
├── README.md
```

---

# ▶️ How to Run the Project

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/your-repo-name.git
```

## 2. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn kaggle
```

## 3. Run Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook and run all cells.

---

# 📌 Key Learning Outcomes

Through this project, I learned:

* Data preprocessing techniques
* Exploratory Data Analysis
* Data visualization
* Feature encoding
* Machine Learning model training
* Model evaluation using R² score
* Working with real-world healthcare datasets

---

# 🔮 Future Improvements

* Hyperparameter tuning using GridSearchCV
* Feature importance analysis
* Deployment using Flask or Streamlit
* Advanced ML algorithms comparison
* Dashboard creation for visualization

---

# 👨‍💻 Author

Anmol Janmejay

ECE Graduate | Aspiring AI/ML Engineer | Full Stack Developer

---

# ⭐ If You Like This Project

Give this repository a star ⭐ and feel free to contribute or provide feedback.
