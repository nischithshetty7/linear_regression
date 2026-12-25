# Linear Regression From Scratch

Hi! This is a project where I built a Linear Regression model from scratch using Python. I wanted to understand what happens behind the scenes when a model learns from data, so I implemented the main steps myself and then compared my results with Scikit-learn.

## What this project does

The notebook trains a linear regression model using gradient descent. It also explores how different learning rates affect training, why feature scaling matters, and how the model performs compared with Scikit-learn's implementation.

## Tools and libraries

- Python
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Experiments and results

I ran a few experiments and saved the graphs below.

### 1. Cost reduction during training

This graph shows the Mean Squared Error (MSE) going down as the model runs through more iterations. In other words, gradient descent is gradually finding model parameters that fit the training data better.

![Cost Reduction Over Iterations](results/cost_reduction_over_iterations.jpg)

### 2. Comparing learning rates

I tested three learning rates: `0.001`, `0.01`, and `0.05`. In this run, the larger learning rates brought the cost down faster. Choosing a learning rate is important: if it is too small, training can be slow; if it is too large, training can become unstable.

![Learning Rate Comparison](results/learning_rate_comparison.jpg)

### 3. Feature scaling

I also compared training with and without feature scaling. The graph shows that scaling made a big difference in this experiment: the error dropped much more effectively when the features were scaled.

![Feature Scaling Comparison](results/feature_scaling_comparison.jpg)

### 4. Comparing MSE and MAE

Next, I compared the model I wrote with Scikit-learn using two common regression metrics:

- **MSE (Mean Squared Error):** gives more weight to larger prediction errors.
- **MAE (Mean Absolute Error):** measures the average absolute prediction error.

The values are very close for the two models.

![MSE and MAE Comparison](results/mse_mae_comparison.jpg)

### 5. Comparing R² scores

The R² scores are also very similar. Both are around `0.576` in this experiment. R² describes how much of the variation in the target values is explained by the model.

![R2 Score Comparison](results/r2_score_comparison.jpg)

## Model comparison

The following values are rounded from the notebook output:

| Metric | My model (from scratch) | Scikit-learn |
|---|---:|---:|
| MSE | 0.5558 | 0.5559 |
| MAE | 0.5327 | 0.5332 |
| R² score | 0.5759 | 0.5758 |

The results are close, which is a useful check that my implementation is behaving similarly to the Scikit-learn model on this dataset.

## How to run the notebook

1. Download or clone this repository.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. If needed, install the libraries:

   ```bash
   pip install numpy matplotlib scikit-learn
   ```

4. Run the notebook cells from top to bottom.

> If your notebook has a different filename, open that file instead.

## What I learned

Working on this project helped me understand:

- How linear regression makes predictions.
- How gradient descent updates the model parameters.
- How the learning rate changes the training process.
- Why feature scaling can make optimization work better.
- How to evaluate a regression model with MSE, MAE, and R².
- How to compare a model I built myself with a trusted library implementation.

## Final thoughts

Building linear regression from scratch was a good way to learn the ideas behind the algorithm instead of treating it as a black box. The experiments also showed me how much the learning rate and feature scaling can affect training. Comparing the results with Scikit-learn gave me a helpful way to check my work.

Thanks for checking out my project!

---

**Author:** Add your name here
