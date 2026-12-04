# Track 5: Classification

How the FA516 course sorts molecules into kinds instead of predicting a number: active or
inactive, toxic or safe, permeable or not. A label made from a measured endpoint with a
threshold, four classifiers that learn it in different ways, and the measures that show
whether a classifier has found anything at all.

This is where scikit-learn takes over the splitting, scaling and fitting that track 4 did
by hand.

Assumes tracks 1 to 4.

## Topics

- **k-NN & decision trees**: from predicting numbers to predicting classes, classifying by the nearest neighbours, decision trees, judging a classifier, working with imbalanced classes (optional)
- **SVM & random forests**: support vector machines, random forests, comparing classifiers on the same data, probabilities, thresholds & decisions (optional)

## The Two Classes

| Class | Covers |
|---|---|
| [1](class/class-exercise-5.1.ipynb) | From a measured potency to an active/inactive label, k-nearest neighbours and decision trees with [scikit-learn](https://scikit-learn.org/), and judging a classifier with the confusion matrix, precision and recall |
| [2](class/class-exercise-5.2.ipynb) | Support vector machines and random forests, and comparing classifiers on one split with ROC curves |

## Material
Video lectures for [FA516 Track 5: Classification](https://www.youtube.com/playlist?list=PLX0yIHAbdGi4) are available online.

For each video there is a short exercise in `prepare/`.

For each 2 h class there is a worksheet in `class/`.
