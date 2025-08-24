#  Lung Cancer Risk Prediction System

This project develops a *machine learning model* to predict the likelihood of lung cancer based on patient attributes and symptoms.  
The final chosen model is a *Decision Tree Classifier, optimized through **feature engineering* and *class imbalance handling, achieving **88% recall* for cancer detection.

---

##  Dataset Description

The dataset consists of *16 attributes* capturing demographic, behavioral, and medical symptom details.

### *Features*
- *Demographic & Behavioral:*
  - Gender, Age, Smoking, Yellow_fingers, Alcohol_consumption, Peer_pressure  
- *Medical History & Symptoms:*
  - Chronic_disease, Fatigue, Allergy, Wheezing, Coughing, Shortness_of_breath,  
    Swallowing_difficulty, Anxiety, Chest_pain  
- *Target Variable:*
  - Lung_cancer → {Yes / No}

*Problem:* The dataset is *imbalanced*, with more records in one class, leading to bias in predictions.

---

##  Data Preprocessing & Feature Engineering

1. *Feature Engineering:*
   - respiratory_symptoms → (Wheezing + Coughing + Shortness_of_breath)  
   - systematic_symptoms → (Chest_pain + Fatigue + Anxiety)  
   - smoking_related → (Smoking + Alcohol_consumption + Yellow_fingers)  

   ➝ Simplified correlated symptoms into composite scores for better learning.

2. *Handling Class Imbalance:*
   - Applied *SMOTE (Synthetic Minority Oversampling Technique)*  
   - Balanced dataset improves fairness in predictions.

---

##  Model Training

Best Model:
- *Algorithm:* Decision Tree Classifier (random_state=42)  
- *Evaluation:* Tested on original untouched dataset  

### *Performance*
- *Accuracy:* 85.48%  
- *Cancer Class (Positive) Results:*
  - *Precision:* 0.47  
  - *Recall:* *0.88*  
  - *F1-Score:* 0.61  

 *Key Strength:*  
The model correctly identifies *88% of actual cancer cases, making it clinically reliable as **recall is the most critical metric* in medical applications.

---

##  Conclusion

- The *Decision Tree Classifier* outperforms other models (like KNN) by prioritizing recall.  
- In a medical context, *catching more true cancer cases (high recall)* is far more important than avoiding false positives.  
- This makes the model a *valuable tool for lung cancer risk prediction*.

---

## Clone Repository

```bash
git clone https://github.com/Sooraj12Sreekumar/Lung-Cancer-Risk-Prediction-System.git
cd Lung Cancer Risk Prediction System
```

## Tools Used:

- Python (Pandas, Numpy, Scikit-learn, Imbalanced-learn, Matplotlib/Seaborn).
- Jupyter Notebook.
