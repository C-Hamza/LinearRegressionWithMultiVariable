

```
machine-learning
linear-regression
multivariate-regression
gradient-descent
numpy
pandas
feature-scaling
admission-prediction
ml-from-scratch
data-science
```

---

## 📐 Mathematical Formulation (Equations Section)

### Hypothesis Function

[
h_\theta(X) = X\theta
]

Where:

* ( X ) is the feature matrix with an intercept term
* ( \theta ) is the parameter vector

---

### Cost Function

Mean Squared Error (MSE):

[
J(\theta) = \frac{1}{2m} \sum_{i=1}^{m} (h_\theta(x^{(i)}) - y^{(i)})^2
]

---

### Gradient Descent Update Rule

[
\theta := \theta - \alpha \frac{1}{m} X^T (X\theta - y)
]

Where:

* ( \alpha ) is the learning rate
* ( m ) is the number of training examples

---

### Feature Scaling (Min-Max Normalization)

[
x_{norm} = \frac{x - x_{min}}{x_{max} - x_{min}}
]

This ensures all features contribute equally during optimization.

---

## 📊 Results & Evaluation

* The model successfully **learns relationships between academic factors and admission probability**
* Feature scaling significantly **improves convergence speed**
* Training and validation costs decrease smoothly, indicating:

  * No major overfitting
  * Stable gradient descent behavior

### Observations

* **CGPA and GRE** have strong influence on admission probability
* Research experience positively impacts predictions
* Model generalizes well on unseen validation data

---

## 🧾 Conclusion

This project demonstrates a **complete, from-scratch implementation of Multivariate Linear Regression**, emphasizing:

* Mathematical understanding over black-box usage
* Efficient vectorized computations
* Practical ML workflow (preprocessing → training → validation)

It serves as a strong foundation for:

* Advanced regression models
* Neural networks
* Optimization-based learning algorithms




