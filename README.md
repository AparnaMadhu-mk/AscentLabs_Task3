# Used Car Price Prediction (India)

A regression project that predicts the price (`price_inr`) of used cars from 2,400 listings, using Python and scikit-learn.

## What I did
1. **Explored the data:** checked shape, data types and missing values, and plotted the price distribution (strongly right-skewed).
2. **Looked at what drives price:** scatterplots, boxplots and a correlation matrix.
3. **Prepared the data:** filled missing values in `owners`, `horsepower` and `mileage_kmpl` with the median, one-hot encoded `brand`, `fuel` and `transmission`, and dropped `car_id`, `model` and the target from the features.
4. **Trained two models:** Linear Regression and Random Forest (80/20 train/test split, `random_state=42`).
5. **Evaluated** them with MAE, RMSE and R², and plotted predicted vs actual prices.
6. **Checked feature importance** and predicted the price of a made-up car.

## Results (test set)

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Linear Regression | ₹181,833 | ₹328,265 | 0.824 |
| Random Forest | ₹99,299 | ₹187,708 | 0.942 |

The Random Forest's predictions are off by about ₹1 lakh on average and explain about 94% of the variation in price.

## Key findings
- Price is right-skewed: most cars cost ₹2-12 lakh, with a long tail of luxury cars.
- **Horsepower** is the most important feature (about 47% of the forest's importance), followed by engine size, year, brand and km driven.
- Luxury brands (Mercedes-Benz, BMW, Audi) have much higher median prices than the rest.
- The model is least accurate for expensive cars (above about ₹20 lakh), where there is little data.

## Limitations
- One train/test split, no cross-validation.
- Missing values were filled with the median, a simplification.
- Results reflect associations, not causes, and cover only the 12 brands in the data.
- Condition, accident history and location are not in the data.

## Files
- `notebook.ipynb`: the full analysis
- `used_cars.csv`: the dataset

## Tools
Python, pandas, seaborn, matplotlib, scikit-learn
