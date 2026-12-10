# 💳 Credit Risk Analysis Using Python

### An End-to-End Exploratory Data Analysis (EDA) Project

An end-to-end data analytics project using Python to understand borrower characteristics, loan patterns, and credit risk. This project explores how personal financial details, employment information, loan characteristics, and credit history are associated with loan status.

---

## 📌 Problem Statement

**Which borrower and loan characteristics are associated with credit risk?**

This project investigates how factors such as income, age, home ownership, employment length, loan amount, interest rate, loan grade, and previous credit history relate to loan status.

The main goal is to identify patterns in loan risk and generate meaningful insights that can support better and more responsible lending decisions.

---

## 🏦 Domain

**Finance – Banking and Credit Risk Analysis**

Credit risk analysis helps financial institutions understand borrower risk, evaluate lending patterns, and support responsible loan approval decisions.

---

## 📂 Dataset

The project uses a consumer loan dataset containing borrower details, financial information, loan characteristics, and credit history.

### **Dataset Features**

| **Feature** | **Description** |
|:---|:---|
| `person_age` | Borrower's age |
| `person_income` | Borrower's annual income |
| `person_home_ownership` | Home ownership status |
| `person_emp_length` | Employment length |
| `loan_intent` | Purpose of the loan |
| `loan_grade` | Loan credit grade |
| `loan_amnt` | Loan amount |
| `loan_int_rate` | Loan interest rate |
| `loan_status` | Loan status |
| `loan_percent_income` | Loan amount as a percentage of income |
| `cb_person_default_on_file` | Previous credit default record |
| `cb_person_cred_hist_length` | Credit history length |
| `age_group` | Borrower age category |

---

## 🛠️ Tools and Technologies

| **Tool** | **Purpose** |
|:---|:---|
| **Python 3** | Programming language |
| **Google Colab** | Development environment |
| **Pandas** | Data manipulation and analysis |
| **NumPy** | Numerical operations |
| **Matplotlib** | Data visualization |
| **Seaborn** | Statistical visualization |
| **SciPy** | Statistical testing |

---

## 🔄 Project Workflow

### **1. Data Loading and Inspection**

- Load the dataset.
- Examine dataset shape and structure.
- Check data types.
- Generate initial statistical summaries.

### **2. Data Preprocessing**

- Handle missing values.
- Check and remove duplicate records where appropriate.
- Correct data types.
- Create derived columns where required.
- Prepare data for analysis.

### **3. Exploratory Data Analysis (EDA)**

- Univariate Analysis
- Bivariate Analysis
- Multivariate Analysis
- GroupBy Analysis
- Pivot Tables
- Correlation Analysis
- Statistical Summaries

### **4. Data Visualization**

The project uses different visualizations to identify patterns and relationships.

- Bar Plots
- Line Charts
- Pie Charts
- Histograms
- Box Plots
- Scatter Plots
- Heatmaps

**All visualizations include appropriate titles, labels, legends, and formatting.**

### **5. Statistical Testing**

- Perform suitable statistical tests.
- Examine relationships between categorical variables.
- Interpret statistical findings.

### **6. Key Insights**

- Identify important borrower characteristics.
- Examine loan risk patterns.
- Summarize findings from the analysis.

### **7. Conclusion and Recommendations**

- Present the major findings.
- Provide recommendations based on the analysis.

---

## 📊 Key Insights

This section presents the actual findings obtained from the completed EDA, visualizations, and statistical tests.

The analysis focuses on:

- Loan risk across different age groups.
- Relationship between income and loan amount.
- Loan grade and loan status patterns.
- Interest rate and loan risk.
- Home ownership and employment characteristics.
- Credit history and previous default records.

---

## 💡 Recommendations

Recommendations will be developed based on the actual analytical results, focusing on:

- Responsible lending practices.
- Borrower risk assessment.
- Credit risk monitoring.
- Evaluation of loan characteristics.
- Better understanding of borrower financial profiles.

---

## ⚠️ Limitations

- Findings depend on the quality and completeness of the available dataset.
- Statistical associations do not necessarily indicate causation.
- Some categories may contain fewer observations than others.
- The analysis is limited to the variables available in the dataset.

---

## 📁 Repository Structure

```text
Credit-Risk-Analysis/
│
├── README.md
├── Credit_Risk_Analysis.ipynb
└── credit_risk_dataset.csv
```

**Note:** Update the notebook and dataset filenames to match the actual files uploaded to the repository.

---

## ▶️ How to Run

1. Download or clone the project repository.
2. Open Google Colab or Jupyter Notebook.
3. Upload the dataset.
4. Open the project notebook.
5. Install the required libraries if they are not already available:

```python
!pip install pandas numpy matplotlib seaborn scipy
```

6. Run the notebook cells in sequence.
7. Review the analysis, visualizations, and findings.

---

## 👩‍💻 Author

**Anakha**

**AI Driven Data Analytics Program**

**Project:** Credit Risk Analysis Using Python

---

⭐ **Thank you for visiting this project!**
