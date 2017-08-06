# Linear Regression (OLS Method)

# Ridge Regression
Ridge regression uses the same least-squares criterion, but with one difference. During the training phase, it adds a penalty for feature weights. The large weights means mathematically that the sum of their squared values is large. The addition of the penalty term is called _regularization_. It's a way to avoid over-fitting and **improve the likely generalization** of the model. The effect of this restriction from regularisation, is to **reduce the complexity** of the final estimated model.

RSS<sub>RIDGE</sub>(w,b) = 

\sum_{i=1}^{10} t_i


The amount of regularization is controlled by the alpha parameter

# Lasso Regression
