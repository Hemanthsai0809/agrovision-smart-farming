# 🌾 AgriGenius – AI-Based Smart Farming App

AgriGenius is an AI-based smart farming application designed to help farmers make better, data-driven decisions. The application combines **Python, Django, Machine Learning, and SQL** to provide useful agricultural recommendations and farming support.

## 📌 Project Overview

Traditional farming often depends on manual monitoring and farmer experience. AgriGenius aims to provide a technology-driven solution by bringing important farming features into a single application.

The system focuses on crop management, soil analysis, weather information, irrigation management, pest and disease detection, and agricultural market support.

## 🎯 Objectives

* Help farmers make data-driven farming decisions.
* Provide crop-related recommendations.
* Support soil and crop management.
* Improve irrigation and resource management.
* Provide weather and agricultural information.
* Assist in identifying crop pests and diseases.

## 🚀 Features

* 👤 User Registration and Login
* 🌱 Crop Management
* 🌾 Crop Recommendation
* 🌍 Soil Monitoring and Analysis
* 🌦️ Weather Information
* 💧 Irrigation Management
* 🐛 Pest and Disease Detection
* 📈 Agricultural Market Information
* 📊 Data-driven Farming Recommendations

## 🛠️ Technologies Used

### Backend

* Python
* Django

### Frontend

* HTML
* CSS
* JavaScript

### Database

* SQLite
* SQL

### Machine Learning

* Machine Learning
* LSTM
* NumPy
* CSV Datasets

### Development Tools

* Visual Studio Code
* Git
* GitHub

## 📂 Project Structure

```text
AgriGenius/
│
├── manage.py
├── db.sqlite3
│
├── Crop/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── CropApp/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── admin.py
│   ├── templates/
│   └── static/
│
├── Dataset/
│   ├── crop_data.csv
│   ├── Crop_recommendation.csv
│   └── Price_Agriculture.csv
│
└── model/
    ├── data.npy
    └── lstm_weights.hdf5
```

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/Hemanthsai0809/agrovision-smart-farming.git
```

### 2. Open the project

```bash
cd agrovision-smart-farming
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run migrations

```bash
python manage.py migrate
```

### 7. Start the Django server

```bash
python manage.py runserver
```

Open your browser and visit:

```text
http://127.0.0.1:8000/
```

## 📊 Main Modules

1. **User Authentication** – User registration, login and profile management.
2. **Crop Management** – Manage crop-related information.
3. **Soil Analysis** – Analyze soil-related agricultural data.
4. **Weather Module** – Provide weather-related information.
5. **Irrigation Management** – Support irrigation-related decisions.
6. **Pest & Disease Detection** – Assist with crop health monitoring.
7. **Market Integration** – Provide agricultural market information.

## 🎓 Learning Outcomes

Through this project, we gained practical experience in:

* Python programming
* Django web development
* Machine Learning
* Data preprocessing and analysis
* SQL and database management
* Frontend development
* Integrating ML components with web applications
* Git and GitHub

## 🔮 Future Scope

* Integration with IoT-based soil sensors.
* Real-time weather API integration.
* Improved AI-based crop disease detection.
* Mobile application development.
* Advanced ML models for crop yield prediction.
* Multilingual support for farmers.

## 👨‍💻 Project

**Repository:**
https://github.com/Hemanthsai0809/agrovision-smart-farming

**Project:** AgriGenius – AI-Based Smart Farming App
