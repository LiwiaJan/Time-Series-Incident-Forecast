# Incident Prediction using Sliding-Window Features

This notebook implements a **time-series incident prediction model** using a sliding-window approach. The goal is to predict whether an incident will occur within the next H steps based on the previous W steps of one or more metrics.

## Models Evaluated
- Logistic Regression (baseline)  
- Random Forest (best performer)  
- XGBoost  

## Key Results
- Tree-based models outperform Logistic Regression 
- **Best configuration:** Random Forest with **W = 50** and **H = 10**   
- The model focuses on **data instability** (Std, Max Change) rather than average values for predicting incidents  
- **F1-score optimization** shows threshold tuning improves balance between detecting incidents and minimizing false alarms

## Conclusion
Random Forest with a 50-step input window and 10-step prediction horizon provides the most reliable predictions. Feature importance highlights that sudden changes in metrics are stronger indicators of incidents than mean values.  
An F1-score of around 0.5 indicates a moderate balance between precision and recall, meaning the model is able to detect a portion of incidents but still produces either missed events or false alarms.

## Visualizations

### Feature Importance
![Feature Importance](images/feature_importance.png)

### Threshold Analysis
![Threshold Analysis](images/thresholds.png)


