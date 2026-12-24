# Linear Regression From Scratch

A Python implementation of **Linear Regression built from scratch**, using gradient descent to learn model parameters. The project explores how learning rate and feature scaling affect training, then compares the custom implementation with Scikit-learn's Linear Regression model.

## Project Overview

The goal of this project is to understand the mechanics behind linear regression rather than relying only on a machine-learning library. The implementation trains a model by minimizing Mean Squared Error (MSE), tracks the cost during optimization, and evaluates its predictions against a Scikit-learn implementation.

## Key Features

- Linear Regression implemented from scratch.
- Gradient Descent optimization.
- Experiments with different learning rates: `0.001`, `0.01`, and `0.05`.
- Comparison of training with and without feature scaling.
- Model evaluation using MSE, MAE, and R² score.
- Comparison between the custom model and Scikit-learn.

## Technologies Used

- Python
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab / Jupyter Notebook

## Results and Visualizations

The following figures are from the project experiments. The image files are stored in the `results/` directory.

### 1. Cost Reduction Over Iterations

The cost decreases as the number of gradient-descent iterations increases. This indicates that the model is learning parameters that reduce the training error.

![Cost Reduction Over Iterations](results/cost_reduction_over_iterations.png)

### 2. Learning Rate Comparison

This graph compares three learning rates. A larger learning rate in this experiment reduces the cost more quickly, while the smaller learning rate converges more gradually. The learning rate must still be chosen carefully to avoid unstable updates.

![Learning Rate Comparison](results/learning_rate_comparison.png)

### 3. MSE and MAE Comparison

This chart compares the custom implementation with Scikit-learn using Mean Squared Error (MSE) and Mean Absolute Error (MAE). The results are very close, indicating that the from-scratch implementation produces performance similar to the library implementation on this experiment.

![MSE and MAE Comparison](results/mse_mae_comparison.png)

### 4. R² Score Comparison

The R² scores of the two models are also very close. The score shown in the notebook is approximately **0.576** for both models.

![R² Score Comparison](results/r2_score_comparison.png)

### 5. Feature Scaling vs. No Feature Scaling

Feature scaling substantially improves the optimization behaviour in this experiment. The scaled features allow gradient descent to reduce the error much more effectively than the unscaled features.

![Feature Scaling Comparison](results/feature_scaling_comparison.png)

## Model Evaluation

The notebook reports the following evaluation results (rounded from the displayed output):

| Metric | From-Scratch Model | Scikit-learn Model |
|---|---:|---:|
| MSE | 0.5558 | 0.5559 |
| MAE | 0.5327 | 0.5332 |
| R² Score | 0.5759 | 0.5758 |

Lower MSE and MAE values indicate smaller prediction errors. A higher R² score indicates that the model explains a larger proportion of the target variance.

## How to Run

1. Clone or download this repository.
2. Open the notebook `linear_regression_from_scratch.ipynb` in Google Colab or Jupyter Notebook.
3. Install the required libraries if they are not already available:

   ```bash
   pip install numpy matplotlib scikit-learn
   ```

4. Run the notebook cells from top to bottom.

> **Note:** Update the notebook filename above if your uploaded notebook uses a different name.

## What I Learned

- How linear regression estimates model parameters.
- How gradient descent updates parameters to minimize cost.
- How the learning rate affects convergence.
- Why feature scaling is important for gradient-descent-based models.
- How to evaluate regression models using MSE, MAE, and R².
- How a custom implementation can be checked against Scikit-learn.

## Conclusion

This project demonstrates the complete workflow of implementing and evaluating Linear Regression from scratch. The experiments show the effect of learning rate and feature scaling on gradient descent. The custom model's evaluation metrics are close to those of Scikit-learn, providing a useful validation of the implementation.

---

**Project:** Linear Regression From Scratch  
**Author:** Add your name here
