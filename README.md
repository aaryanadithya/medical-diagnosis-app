# 🏥 Medical Diagnosis Web App

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Flask](https://img.shields.io/badge/Flask-Backend-black)
![React](https://img.shields.io/badge/React-Frontend-blue)
![ML](https://img.shields.io/badge/Machine%20Learning-Enabled-green)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)
![Status](https://img.shields.io/badge/Status-Active-success)

---

## 📌 Overview

The **Medical Diagnosis Web App** is a full-stack intelligent system that uses machine learning models to predict multiple diseases based on user-provided medical data and symptoms.

Designed with a focus on **performance, usability, and reliability**, the application enables users to receive real-time predictions through an interactive interface, supporting early-stage diagnosis and informed healthcare decisions.

---

## 🚀 Key Features

* 🧠 **Multi-Disease Prediction Engine** — Supports multiple ML models for different diseases
* ⚡ **Real-Time Predictions** — Fast inference with optimized backend APIs
* 📊 **Dynamic Input Forms** — Adaptive UI based on selected disease model
* 🧪 **Robust Input Validation** — Prevents invalid or incomplete data submission
* 🔄 **Scalable Backend Architecture** — Modular Flask APIs for easy extension
* 🌐 **Modern Responsive UI** — Built with React and Tailwind CSS
* 🛡️ **Error Handling & Stability** — Graceful failure handling and fallback responses

---

## 🧠 Supported Diseases

* Brain Tumor
* Heart Disease
* Pneumonia
* Eye Disease

> *Note: Supported diseases depend on the integrated ML models.*

---

## 🏗️ System Architecture

```
User (Browser)
     ↓
React Frontend (UI + Forms)
     ↓
Flask Backend (REST API Layer)
     ↓
ML Models (Prediction Engine)
     ↓
Response (Prediction Results)
```

---

## 🛠️ Tech Stack

### Frontend

* React.js
* Tailwind CSS
* JavaScript

### Backend

* Python (Flask)
* REST APIs

### Machine Learning

* Scikit-learn
* Pandas
* NumPy
* TensorFlow

### Models Used

* Logistic Regression
* Random Forest
* Support Vector Machine (SVM)
* XGBoost
* Convolutional Neural Networks (CNN)
* VGG16

---

## 📦 Installation & Setup

### 1. Clone Repository

```bash id="c9s2iv"
git clone https://github.com/Mohan16122003/medical-diagnosis-web-app.git
cd medical-diagnosis-web-app
```

---

### 2. Backend Setup

```bash id="i7m3r4"
cd backend
python -m venv venv
```

Activate environment:

**Windows**

```bash id="6d4f6n"
venv\Scripts\activate
```

**macOS/Linux**

```bash id="8y9d7q"
source venv/bin/activate
```

Install dependencies:

```bash id="s1g7kp"
pip install -r requirements.txt
```

Run backend:

```bash id="o2w8lm"
python app.py
```

---

### 3. Frontend Setup

```bash id="n8z1hf"
cd frontend
npm install
npm start
```

---

## ▶️ Usage

1. Start backend and frontend servers
2. Open the application in your browser (`http://localhost:3000`)
3. Select a disease prediction module
4. Enter required medical parameters
5. Submit the form to receive predictions

---

## 🧪 Validation & Reliability

* Input validation ensures data correctness before prediction
* Backend handles edge cases and invalid inputs gracefully
* Structured responses improve interpretability of results

---

## 📸 Screenshots

![App Screenshot](https://github.com/user-attachments/assets/4ffe7306-404f-4535-9bd5-49560a9f191a)
![App Screenshot](https://github.com/user-attachments/assets/2b0d8d49-9d73-469a-95ca-087ae5f4e7e3)
![App Screenshot](https://github.com/user-attachments/assets/9f69d560-7384-490f-a572-48d033edd7df)
![App Screenshot](https://github.com/user-attachments/assets/544d4cc4-3f49-4aea-807e-00a5ec4a6bd3)
![App Screenshot](https://github.com/user-attachments/assets/747e7726-4b77-4292-8b86-59fa34f924f7)

---

## ⚙️ Configuration

* Ensure Python **3.10+** and Node.js **16+** are installed
* Update model paths and configurations in backend files
* Configure environment variables if required

---

## 📦 Dependencies

Install backend dependencies:

```bash id="k7z3qp"
pip install -r requirements.txt
```

Install frontend dependencies:

```bash id="p3d8rt"
npm install
```

---

## 🧪 Testing

Run backend tests:

```bash id="z9q1xv"
python -m unittest
```

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch

```bash id="r2m8bc"
git checkout -b feature/your-feature-name
```

3. Commit changes

```bash id="v1k4jd"
git commit -m "Add feature"
```

4. Push to GitHub

```bash id="x7n2pl"
git push origin feature/your-feature-name
```

5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.
