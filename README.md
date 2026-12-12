# VIDEO GAMES SALES : MACHINE LEARNING PROJECT 

# Project overview
i built two models :
1. **Regression** - predicting the exact Global_Sales of a game in millions 
2. **Classification** - predicting if a game will be a hit (sales > 1M or a flop)

# Data Cleaning
Fixed the misssing Year values by converting the N/A stringd to NAN and later dropped them 
Prevented data leakage by dropping these columns : rank, NA_Sales, EU_Sales since they directly reveal the target 
Engineered new features : Age (years since release), Is_Nintendo, Publisher_Count.

# Regression (predicting the exact sales)
Target - Global_Sales (loh-transformed to handle heavy right skew)
Baseline(Dummy Regression) - MAE OF 0.539M copies
Best Model(Hist Gradient Boosting) - MAE OF 0.462M copies
Result - the model successfully hit the baseline though the scatter plot shows it struggles to predict extreme outliers(80M+ sellers).

# Classification (predicting hit vs flop)
Target - Is_Hit if global sales > 1million, else 0 
Best Model - Random Forest Classifier... Accuracy of 86.93%