# Anomaly Detection in Credit Card Transactions

## 🎯 Project Goal
This project uses **unsupervised learning techniques** to identify potential fraudulent credit card transactions without relying on labeled data. The main goal is to detect rare anomalies that may indicate fraud.

## 📦 Dataset
**Credit Card Fraud Detection** – [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)  

- 284,807 transactions  
- Features: PCA components V1–V28 + Amount + Time  
- Class column: 0 = Normal, 1 = Fraud (used only for evaluation, hidden during unsupervised training)  

## 🛠 Project Steps

1. **Data Exploration**
   - Checked distributions of `Amount` and `Time`  
   - Evaluated dataset imbalance and basic patterns  

2. **Preprocessing**
   - Scaled numerical values using `MinMaxScaler`  
   - Visualized data using PCA 

3. **Unsupervised Techniques**
   - Applied **Isolation Forest** and **One-Class SVM**  
   - Compared performance in detecting anomalies  

4. **Evaluation**
   - Revealed hidden labels for evaluation  
   - Computed precision, recall, F1-score  
   - Generated confusion matrices for both models  

5. **Insights**
   - **Types of transactions flagged:** Most flagged anomalies correspond to actual frauds, but some normal transactions were also flagged. Isolation Forest detected more true frauds compared to One-Class SVM.  
   - **Patterns in detected anomalies:**  
     - High or unusual transaction amounts  
     - Transactions at irregular times  
     - Anomalies appear at the edges of PCA feature distributions  

## 📈 Results

| Model | True Positives | Total Anomalies Predicted |
|-------|----------------|--------------------------|
| Isolation Forest | 101 | 285 |
| One-Class SVM    | 46  | 395 |

- **Isolation Forest:** Precision 0.3544, Recall 0.2053, F1-score 0.2600 for fraud class  
- **One-Class SVM:** Precision 0.1165, Recall 0.0935, F1-score 0.1037 for fraud class  

> Note: Accuracy is misleading due to extreme class imbalance; focus on metrics for fraud detection.


You can install all dependencies via:

```bash
pip install -r requirements.txt
```
📝 Conclusion
This project demonstrates how unsupervised models like Isolation Forest and One-Class SVM can detect rare fraudulent transactions in highly imbalanced datasets. Insights and visualizations highlight deviations in transaction patterns that can be used for fraud monitoring in real-world applications.
