# Introduction

This project is built using Python, FastAPI and machine learning. It predicts whether a group of feedback responses will be classified as "Endorsed" or "Not Endorsed", based on the number of positive, neutral, and negative sentiments recorded from users.

# Dependencies

**Python 3.x** - required to work all

**FastAPI** – to work with Python codes.

**scikit-learn** – for machine learning

**NumPy** – for handling datasets

**uvicorn** – execute commands through FastAPI.

# System Overview

The system consists of:

- A FastAPI server exposing a /predict-nps endpoint.

- A trained Logistic Regression model to predict endorsement.

- Sentiment data in the form of [positive, neutral, negative] scores.

# Limitations
- Small dataset (only 40 samples)

- Model accuracy is not present as not providing a confidence score.

# Conclusion
This system is a simple, functional example of how machine learning can be used to automate feedback classification. It demonstrates the use of FastAPI for rapid API development and scikit-learn for building basic predictive models. With further improvements, this could be extended into a full customer feedback analysis tool.

# References

### [FastAPI documentation](https://fastapi.tiangolo.com)

### [Logistic Regression (Sci-kit learn documentation)](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)

### [Numpy documentation](https://numpy.org/doc/stable/)