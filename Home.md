# Machine Learning

* Field of study that gives computers the ability to learn without being explicitly programmed.
* A computer program is said to learn from experience E with respect to some task T and some performance measure P, if its performance on T, as measured by P, improves with experience E.



There are several types of ML algorithms but most common are:
1. Supervised learning
2. Unsupervised learning

Others: Semi-supervised learning, Reinforcement learning, recommender systems.

![supervised_unsupervised](https://github.com/School-of-AI/machine-learning/blob/master/wiki/images/home/supervised_unsupervised.png)
![machine_learning_category](https://github.com/School-of-AI/machine-learning/blob/master/wiki/images/home/machine_learning_category.png)

***

### Supervised Learning
Supervised learning is where you have input variables (x) and an output variable (Y) and you use an algorithm to learn the mapping function from the input to the output.

       Y = f(X)

The goal is to approximate the mapping function so well that when you have new input data (x) that you can predict the output variables (Y) for that data.

It is called supervised learning because the process of an algorithm learning from the training dataset can be thought of as a teacher supervising the learning process. We know the correct answers, the algorithm iteratively makes predictions on the training data and is corrected by the teacher. Learning stops when the algorithm achieves an acceptable level of performance.

Supervised learning problems can be further grouped into regression and classification problems.

* **Classification**: A classification problem is when the output variable is a category, such as “red” or “blue” or “disease” and “no disease”.

![linear_classification](https://github.com/School-of-AI/machine-learning/blob/master/wiki/images/home/machine-learning-linear-classification.jpg)
* **Regression**: A regression problem is when the output variable is a real value, such as “dollars” or “weight”.
![supervised_linear_regression.png](https://github.com/School-of-AI/machine-learning/blob/master/wiki/images/home/supervised_linear_regression.png)

Some common types of problems built on top of classification and regression include recommendation and time series prediction respectively.

Some popular examples of supervised machine learning algorithms are:

* Linear regression for regression problems.
* Random forest for classification and regression problems.
* Support vector machines for classification problems.


***

### Unsupervised Learning
