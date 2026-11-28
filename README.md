# Network Attack Detection using Machine Learning

A machine learning project that classifies network traffic as **benign** or **attack** by comparing six classification models.

## Dataset

- 20 CSV files combined into one dataset: **685,671 rows × 94 columns**
- Target column: `label1` (benign: 400,672, attack: 284,999)
- Source: *add the dataset name and download link here*

> The dataset is not included in this repository because of its size. Download it and place the CSV files in a folder named `finalDataset/` next to the notebook.

## Methodology

1. **Data loading:** combined all CSV files into a single DataFrame
2. **Class balancing:** random under-sampling, giving 284,999 samples per class
3. **Preprocessing:** dropped non-numeric columns and label-encoded the target
4. **Feature selection:** kept features with absolute correlation above 0.3 with the label, leaving 10 features (header length, MSS, port count, protocol count and time-delta features)
5. **Train/test split:** 70% training (398,998 samples), 30% testing (171,000 samples)
6. **Scaling:** StandardScaler
7. **Models compared:** Logistic Regression, SVM (linear), KNN (k=10), Random Forest, Naive Bayes, Decision Tree
8. **Evaluation:** cross-validation, confusion matrices, accuracy, precision, recall, F1-score and ROC curves

## Results (test set)

| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| Random Forest | 0.880 | 0.823 | 0.968 | 0.890 |
| KNN | 0.874 | 0.833 | 0.936 | 0.882 |
| Logistic Regression | 0.869 | 0.816 | 0.953 | 0.879 |
| SVM | 0.851 | 0.806 | 0.924 | 0.861 |
| Naive Bayes | 0.833 | 0.753 | 0.991 | 0.856 |
| Decision Tree | 0.687 | 0.767 | 0.539 | 0.633 |

**Best model:** Random Forest, with the highest accuracy and F1-score.

## Project Structure

```
├── attack_detection.ipynb   # Complete code and outputs
├── requirements.txt         # Python dependencies
└── README.md
```

## How to Run

1. Clone the repository
   ```
   git clone https://github.com/thakarpriyanka8-cpu/network-attack-detection-ml.git
   cd network-attack-detection-ml
   ```
2. Install the dependencies
   ```
   pip install -r requirements.txt
   ```
3. Place the dataset CSV files in a folder named `finalDataset/`
4. Open and run the notebook
   ```
   jupyter notebook attack_detection.ipynb
   ```

## Technologies Used

Python, Pandas, NumPy, Scikit-learn, Imbalanced-learn, Matplotlib, Seaborn

