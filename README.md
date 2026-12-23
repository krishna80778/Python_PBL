<div align="center">

# 💸 Loan Default Prediction

**Will a borrower repay the loan? A first machine learning project that tries to find out.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)

</div>

## 🗺️ Pipeline

```mermaid
flowchart TD
    A[📄 Loan data<br/>20,000 rows, 151 columns] --> B[🧹 Keep Fully Paid and Charged Off]
    B --> C[🔧 Handle missing values and data types]
    C --> D[✂️ Cap outliers and encode categories]
    D --> E[📏 Scale numeric features]
    E --> F[🔀 80/20 train-test split]
    F --> G[🧠 PCA: 103 to 57 features]
    G --> H[🤖 SVM and KNN]
    H --> I[📊 Compare results]
```

## 📊 Results (test set, after PCA)

```mermaid
xychart-beta
    title "Accuracy (%)"
    x-axis ["SVM Linear", "SVM RBF", "SVM Poly", "KNN"]
    y-axis "Accuracy" 0 --> 100
    bar [98.6, 97.2, 96.3, 91.6]
```

| Model | Accuracy | ROC-AUC | Defaulters caught (recall) |
|:--|:-:|:-:|:-:|
| SVM (linear) | 98.6% | 0.998 | 98% |
| SVM (RBF) | 97.2% | 0.996 | 96% |
| SVM (polynomial) | 96.3% | 0.986 | 92% |
| KNN (k=7) | 91.6% | 0.939 | 62% |

> ⚠️ **Read these scores with care.** The features may include information recorded after a loan was issued (such as repayments and recoveries), which can reveal the outcome. Scaling was also fitted before the train-test split. Real-world performance would likely be lower.

## 📁 What's inside

| File | What it does |
|:--|:--|
| `PBL preprocessing .ipynb` | Phase 1: cleaning and preparing the data |
| `Phase 2.ipynb` | Phase 2: PCA, models and evaluation |
| `synopsis *.docx` | Project synopses |

## 🚀 Run it

```bash
git clone https://github.com/krishna80778/Python_PBL.git
cd Python_PBL
pip install numpy pandas scikit-learn matplotlib notebook
jupyter notebook
```

The dataset isn't included. Add your loan data as `dataset.csv` in this folder, then run `Phase 2.ipynb` from top to bottom.

## 🌱 Next steps

- Remove features that wouldn't be known when a loan is approved
- Split first, then fit the scaler and PCA on training data only

## 👥 Team

Krishna Mandal · Mansha · Samriddhi Agarwal
