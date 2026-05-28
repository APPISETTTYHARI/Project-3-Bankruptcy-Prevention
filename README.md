# 🏢 Project 3 — Bankruptcy Prevention Predictor (Classification)

A **Machine Learning classification project** that predicts whether a company is at risk of bankruptcy based on its risk profile. Includes a **Streamlit web app** with interactive risk visualization and prediction confidence charts.

---

## 📋 Problem Statement

Bankruptcy prediction is critical for financial institutions, investors, and policymakers. This project builds a classification model to predict bankruptcy risk using six key company risk indicators: Industrial Risk, Management Risk, Financial Flexibility, Credibility, Competitiveness, and Operating Risk.

---

## 📂 Project Files

| File | Description |
|------|-------------|
| `DSP_3_.ipynb` | Complete EDA, feature engineering, model building & evaluation |
| `bankruptcy-prevention.xlsx` | Dataset with company risk profiles |
| `bankruptcy_model.pkl` | Pre-trained ML model (ready to use!) |
| `app.py` | Streamlit deployment app with charts & visualizations |
| `Bankruptcy_Prevention_Project_Objective.docx` | Business objective document |
| `project 3 deployment one.png` | Deployment screenshot |

---

## 📊 Dataset Features

| Feature | Values | Description |
|---------|--------|-------------|
| `industrial_risk` | Low (0.0) / Medium (0.5) / High (1.0) | Risk level of the industry |
| `management_risk` | Low (0.0) / Medium (0.5) / High (1.0) | Quality of company management |
| `financial_flexibility` | Low (0.0) / Medium (0.5) / High (1.0) | Company's financial adaptability |
| `credibility` | Low (0.0) / Medium (0.5) / High (1.0) | Company's credibility & reputation |
| `competitiveness` | Low (0.0) / Medium (0.5) / High (1.0) | Market competitiveness |
| `operating_risk` | Low (0.0) / Medium (0.5) / High (1.0) | Operational risk level |
| **Target** | 0 = Non-Bankruptcy / 1 = Bankruptcy | Prediction output |

---

## 🚀 How to Deploy with Streamlit

### Step 1 — Clone the Repository

```bash
git clone https://github.com/APPISETTTYHARI/Project-3-Bankruptcy-Prevention.git
cd Project-3-Bankruptcy-Prevention
```

### Step 2 — Install Dependencies

```bash
pip install streamlit joblib numpy pandas matplotlib scikit-learn
```

### Step 3 — Run the Streamlit App

The model (`bankruptcy_model.pkl`) is already included, so you can run directly:

```bash
streamlit run app.py
```

This will open the app in your browser at `http://localhost:8501`

### Step 4 — Use the App

The app has a **two-column layout** for entering risk factors:

| Left Column | Right Column |
|-------------|-------------|
| 🏭 Industrial Risk (Low/Med/High) | 📋 Credibility (Low/Med/High) |
| 👔 Management Risk (Low/Med/High) | ⚔️ Competitiveness (Low/Med/High) |
| 💰 Financial Flexibility (Low/Med/High) | ⚙️ Operating Risk (Low/Med/High) |

Click **"Predict"** to get:

1. ✅ **Prediction Result** — Bankruptcy or Non-Bankruptcy with color-coded alert
2. 📊 **Prediction Confidence** — Horizontal bar chart showing probability for each class
3. 📈 **Risk Profile Chart** — Bar chart visualizing all 6 risk factors (green = low, red = high)

---

## 📸 Deployment Screenshot

![Deployment Screenshot](project%203%20deployment%20one.png)

---

## 🛠️ Tech Stack

- **Python** — Core language
- **Pandas & NumPy** — Data manipulation
- **Matplotlib** — Visualization (confidence & risk profile charts)
- **Scikit-learn** — ML model training (Classification)
- **Joblib** — Model serialization
- **Streamlit** — Web app deployment

---

## 📄 License

This project is for educational purposes as part of a Data Science course.

---

<p align="center">Made with ❤️ by <strong>APPISETTTYHARI</strong></p>
