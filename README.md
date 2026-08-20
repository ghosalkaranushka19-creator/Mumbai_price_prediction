Mumbai House Price Prediction

A Machine Learning web application that predicts Mumbai house prices based on property details such as area, price per square foot, locality, city, property type, bedrooms, bathrooms, balconies, furnishing status, property age, and total floors.

The application is built using Python, Scikit-learn, Joblib, Pandas, and Streamlit.

🚀 Live Demo

The project is deployed using Streamlit.

Live Demo:
https://mumbaipriceprediction-anu.streamlit.app/
Open the link to use the Mumbai House Price Prediction application directly in your browser.

📌 Project Overview

The objective of this project is to build a Machine Learning model that can predict the price of a house in Mumbai based on different property features.

The trained Machine Learning model is integrated with a Streamlit web application where users can enter property details and get an estimated house price.

🧠 Machine Learning Model

The model was trained using the following features:

Area
Price per Sqft
Locality
City
Property Type
Number of Bedrooms
Number of Bathrooms
Number of Balconies
Furnished Status
Age of Property
Total Floors

The trained model is saved using the Joblib library.

🛠️ Technologies Used
Python
Pandas
NumPy
Scikit-learn
Joblib
Streamlit
GitHub
Streamlit Cloud
📂 Project Structure
Mumbai Price Prediction
│
├── price_prediction_deployment.py
├── Mumbai_house_price (5).pkl
├── label_encoder (1).pkl
├── requirements.txt
└── README.md
Files Description

price_prediction_deployment.py

Contains the Streamlit application code and handles user input, encoding, and house price prediction.

Mumbai_house_price (5).pkl

Contains the trained Machine Learning model used for predicting house prices.

label_encoder (1).pkl

Contains the Label Encoders used to convert categorical values into numerical values.

requirements.txt

Contains the Python libraries required to run the project.

README.md

Contains project information, setup instructions, and usage details.

📊 Model Features

The Machine Learning model expects the following features:

area
price_per_sqft
locality
city
property_type
bedroom_num
bathroom_num
balcony_num
furnished
age
total_floors

The application automatically arranges the input features in the same order expected by the trained model.

💻 How to Run the Project Locally
1. Clone the Repository
git clone https://github.com/YOUR-USERNAME/mumbai_price_prediction.git
2. Open the Project Folder
cd mumbai_price_prediction
3. Install Required Libraries
pip install -r requirements.txt
4. Run the Streamlit Application
streamlit run price_prediction_deployment.py
5. Open the Application

After running the command, Streamlit will provide a local URL such as:

http://localhost:8501

Open this URL in your browser.

🖥️ How to Use the Application
Enter the Area of the property.
Enter the Price per Sqft.
Select the City.
Select the Locality.
Select the Property Type.
Enter the Number of Bedrooms.
Enter the Number of Bathrooms.
Enter the Number of Balconies.
Select the Furnished Status.
Enter the Age of the Property.
Enter the Total Number of Floors.
Click on Predict Price.
The application will display the predicted house price.
🔄 Prediction Process

The application follows these steps:

User Input
     ↓
Create DataFrame
     ↓
Encode Categorical Features
     ↓
Arrange Features According to Model
     ↓
Machine Learning Model
     ↓
Predict House Price
     ↓
Display Predicted Price
📦 Requirements

The main libraries required for this project are:

streamlit
pandas
numpy
scikit-learn
joblib

These dependencies are included in the requirements.txt file.

☁️ Deployment

The application is deployed using Streamlit Cloud.

Deployment steps:

Upload the project files to GitHub.
Create a Streamlit Cloud application.
Connect the GitHub repository.
Select price_prediction_deployment.py as the main file.
Deploy the application.
Streamlit Cloud installs the required dependencies from requirements.txt.
The application becomes available through a public URL.
🎯 Project Objective

The main objective of this project is to demonstrate how Machine Learning can be used to solve a real-world problem such as house price prediction.

The project also demonstrates:

Data preprocessing
Categorical data encoding
Machine Learning model training
Model saving using Joblib
Model deployment
Interactive user input
Prediction using Streamlit
