# Bank Marketing Classifier Comparison

## What's This About?

For this assignment, I compared four different machine learning classifiers to see which one works best for predicting whether bank customers will sign up for a term deposit. The models I tested were:
- K-Nearest Neighbors (KNN)
- Logistic Regression
- Decision Trees
- Support Vector Machines (SVM)

The goal is to help the bank figure out which customers are most likely to subscribe, so they can focus their marketing efforts and save money on calls that probably won't convert.

## The Problem

Banks do a lot of telemarketing, but most calls don't result in a subscription. If we can predict which customers are more likely to say "yes" before calling them, the bank can:
- Save time and money by focusing on high-probability customers
- Improve their conversion rates
- Reduce annoying calls to people who probably won't be interested anyway

## The Data

I used the bank marketing dataset from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/bank+marketing). It's from a Portuguese bank and has data from marketing campaigns between May 2008 and November 2010.

Some quick stats:
- About 41,000 customer contacts
- 20 different features (age, job, education, etc.)
- The target is whether they subscribed (yes/no)
- **Important**: The data is pretty imbalanced - only about 11% said "yes", so I had to be careful about which metrics to use

## What I Did

### Data Prep
I started by cleaning up the data:
- Converted categorical variables (like job type, education) into numbers using one-hot encoding
- Kept "unknown" values as their own category (seemed better than just dropping them)
- Removed the "duration" feature because you don't know how long a call will last before you make it (that would be cheating!)
- Scaled the features since KNN and SVM need that

### The Models
I tested all four classifiers with their default settings first, then used grid search to tune the hyperparameters. For each model, I:
- Split the data 80/20 for training and testing
- Used 5-fold cross-validation to make sure the results were reliable
- Looked at multiple metrics (accuracy, precision, recall, F1-score, ROC-AUC)

### What I Found

**Model Performance:**
All the models did way better than just guessing "no" for everyone (which would get you ~88.7% accuracy). After tuning the hyperparameters, they all improved. The cross-validation scores helped me trust the results more.

**Features That Matter:**
The customer's demographics and financial info (job, education, marital status, loans, etc.) actually do predict whether they'll subscribe. Some patterns emerged - certain job types and education levels were more likely to convert.

**Model Comparison:**
- **Logistic Regression**: Fast, easy to understand, and pretty good performance
- **KNN**: Works okay but needs scaled data and can be slow
- **Decision Trees**: Really interpretable and can find complex patterns, but might overfit
- **SVM**: Powerful but takes forever to train

## Takeaways

The main thing is that we can actually predict this pretty well! The best model (you'll see which one in the notebook) can help the bank:
1. Focus their marketing on customers who are more likely to subscribe
2. Save money by not calling people who probably won't convert
3. Improve their overall campaign success rate

For next steps, I'd suggest:
- Trying ensemble methods like Random Forest or XGBoost (they usually work even better)
- Maybe handling the class imbalance more explicitly
- Adding more features from the dataset (there are economic indicators that might help)
- Building this into their actual CRM system so they can score customers in real-time

## Files

The main notebook is `prompt_III.ipynb` - that's where all the analysis lives. Check it out to see:
- Data exploration and cleaning
- Model comparisons
- Hyperparameter tuning with grid search
- Lots of visualizations
- Which model performed best

The data files are in the `data/` folder, and there's a PDF with more info about the dataset if you're interested.

## Tech Stack

I used:
- pandas for data wrangling
- scikit-learn for the models
- matplotlib and seaborn for plots
- numpy for the math stuff

## References

- Dataset: [UCI ML Repository - Bank Marketing](https://archive.ics.uci.edu/ml/datasets/bank+marketing)
- Paper: Moro, S., Cortez, P., & Rita, P. (2014). A Data-Driven Approach to Predict the Success of Bank Telemarketing. Decision Support Systems.

---

*This was done for Module 17 - Comparing Classifiers assignment*

