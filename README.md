# 🧠 Yahoo Sales Prediction using LSTM

A deep learning project that predicts **future Yahoo sales** using historical time-series data and **Long Short-Term Memory (LSTM)** neural networks.  
This project demonstrates complete steps — from data preprocessing and model training to evaluation and visualization — providing a practical example of time-series forecasting in Python.

---

## 📊 Project Overview

The goal of this project is to build a **sequence prediction model** capable of learning temporal patterns in Yahoo’s sales dataset.  
Using an LSTM network, the model captures long-term dependencies between previous sales and predicts future trends.

### **Key Features**
- 📈 Data preprocessing with scaling and windowing for LSTM input  
- 🧮 Deep learning model built using **Keras / TensorFlow**  
- 🔁 Train-validation split with model evaluation (MAE, RMSE)  
- 📊 Visualization of actual vs predicted sales  
- 💾 Model saved for reuse and deployment  
- ⚙️ Streamlit app for interactive predictions (optional deployment)

---

## 🧰 Tech Stack

| Category | Tools |
|-----------|-------|
| **Language** | Python 3 |
| **Libraries** | Pandas, NumPy, Matplotlib, Seaborn |
| **Deep Learning** | TensorFlow / Keras |
| **Model** | LSTM (Long Short-Term Memory) |
| **Deployment** | Streamlit |
| **Version Control** | Git, GitHub |

---

## 🧩 Workflow

1. **Data Loading**
   - Load `yahoo_data.xlsx` (sales time series) into a Pandas DataFrame.
2. **Data Preprocessing**
   - Handle missing values, normalize with `MinMaxScaler`.
   - Create sequences of past observations for supervised learning.
3. **Model Architecture**
   - Build a sequential **LSTM model** with dropout regularization.
   - Optimize with **Adam optimizer** and **Mean Squared Error** loss.
4. **Model Training**
   - Train for multiple epochs with early stopping to prevent overfitting.
5. **Evaluation**
   - Compare predictions against actual values using MAE, RMSE.
6. **Visualization**
   - Plot predicted vs actual sales trends using Matplotlib/Seaborn.
7. **Deployment**
   - Export model (`.h5` file) and integrate into a **Streamlit app** for real-time forecasting.

---

---

## 🧮 Model Summary

```text
Model: "sequential"
_________________________________________________________________
 Layer (type)                Output Shape              Param #
=================================================================
 lstm (LSTM)                 (None, 50)                10400
 dropout (Dropout)           (None, 50)                0
 dense (Dense)               (None, 1)                 51
=================================================================

