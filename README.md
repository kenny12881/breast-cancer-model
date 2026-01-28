Project Overview

The Breast Cancer Prediction App is an interactive web application built with Python and Streamlit that assesses the risk of breast cancer based on patient clinical factors. Using a pre-trained machine learning model, the app allows users to input their medical and demographic data and receive a prediction along with confidence scores.

This tool is designed to provide informational insights for early awareness, helping users understand potential risk levels. It is not a substitute for professional medical advice.

Features

Interactive UI with sliders and dropdown menus for patient input

Predictive functionality using a trained ML model (Deployment_model.pkl)

Assesses risk based on features including:

Year of examination

Age

Menopause status

Tumor size

Number of involved lymph nodes

Affected breast

Metastasis status

Breast quadrant

Family history of breast cancer

Provides confidence scores for both benign and malignant predictions

Visual cues:

✅ Success messages for low-risk predictions

❌ Error messages for high-risk predictions

Balloons animation for benign predictions

Expandable section to view detailed probability breakdown

Technology Stack

Python – Core programming language

Streamlit – Web app framework for interactive UI

Pandas – Data processing and input formatting

Pickle – Load pre-trained machine learning model

PIL – Display images in the app

How It Works

Users input patient information via the form (sliders and dropdowns).

Inputs are encoded to match the format expected by the ML model.

The app sends the input to the pre-trained model, which outputs:

Prediction (Benign or Malignant)

Confidence probabilities for each class

Results are displayed in a user-friendly interface with contextual guidance:


Future Improvements

Add more clinical features for higher prediction accuracy

Deploy the app to Streamlit Cloud or Heroku for public access

Integrate patient data storage for tracking historical risk assessments

Provide multi-language support for wider accessibility

Author

Kehinde Ayimora

Python | Machine Learning | Data Science

Low risk → Success message + balloons

High risk → Error message + recommendation to consult a doctor
