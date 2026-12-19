# 🍽️ mmEat – Eating Gesture Recognition

## 📌 Overview
**mmEat** detects **eating gestures** from sensor time-series data. Automatically recognising when someone eats is useful for diet monitoring and health applications.
The project covers the full pipeline: data loading, in-depth exploratory analysis of the signals, then classification with **classical machine learning** and a **CNN**.

## ✨ What's inside
- 📥 Data loading and preprocessing of raw sensor recordings
- 🔍 Exploratory data analysis: time-series visualisation, peak counting, signal statistics
- 🤖 Classical ML models (scikit-learn)
- 🧠 Convolutional Neural Network (CNN) for gesture classification
- 📊 Generated figures and results in `outputs/`

## 🛠️ Tech stack
Python · NumPy · pandas · Matplotlib · scikit-learn · Deep Learning (CNN)

## 📁 Project structure
```
├── data/raw/                       # raw sensor data
├── src/
│   ├── data_loader.py              # load & preprocess data
│   ├── EDA.py, eda2-4.py           # exploratory analysis
│   ├── eda_time_series.py          # time-series visualisation
│   ├── eda_timeS_peak_count.py     # peak detection / counting
│   ├── machine_learning_models.py  # classical ML models
│   └── cnn_model.py                # CNN model
└── outputs/                        # figures & results
```

## ▶️ How to run
```bash
git clone https://github.com/mayssam694/Eating-Gesture-Recognition.git
cd Eating-Gesture-Recognition
pip install numpy pandas matplotlib scikit-learn

python src/EDA.py                      # exploration
python src/machine_learning_models.py  # classical ML
python src/cnn_model.py                # CNN
```

## 📊 Results
<!-- Add the accuracy / F1 of each model and 1 figure from outputs/ -->
_Results table coming soon._

## 👩‍💻 Author
**Mayssam Mabrouki** – ICT Engineer, SUP'COM · [LinkedIn](https://www.linkedin.com/in/mayssam-mabrouki)
