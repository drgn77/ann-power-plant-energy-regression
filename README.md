## Artificial Neural Network Regression – Power Plant Energy Output

This project implements an Artificial Neural Network (ANN) regression model to predict the electrical energy output of a Combined Cycle Power Plant based on environmental and operational features.

## Dataset

Source file: data/Folds5x2_pp.xlsx

Input features (X): all columns except the last one

Target (y): last column – electrical energy output

The dataset is split into training and test sets using an 80/20 split with random_state=42.

## Model Architecture

The ANN is built using TensorFlow/Keras with the following structure:

Input layer: implicit, based on the number of features

Hidden layer 1: Dense, 6 units, ReLU activation

Hidden layer 2: Dense, 6 units, ReLU activation

Output layer: Dense, 1 unit (linear activation for regression)

The model is compiled with:

Optimizer: adam

Loss: mse (mean squared error)

Metrics: mae, mse

## Training

The model is trained on the training set with:

batch_size=32

epochs=100

Training is performed directly on the raw input features.

## Evaluation

After training, the model is evaluated on the test set using:

Mean Absolute Error (MAE)

Mean Squared Error (MSE)

Root Mean Squared Error (RMSE)

Coefficient of determination (R²)

Additionally, predictions for the test set are printed side by side with the true target values for inspection.