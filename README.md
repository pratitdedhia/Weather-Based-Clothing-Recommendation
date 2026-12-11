# 🌦️ Weather-Based Clothing Recommendation System

A machine learning project that recommends clothing (top wear) based on weather conditions and user context. Built for the course **Principles of Artificial Intelligence** at SVKM's NMIMS, Mukesh Patel School of Technology Management & Engineering.

**Authors:** Pratit Dedhia (A075) and Gaurangi Maheshwari (A077)
**Faculty:** Dr. Saurav Verma, Department of Information Technology

---

## 📌 Problem Statement

Most fashion recommendation platforms suggest clothes based on style, popularity and purchase history, but they ignore the weather. This project explores a context-aware approach: given the weather, the activity and basic user information, which type of top wear should be recommended?

## 🗂️ Repository Contents

| File | Description |
|------|-------------|
| `weather_clothing_recommendation_code.ipynb` | Full Jupyter notebook export with code, outputs and results |
| `Images/` | Charts and diagrams used in this README |
| `README.md` | Project overview |
| `Datasets/` | Dataset files used in this README |


> 💡 Open the `.html` file in your browser to view the complete notebook with all outputs.

## 🔄 Methodology

![Methodology](images/1_methodology.png)

1. **Preprocessing:** load datasets, standardise column names, remove duplicates, handle missing values (mean for numerical, mode for categorical), Min-Max normalisation of weather features
2. **Modeling:** encode categorical variables, split the data 80:20 and train three classifiers
3. **Result:** generate top-wear predictions along with a confidence score
4. **Validation:** evaluate with accuracy, precision, recall, F1-score and confusion matrices

## 📊 Datasets Used

The notebook loads the following datasets:

- Top 100 cities weather data (`top100cities_weather_data.csv`)
- Seasonal fashion dataset, multi-label (`season fashion dataset - multilabel.csv`)
- Shopping behaviour dataset (`shopping_behavior_updated.csv`)
- Transaction dataset (`Transaction.csv`)
- Myntra fashion product catalogue (`myntra_products_catalog.csv`)

The classification models are trained on the **seasonal fashion dataset**.

**Model input features:** gender, weather condition, temperature, humidity, location, activity, duration
**Target:** top wear category (`atasan`)

> ⚠️ Datasets are not included in this repo. Please download them from their original sources (add links here before publishing): `[add Kaggle / source links]`

## 🤖 Models Compared

- Decision Tree
- Random Forest (100 estimators)
- K-Nearest Neighbours

All models use an 80:20 train-test split with `random_state=42`.

## 📈 Results

| Algorithm | Accuracy | Precision | Recall | F1-Score |
|-----------|----------|-----------|--------|----------|
| Decision Tree | 0.665 | 0.718 | 0.665 | 0.687 |
| **Random Forest** | **0.745** | **0.745** | **0.745** | **0.744** |
| K-Nearest Neighbours | 0.440 | 0.437 | 0.440 | 0.437 |

**Random Forest performed best (74.5% accuracy).** KNN struggled, likely because the features mix encoded categorical and numerical values, which suits distance-based methods poorly.

### Accuracy Comparison
![Accuracy Comparison](images/2_accuracy_comparison.png)

### Confusion Matrix (Random Forest)
![Confusion Matrix](images/3_confusion_matrix.png)

### Metrics Table
![Model Comparison](images/4_model_comparison_table.png)

## ⚠️ Limitations

- The current version predicts **top wear only**, not a complete outfit
- The model is trained on a single dataset with a limited number of samples
- Categorical features (location, activity, weather condition) are label-encoded
- This is an academic prototype and has not been tested on real users

## 🚀 Future Work

- Multi-label prediction for complete outfits (top, bottom, outerwear, footwear)
- Use the Myntra catalogue and transaction data for item-level, popularity-based ranking
- Hyperparameter tuning and cross-validation
- Live weather API integration
- A simple web app (Streamlit or Gradio) for real-time recommendations

## 🛠️ Tech Stack

Python · pandas · NumPy · scikit-learn · Matplotlib · Jupyter Notebook

## 🙏 Acknowledgements

Thanks to Dr. Saurav Verma for guidance throughout the course, and to the creators of the public datasets used in this project.
