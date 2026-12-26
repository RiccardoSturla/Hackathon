# Wine Quality Classifier: from Model to API

A hackathon exercise in taking a machine learning model out of the notebook. We trained a classifier that separates good red wines from bad ones, then wrapped it in a prototype API. The model reached a macro F1 score of 0.78 on the test set.

University group project for the lab “Deploy Machine Learning Models on Google Cloud Platform”, MSc in Data Science for Economics, University of Milan, May 2023.

**See it:** [training notebook](Notebooks/train.ipynb) · [API code](api/main.py)

## Data

The dataset has 1,599 red wines, each with 11 chemical measurements and a quality score. We called a wine “good” if it scored above 5.

## Method

1. **Train.** Naive Bayes, a support vector machine and a random forest vote on each wine. A grid search with 5-fold cross-validation chose the settings.
2. **Serve.** A FastAPI app loads the saved model and exposes a `/predict/` endpoint.
3. **Package.** A Dockerfile describes the container, and a separate notebook shows how to call a model hosted on Google Cloud.

## Results

The voting model scored a macro F1 of 0.75 in cross-validation and 0.78 on the 320 test wines. A larger random forest on its own reached 78% accuracy on the same wines.

## Scope

This is a prototype built during a short event, kept as we left it. The API takes whole numbers only, and the example client does not match its field names.

## Tools

Python, scikit-learn, FastAPI, Docker and Google Cloud.
