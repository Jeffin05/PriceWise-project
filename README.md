# PriceWise: House Price Prediction App

## Project Objective

The objective of this project is to explore the California Housing dataset and build a beginner-friendly machine learning model that predicts median house values. A Linear Regression model is trained and evaluated against a simple baseline that always predicts the average house value from the training data.

## Dataset Description

- **Dataset:** California Housing dataset
- **Source:** `sklearn.datasets.fetch_california_housing`
- **Number of records:** 20,640
- **Input features:** 8 numerical features
- **Target:** Median house value for a California district
- **Target units:** Hundreds of thousands of US dollars ($100,000)

The dataset includes median income, house age, average rooms, average bedrooms, population, average occupancy, latitude, and longitude. The target values are capped at approximately 5.0 (about $500,000), which is an important limitation.

## Technologies Used

- Python
- pandas — data loading and exploration
- NumPy — numerical calculations
- Matplotlib — data visualisation
- scikit-learn — dataset loading, train-test split, Linear Regression, and model evaluation
- Google Colab — notebook execution

## Method

1. Loaded the California Housing dataset and inspected it using `head()`, `describe()`, and the dataset description.
2. Plotted a histogram of house values and scatter plots comparing house values with median income and house age.
3. Split the data into training and test sets using `test_size=0.2` and `random_state=42`.
4. Created a baseline that predicts the mean house value from the training set for every test example.
5. Trained a Linear Regression model on the training data and evaluated it on the test data.
6. Compared the model with the baseline using MAE, and also calculated RMSE and R².

## Three Observations

1. Most district median house values are below the upper limit, but many values cluster near the dataset's cap of 5.0.
2. Higher median income generally corresponds to higher median house values.
3. House age shows a weaker visual relationship with house value than median income.

These observations describe associations in the data; they do not prove that one feature causes house prices to change. The dataset contains district-level census aggregates, not individual house sale records.

## Model Results

The notebook used 80% of the data for training (16,512 rows) and 20% for testing (4,128 rows).

| Metric | Result | Meaning |
|---|---:|---|
| Baseline MAE | 0.9061 | About $90,607 average absolute error |
| Linear Regression MAE | 0.5332 | About $53,320 average absolute error |
| RMSE | 0.7456 | Gives larger prediction errors more weight |
| R² | 0.5758 | The model explains about 57.58% of the variation in test-set house values |

**Baseline comparison:** The Linear Regression model beat the baseline. Its MAE was approximately 41.2% lower than the baseline MAE.

*Note:* House values are measured in $100,000 units. MAE is the average size of the prediction error, without considering whether the prediction is too high or too low. The dataset's upper price cap limits how well the model can represent more expensive districts.

## Conclusion

In this project, I explored the California Housing dataset, visualised relationships between features and house values, and trained my first Linear Regression model. The model achieved a test MAE of 0.5332 (approximately $53,320) and performed better than the simple average-price baseline. This completes the first stage of the PriceWise house price prediction project. Future work could explore additional models and techniques to improve prediction accuracy.

## How to Run

1. Open the `PriceWise_Week1.ipynb` notebook in Google Colab.
2. Run all cells from top to bottom.
3. The notebook downloads the dataset through scikit-learn and generates the charts and evaluation results.
