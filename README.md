# Online Ad Click Prediction

A beginner machine learning project that tries to predict whether a user clicks an online ad, plus an Excel dashboard summarising the data.

## Dataset
- File: `adsclicking.csv` (source: **add the website or author here**)
- 2,000 users, 9 columns: Age, Gender, Income, Location, Device, Interest_Category, Time_Spent_on_Site, Number_of_Pages_Viewed, Click
- Target: `Click` (1 = clicked, 0 = did not click). 994 clicks, a 49.7% click rate, so the classes are almost perfectly balanced.

## Method
1. Checked for missing values (none) and dropped the unnamed index column.
2. Explored the data with histograms, box plots and a correlation heatmap.
3. One-hot encoded the categorical columns and scaled the features.
4. Split the data 80/20 (1,600 train, 400 test) and trained four models: Logistic Regression, Decision Tree, Random Forest, and Random Forest tuned with GridSearchCV (5-fold).

## Results (400 test rows)
| Model | Accuracy |
|---|---|
| Logistic Regression | 46.3% |
| Decision Tree | 47.0% |
| Random Forest | 50.0% |
| Random Forest (tuned) | 49.8% |

## What I found
- Every model scores about 50%, which is the same as guessing, because half of the users clicked.
- No feature has a meaningful relationship with `Click` (the strongest correlation is about 0.03).
- This suggests the dataset contains no real signal for predicting clicks, so a better model would not fix it. It may be randomly generated sample data.
- The most useful lesson was checking a baseline first and reporting an honest result instead of a flattering one.

## Excel dashboard
![Excel dashboard](excel-dashboard.jpg)

Shows total users (2,000), total clicks (994), click rate (49.7%) and clicks by location, device, age group and gender.

## Next steps
- Try a dataset with real click-through data (for example, a public ad CTR dataset).
- Add precision, recall and ROC-AUC once a model beats the baseline.

## How to run
```
pip install -r requirements.txt
jupyter notebook online_ad_click_prediction.ipynb
```

Built with Python, Pandas, Scikit-learn, Seaborn and Excel.
