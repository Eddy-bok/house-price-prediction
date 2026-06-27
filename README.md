# Neural Network for House Price Prediction

## About

This project uses a neural network regression model to predict housing prices from structured property features. The goal is to demonstrate how deep learning can be applied to a tabular regression problem, including data preprocessing, feature scaling, model training, model evaluation, prediction visualization, and feature importance analysis.

The project focuses on predicting house prices using three input features: property size, location score, and number of bedrooms.

## Project Overview

House price prediction is a practical regression problem where machine learning models learn relationships between property characteristics and sale prices. In this project, a neural network is trained to estimate housing prices from structured input data.

The workflow includes:

* Loading and preparing housing data
* Splitting the dataset into training and testing sets
* Scaling input features and target values
* Building a neural network regression model
* Training the model over multiple epochs
* Evaluating model performance using loss and mean absolute error
* Visualizing predicted prices against true prices
* Using SHAP analysis to interpret feature importance

## Dataset

The dataset used in this project contains:

* **Rows:** 1,000
* **Input features:** 3
* **Target variable:** House price
* **Features used:** Size, location score, and number of bedrooms

The notebook currently uses a local CSV dataset for training. For repository reproducibility, the dataset should be placed in a future `data/` folder or clearly documented if it cannot be publicly shared.

## Model Architecture

The neural network is built using TensorFlow/Keras and includes:

* Input layer with 3 features
* First hidden layer with 64 neurons and ReLU activation
* Second hidden layer with 32 neurons and ReLU activation
* Output layer with 1 neuron for price prediction

The model is compiled using:

* **Optimizer:** Adam
* **Learning rate:** 0.01
* **Loss function:** Mean Squared Error
* **Evaluation metric:** Mean Absolute Error

## Model Performance

The model was trained for 50 epochs and evaluated on the test set.

| Metric    |  Value |
| --------- | -----: |
| Test Loss | 0.0422 |
| Test MAE  | 0.1699 |

Because the target variable was scaled during preprocessing, the reported loss and MAE are based on the normalized target scale.

## Prediction Visualization

![True vs Predicted Prices](images/true_vs_predicted_prices.png)

The scatter plot compares the model’s predicted prices against the true prices. The strong upward pattern shows that the model learned the general relationship between housing features and price values.

## Feature Importance

The project also uses SHAP analysis with a Random Forest model to estimate feature importance. The analysis suggests that property size has the strongest impact on predicted price, followed by location score and number of bedrooms.

This adds interpretability to the project by showing which input features contribute most strongly to the model’s predictions.

## Key Insights

* The neural network learned a strong relationship between the housing features and target price.
* Training and validation performance stayed relatively close, suggesting the model did not show major signs of overfitting.
* The test MAE indicates that the model generalized reasonably well to unseen data on the normalized target scale.
* Feature scaling was important because both the input features and target values were normalized before training.
* SHAP analysis helped identify which housing features had the largest influence on model predictions.

## Repository Structure

```text
house_price_prediction/
  images/
    true_vs_predicted_prices.png
  notebooks/
    house_price_prediction_nn.ipynb
  .gitignore
  README.md
```

## Notebook

The main project notebook is located at:

```text
notebooks/house_price_prediction_nn.ipynb
```

## Tools and Libraries

* Python
* Pandas
* NumPy
* TensorFlow / Keras
* Scikit-learn
* Matplotlib
* SHAP
* Random Forest Regressor
* Jupyter Notebook

## Portfolio Relevance

This project demonstrates applied machine learning and deep learning skills for regression modeling, including neural network design, preprocessing, evaluation, visualization, and model interpretability.

## Author

Edidiong Ibokete
[GitHub Profile](https://github.com/Eddy-bok)
