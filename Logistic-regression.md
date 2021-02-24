In general, linear regressions are not appropriate in qualitative situations. Why not? Let's take a example of three types of disease, cancer, diabetes and obesity. Using linear regression model, it would rank or order the predictors, which is not the case when one wants to know the probability that a person will fall into one of the three diseases.

Logistic regression is usually applied to classification models, i.e, yes or no, 0 or 1. It comes in handy if one wants to predict a binary outcome from a set of continuous and/or categorical predictor variables. Also, the logistic regression doesn't result in a direct response value, for example, a beta, but the probability that the dependent variable belongs to a category 0 or 1. Thus, for example, a credit company wants to know the probability of a potential client to default, which probability can be given as:

Pr(default = Yes|balance) 

We must model p(X) using a function that gives outputs between 0 and 1 for all values of X. Many functions meet this description. In logistic regression, we use the logistic function:

p(X) = eβ0+β1X /(1 + eβ0+β1X) (L.R 1)

, which can be transformed to:

p(X)/1 − p(X) = eβ0+β1X (L.R 2)

By taking the logarithm of both sides of, we arrive at:

log (p(X) / 1 − p(X)) = β0 + β1X (L.R 3)

However, because the relationship between p(X) and X in (L.R 3) is not a straight line, β1 does not correspond to the change in p(X) associated with a one-unit increase in X, as is the interpretation in a linear regression model.

If β1 is positive then increasing X will be associated with increasing p(X), and if β1 is negative then increasing X will be associated with decreasing p(X). The logistic function will always produce an S-shaped curve.

Just reminding that, the linear regression function is given as:

f(x) = a + beta*X (L.R 2)

In order to  fit the function L.R 1 , maximum likelihood is the methodology behind. That is, the estimates βˆ0 and βˆ1 are chosen to maximize this likelihood function.

Estimating the regression coefficients

The coefficients β0 and β1 in (L.R 1) are unknown, and must be estimated based on the available training data

The glm function internally encodes categorical variables into n - 1 distinct levels.
Estimate represents the regression coefficients value. Here, the regression coefficients explain the change in log(odds) of the response variable for one unit change in the predictor variable.
Std. Error represents the standard error associated with the regression coefficients.
z value is analogous to t-statistics in multiple regression output. z value > 2 implies the corresponding variable is significant.
p value determines the probability of significance of predictor variables. With 95% confidence level, a variable having p < 0.05 is considered an important predictor. The same can be inferred by observing stars against p value.

ROC stands for Receiver Operating Characteristics, and it is used to evaluate the prediction accuracy of a classifier model. ROC curve is a metric describing the trade-off between the sensitivity (true positive rate, TPR) and specificity (false positive rate, FPR) of a prediction in all probability cutoffs (thresholds)