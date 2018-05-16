# Machine Learning

* Field of study that gives computers the ability to learn without being explicitly programmed.
* A computer program is said to learn from experience E with respect to some task T and some performance measure P, if its performance on T, as measured by P, improves with experience E.



There are several types of ML algorithms but most common are:
1. Supervised learning
2. Unsupervised learning

Others: Semi-supervised learning, Reinforcement learning, recommender systems.

![supervised_unsupervised](https://github.com/School-of-AI/machine-learning/blob/master/wiki/images/home/supervised_unsupervised.png)
![machine_learning_algorithms](https://github.com/School-of-AI/machine-learning/blob/master/wiki/images/home/machine-learning-algorithms.jpg)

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

Unsupervised learning is where you only have input data (X) and no corresponding output variables.

The goal for unsupervised learning is to model the underlying structure or distribution in the data in order to learn more about the data.

These are called unsupervised learning because unlike supervised learning above there is no correct answers and there is no teacher. Algorithms are left to their own devises to discover and present the interesting structure in the data.

Unsupervised learning problems can be further grouped into clustering and association problems.

* **Clustering**: A clustering problem is where you want to discover the inherent groupings in the data, such as grouping customers by purchasing behavior.

![unsupervised-clustering](https://github.com/School-of-AI/machine-learning/blob/master/wiki/images/home/unsupervised-clustering.png)
* **Association**:  An association rule learning problem is where you want to discover rules that describe large portions of your data, such as people that buy X also tend to buy Y.

Some popular examples of unsupervised learning algorithms are:

* k-means for clustering problems.
* Apriori algorithm for association rule learning problems.