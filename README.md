# Liver Disease Prediction

A machine learning project that predicts liver disease from eight blood test values. It covers data analysis, training and comparing six classifiers, and a Streamlit web app for real-time prediction.

## Live Demo

Try the deployed app: **https://liver-disease-app-hkfwtzwftrpsdgczbvp7ix.streamlit.app/**

## Dataset

[Indian Liver Patient dataset on Kaggle](https://www.kaggle.com/datasets/abhi8923shriv/liver-disease-patient-dataset/data) (about 30,000 records). The target column is `Result`; the app treats 1 as liver disease and 0 as healthy.

Input features: Total Bilirubin, Direct Bilirubin, Alkaline Phosphotase, SGPT, SGOT, Total Proteins, Albumin, A/G Ratio.

## Models and Results

Logistic Regression, Decision Tree, Random Forest, KNN, Naive Bayes and SVM were trained and compared on the test set. Random Forest performed best and is the model used in the app.

| Model | Accuracy | Precision | Recall | F1 | ROC AUC |
|---|---|---|---|---|---|
| Random Forest | 0.997 | 0.996 | 0.999 | 0.998 | 0.999 |
| KNN | 0.990 | 0.993 | 0.993 | 0.993 | 0.994 |
| Decision Tree | 0.988 | 0.991 | 0.992 | 0.991 | 0.985 |
| SVM | 0.737 | 0.740 | 0.972 | 0.841 | 0.810 |
| logistic regression | 0.722 | 0.739 | 0.942 | 0.829 | 0.767 |
| Naive Bayes | 0.573 | 0.964 | 0.417 | 0.582 | 0.689 |

Detailed classification reports are in `results/`.

## Project Structure

```
app.py             Streamlit app
requirements.txt   Python dependencies
models/            best_model.joblib (Random Forest)
data/              Liver.csv and the train/test splits
notebooks/         EDA and one notebook per model, plus model comparison
results/           Metrics and classification reports (CSV)
docs/              Presentation (.pptx) and exported notebook (.html)
```

## Run Locally

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

The app opens at http://localhost:8501.

## Try It

Healthy example: Total Bilirubin 0.8, Direct Bilirubin 0.2, Alkaline Phosphotase 180, SGPT 25, SGOT 22, Total Proteins 7.0, Albumin 4.5, A/G Ratio 1.4.

Patient example: Total Bilirubin 7.5, Direct Bilirubin 3.8, Alkaline Phosphotase 420, SGPT 180, SGOT 165, Total Proteins 5.4, Albumin 2.6, A/G Ratio 0.6.

## Disclaimer

For educational purposes only. This is not a medical diagnosis; always consult a doctor.
