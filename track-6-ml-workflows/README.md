# Track 6: ML Workflows

How the FA516 course turns a model into a result someone can trust: a score reported with
its spread from cross-validation, a split that tests on new chemistry rather than on close
analogues, every preprocessing step fitted inside the folds, and a notebook that runs again
from the top on someone else's machine.

This is the track the exam project notebook is written against.

Assumes tracks 1 to 5.

## Topics

- **Cross-validation & honest splitting**: why one split is not enough, splitting chemical data honestly
- **Pipelines & reproducible workflows**: pipelines and doing every step in the right order, making a notebook that runs again, structuring a project notebook, choosing which descriptors to keep (optional)

## The Two Classes

| Class | Covers |
|---|---|
| [1](class/class-exercise-6.1.ipynb) | Cross-validation with [scikit-learn](https://scikit-learn.org/), data leakage, and holding out whole compound series to score a model on new scaffolds |
| [2](class/class-exercise-6.2.ipynb) | Pipelines, choosing hyperparameters with a grid search, and a notebook anyone can run again |

## Material
Video lectures for [FA516 Track 6: ML Workflows](https://www.youtube.com/playlist?list=PLWzr43eaR8vI) are available online.

For each video there is a short exercise in `prepare/`.

For each 2 h class there is a worksheet in `class/`.
