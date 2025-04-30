# Introduction

This project is a Net Promoter Score (NPS) analysis system that combines a PHP (CakePHP) frontend for hospital feedback data entry with a Python FastAPI backend to predict whether a branch is endorsed using a trained logistic regression model.

# Dependencies

### Backend
- **Python 3.x**

- **FastAPI**

- **scikit-learn**

- **NumPy**

- **uvicorn**

### Frontend
- CakePHP 4.x+

- Cake\ORM

- Cake\Http\Client

# System Architecture

![diagram](https://github.com/user-attachments/assets/4c753047-d08d-416f-935f-6331ac113729)

# System Overview

The system consists of:

- A FastAPI server exposing a /predict-nps endpoint.

- A trained Logistic Regression model to predict endorsement.

- Sentiment data in the form of [positive, neutral, negative] scores.

# CakePHP Integration

### Controller: `src/Controller/NpsController.php`


- How the user selects a branch and month.

- How sentiment data is fetched.

- How the data is displayed and used for prediction.

### View: templates/nps/index.php

- The layout is using Bootstrap.

- How form fields are automatically submitted.

- How the prediction button sends a fetch() request to FastAPI and displays the result.

# System Flow

![flowdiagram](https://github.com/user-attachments/assets/aae79d79-7a0c-4c7a-bf0e-e7e47269216d)

# Limitations
- Small dataset (only 40 samples)

- Model accuracy is not present as not providing a confidence score.

# Conclusion
This system is a simple, functional example of how machine learning can be used to automate feedback classification. It demonstrates the use of FastAPI for rapid API development and scikit-learn for building basic predictive models. With further improvements, this could be extended into a full customer feedback analysis tool.

# References

### [FastAPI documentation](https://fastapi.tiangolo.com)

### [Logistic Regression (Sci-kit learn documentation)](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)

### [Numpy documentation](https://numpy.org/doc/stable/)