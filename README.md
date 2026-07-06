#  Video Game Sales Predictor

A beginner machine learning project that predicts global video game sales using Platform and Genre, built with pandas and scikit-learn.

## Setup

```bash
pip install pandas scikit-learn
```

Download `vgsales.csv` from [Kaggle](https://www.kaggle.com/datasets/gregorut/videogamesales) and place it in the same folder, then run:

```bash
python main.py
```

## What It Does

Trains a linear regression model on 16,000+ games to predict Global Sales (in millions of copies) from two features: Platform and Genre. Prints the Mean Absolute Error and model coefficients.

## What I Learned

- Loading and filtering CSV data with pandas
- Encoding categorical text columns into numbers for machine learning so that the model can undestand
- Splitting data into training and test sets with scikit-learn library
- Training a linear regression model to find the best fit through the data given

## License

MIT
