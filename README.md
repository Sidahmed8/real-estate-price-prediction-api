# Real Estate Price Prediction API with Machine Learning and Flask

## Project Overview

This project focuses on predicting real estate prices using supervised machine learning models.

The model is trained using property features and deployed through a Flask REST API, allowing users or external applications to send property information and receive a predicted price.

---

## Business Problem

Real estate prices depend on many factors such as location, surface area, number of rooms and property characteristics.

The goal is to build a predictive model that can estimate property prices and make the prediction available through an API.

---

## Objective

The objective of this project is to:

- Analyze real estate data
- Clean and prepare the dataset
- Apply feature engineering
- Train a Random Forest regression model
- Evaluate prediction performance
- Deploy the trained model using a Flask REST API

---

## Methodology

The project follows this pipeline:

```text
Raw Real Estate Data
   ↓
Data Cleaning
   ↓
Exploratory Data Analysis
   ↓
Feature Engineering
   ↓
Model Training
   ↓
Model Evaluation
   ↓
Model Export
   ↓
Flask REST API
   ↓
Price Prediction
