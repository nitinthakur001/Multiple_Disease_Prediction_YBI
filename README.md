# Multiple Disease Prediction - YBI Internship Project

This machine learning project predicts multiple diseases based on symptoms using classification techniques. It was developed as part of the YBI Foundation Internship program.

## 🎯 Objective
- Use a structured symptom dataset to predict diseases.
- Train a Random Forest model for multi-class classification.
- Evaluate model performance using precision, recall, and F1-score.

## 📊 Dataset
- 📁 Source: [YBI GitHub Dataset](https://github.com/ybifoundation/Dataset/raw/main/MultipleDiseasePrediction.csv)
- 💡 133 symptom features, 1 target (`prognosis`)
- 🎓 Multi-class classification problem

## 🛠️ Tools & Technologies
- Python (Pandas, Scikit-learn)
- Google Colab
- Jupyter Notebook

## 🔍 Workflow Summary
1. Load and explore symptom-based dataset
2. Define features (`X`) and target (`y`)
3. Train-test split using sklearn
4. Train Random Forest Classifier
5. Evaluate using `classification_report`

## ✅ Evaluation Report
- Precision, Recall, F1-Score for multiple disease classes
- Balanced prediction performance across common diagnoses

## 🚀 Future Enhancements
- Add symptom importance visualizations using feature importance
- Try models like XGBoost or SVM
- Integrate as a chatbot for medical triage simulation

## 🔗 License
MIT License
