# Financial Risk and Fraud Detection

## Summary
Random Forest trained on earlier transactions, tested on later ones.
Test precision 62.1%, recall 36.6%, average precision 0.427.

## Limitations
- The data is simulated, so real-world results may differ.
- The model uses only amount, transaction type and hour.
- It missed 1,681 of 2,652 test frauds.
- The fraud rate changes over time (0.18% train, 2.13% test).
- Balance columns were excluded because they can reveal fraud.
- Earlier experiments had already used data from the test period.

## Recommended risk controls
- A person reviews alerts before any action.
- Use other checks alongside the model.
- Monitor precision and recall, and retrain when they fall.




## Dataset
PaySim synthetic financial transactions, available on Kaggle.
The dataset is not included because of its size.

## How to run
1. Download the dataset.
2. Change file_path in the notebook to your CSV location.
3. Install pandas, numpy, scikit-learn, matplotlib and shap.
4. Run all cells.

## Dashboard
![Overview](overview.png)
![Model Performance](model_performance.png)
