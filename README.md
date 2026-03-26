# 🍄 Mushroom Classification — Edible vs Poisonous

A machine learning project that classifies mushrooms as **edible or poisonous** using the UCI Mushroom Dataset. Multiple classification models are compared to find the best performer.

---

## 📊 Dataset

- **Source:** UCI Mushroom Dataset
- **Samples:** 8,124 mushrooms
- **Features:** 22 categorical/boolean features (after preprocessing: 21)
- **Target:** `poisonous` — 0 (Edible) / 1 (Poisonous)
- **Class Distribution:** 51.8% Edible — 48.2% Poisonous (balanced)
- **Missing Values:** None

---

## 🤖 Models Compared

| Model               | Test Accuracy | CV Accuracy (5-fold) |
|---------------------|:-------------:|:--------------------:|
| Random Forest ⭐    | **100.00%**   | 91.23%               |
| XGBoost             | **100.00%**   | 90.83%               |
| KNN                 | **100.00%**   | 86.62%               |
| SVM                 | **100.00%**   | 85.52%               |
| Logistic Regression | 96.00%        | 87.70%               |

> ⭐ **Best Model:** Random Forest (highest CV accuracy among 100% test accuracy models)

---

## 🔑 Top 5 Most Important Features (Random Forest)

1. **odor** — 0.2251
2. **spore_point_color** — 0.1731
3. **gill_size** — 0.1158
4. **ring_type** — 0.0757
5. **bruises** — 0.0536

---

## 📁 Project Structure

```
Mushroom-Classification/
│
├── Mushroom_Classification.ipynb   # Main notebook
├── Mushroom_Classification.html    # Full report with outputs & charts
├── mushrooms_classifications.csv   # Dataset
├── requirements.txt                # Dependencies
└── README.md
```

---

## ⚙️ Installation & Usage

```bash
# Clone the repository
git clone https://github.com/akifayn/mushroom-classification.git
cd mushroom-classification

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook Mushroom_Classification.ipynb
```

---

## 📈 Key Findings

- **Random Forest, XGBoost, KNN and SVM** all achieved **100% test accuracy**
- **Odor** is the single most important feature for classification
- The dataset is well-balanced — no class imbalance issues
- `veil_type` was dropped as it had only 1 unique value (no predictive power)

---

## 🛠️ Technologies

![Python](https://img.shields.io/badge/Python-3.13-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-latest-orange)
![XGBoost](https://img.shields.io/badge/XGBoost-latest-green)
![Pandas](https://img.shields.io/badge/Pandas-latest-lightblue)

- Python 3.13
- scikit-learn
- XGBoost
- Pandas, NumPy
- Matplotlib, Seaborn

---

## 👤 Author

**Muhammet Akif Ayan** — [@akifayn](https://github.com/akifayn)
