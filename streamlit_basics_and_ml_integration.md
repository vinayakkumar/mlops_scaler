# Scaler Class: Streamlit Basics and Machine Learning Integration

In this set of notes, we will cover the core components of using Streamlit for building machine learning applications, focusing on a case study for predicting car prices. The notes will also address other topics discussed during the class, such as using Python for data handling and application deployment.

---

## Introduction to Streamlit

Streamlit is an open-source framework for building data-driven web applications in Python. It enables the rapid development of interactive apps without requiring extensive front-end programming knowledge. This makes it particularly advantageous for data scientists and ML engineers looking to expose their models and findings through an intuitive user interface.

### Key Features of Streamlit

- **Ease of Use:** Everything is developed in Python with minimal code requirements.
- **Integration:** Supports popular Python libraries like NumPy, pandas, Matplotlib, and scikit-learn.
- **Widgets:** Offers interactive widgets (like sliders and dropdowns) that allow users to interact with your data and models.
- **Reactivity:** Automatically reloads and updates the UI when code is changed, streamlining the development process.

---

## Basic Setup

To start with Streamlit, you need to install it, create a Python script, and run it with Streamlit. Here is a basic example showcasing how easy it is to spin up a Streamlit application:

```bash
pip install streamlit
```

```python
import streamlit as st

st.title("Scaler Streamlit Demo")
st.header("Creating Interactive Applications Simplified")
```

Run the app using:

```bash
streamlit run your_script_name.py
```

Streamlit starts a local server, and the app can be viewed in a web browser.

---

## Creating a Car Price Prediction App

In this practical class, we focused on building a web application to predict car prices using a pre-trained machine learning model stored as a pickle file. This example utilizes the Streamlit library and incorporates machine learning models through `pickle`.

### Data and Model Preparation

For this application, we used car data to predict prices. Users provide inputs for key car features, and the model predicts the price based on these features.

- **Features Considered:** Fuel type, transmission type, engine size, and number of seats.
- **Encoding:** Categorical data like fuel type and transmission type were encoded numerically for the model using predefined dictionaries.

### Core Components

1. **Inputs and Widgets**
   - Uses `selectbox` for dropdown selections of car features (like fuel type and transmission type).
   - Employs `slider` for numerical inputs, such as the engine power of a vehicle.
   - Utilizes a `button` to invoke the model prediction.

2. **Model Integration**
   - Loads the pre-trained model using `pickle`.
   - Predicts the car price based on user inputs converted into a feature vector.

3. **Interface Layout**
   - Organizes input widgets into two columns using `st.columns()`.
   - Displays outputs like predicted prices in a user-friendly manner.

---

## Deploying the Application

Streamlit applications can be easily shared online using platforms like **Streamlit Cloud**, making them accessible to a broad audience. The steps include:

1. Pushing your code to a public repository.
2. Linking it with Streamlit Cloud.
3. Deploying with minimal configuration.

---

## Example Code Snippet

Here is a simplified portion of code that constructs the core of our predictive app:

```python
import pandas as pd
import streamlit as st
import pickle

# Load trained model
with open("car_pred.pkl", 'rb') as model_file:
    reg_model = pickle.load(model_file)

# User inputs
fuel_type = st.selectbox("Select fuel type", ["Diesel", "Petrol", "CNG", "LPG", "Electric"])
engine_power = st.slider("Engine Power", 500, 5000)
transmission_type = st.selectbox("Transmission Type", ["Manual", "Automatic"])
seats = st.selectbox("Number of Seats", [4, 5, 7, 9])

if st.button("Predict Price"):
    # Prepare input vector
    input_features = [[2018.0, 1, 4000, fuel_type, transmission_type, 19.7, engine_power, 86.3, seats]]
    prediction = reg_model.predict(input_features)
    st.write("Predicted Price:", prediction[0])
```

---

## Conclusion

Streamlit offers an intuitive and efficient way to present machine learning models as interactive web applications. By allowing seamless integration of Python code with a wide array of UI components, it empowers developers to build sophisticated data apps that are both functional and visually appealing.

Through our class demonstration, you should now have a basic understanding of how to use Streamlit in combination with machine learning models to create user-driven predictive applications.
