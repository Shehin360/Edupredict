# 🎓 Explainable LMS – Intelligent Student Performance Prediction System

## 📌 Overview

This project is a full-stack Learning Management System (LMS) integrated with an Explainable Machine Learning model to predict student academic performance.

The system allows:

- 🎥 **Students** to watch course videos
- 📚 **Access** learning resources
- 📝 **Attend** online tests
- 📊 **Receive** performance-based predictions with AI explanations
- 👩‍🏫 **Teachers** to view predictions and recommendations

The prediction model is built using a **hybrid soft-voting ensemble** and achieves strong pass/fail classification performance with full explainability.

---

## 🚀 Core Features

### 👨‍🎓 Student Features

- ✅ User authentication (Login / Signup)
- ✅ Course enrollment and browsing
- ✅ Watch course videos with player
- ✅ Access course resources
- ✅ Attend and submit online tests
- ✅ View test results with scoring
- ✅ Receive predicted academic performance (Pass / Fail)
- ✅ Understand prediction reasoning via SHAP explanations

### 👩‍🏫 Teacher Features

- ✅ Create and manage courses
- ✅ Upload videos & course materials
- ✅ Create and manage tests with scoring
- ✅ View student test submissions
- ✅ Access ML-based performance predictions
- ✅ View feature importance and SHAP waterfall explanations
- ✅ Analyze student risk levels
- ✅ Get ML-based recommendations for at-risk students

### 🧠 Machine Learning Module

The system includes a trained **hybrid soft-voting ensemble** that:

- Predicts student academic outcome (Pass / Fail) based on engagement data
- Captures diverse decision-making patterns across 4 algorithms
- Uses engagement features: avg assignment score, course progress, course views, resource clicks
- Provides interpretable insights using **SHAP (SHapley Additive exPlanations)**

---

## 📊 Model Architecture

| Aspect                  | Details                                                                                                                           |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Model Type**          | Hybrid Soft-Voting Ensemble                                                                                                       |
| **Estimators**          | Decision Tree (max_depth=5) + Random Forest (n_estimators=300) + Logistic Regression (max_iter=1000) + XGBoost (n_estimators=200) |
| **Voting Strategy**     | Soft voting (probability averaging)                                                                                               |
| **Classification Task** | Binary (Pass / Fail)                                                                                                              |
| **Features**            | 4 engagement metrics from student activity logs                                                                                   |
| **Explainability**      | SHAP values with TreeExplainer fallback for ensemble handling                                                                     |

---

## 🔍 Explainability with SHAP

To ensure transparency and interpretability, the system integrates **SHAP (SHapley Additive exPlanations)**:

- **Global Feature Importance**: Visualizes which features most influence predictions across all students
- **SHAP Summary Plots**: Shows feature impact distribution and direction
- **Individual Waterfall Plots**: Explains each student's specific prediction with contribution breakdown
- **Clear Reasoning**: Teachers understand exactly why each prediction was made

This enables teachers to confidently identify at-risk students and take targeted interventions.

---

## 🛠️ Tech Stack

### Backend

- **Framework**: FastAPI 0.104.1+
- **ORM**: SQLAlchemy 2.0.23+
- **Database**: SQLite
- **Auth**: JWT (python-jose, passlib)
- **ML/Explainability**: scikit-learn 1.3.2+, XGBoost 2.0.3+, SHAP 0.44.0+
- **Visualization**: Matplotlib 3.8.0+
- **Python**: 3.9.6

### Frontend

- **Framework**: React (Vite)
- **Styling**: Tailwind CSS
- **HTTP Client**: Axios
- **Routing**: React Router
- **State Management**: Context API
- **Build Tool**: Vite

---

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.9+
- Node.js 16+
- macOS/Linux or Windows with Git Bash

### Backend Setup

1. **Navigate to the backend directory:**

   ```bash
   cd backend
   ```

2. **Install Python dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

3. **Run the backend server:**

   ```bash
   uvicorn app.main:app --reload
   ```

   The backend will start on `http://localhost:8000`
   - API documentation available at `http://localhost:8000/docs`
   - Alternative docs at `http://localhost:8000/redoc`

### Frontend Setup

1. **Navigate to the frontend directory:**

   ```bash
   cd frontend
   ```

2. **Install Node dependencies:**

   ```bash
   npm install
   ```

3. **Run the development server:**

   ```bash
   npm run dev
   ```

   The frontend will start on `http://localhost:5173`

### Running the Full Application

**Terminal 1 - Backend:**

```bash
cd backend
uvicorn app.main:app --reload
```

**Terminal 2 - Frontend:**

```bash
cd frontend
npm run dev
```

Then open your browser to `http://localhost:5173`

---

## 🧠 Training the ML Model (Optional)

To retrain the hybrid ensemble model:

```bash
cd ml_training
python train_model.py
```

**Requirements:**

- Dataset: `prepared_oulad_dataset.csv` (included in ml_training folder)
- The script will:
  - Train the 4-estimator voting ensemble
  - Generate visualizations (ROC curve, confusion matrix, SHAP plots)
  - Save the trained model to `backend/app/ml/hybrid_model.pkl`
  - Output is used automatically by the backend on restart

---

## 📁 Project Structure

```
Learning_prediction/
├── README.md                          # This file
├── backend/                           # FastAPI backend
│   ├── app/
│   │   ├── main.py                   # FastAPI app entry point
│   │   ├── database.py               # SQLAlchemy configuration
│   │   ├── models/                   # SQLAlchemy ORM models
│   │   ├── schemas/                  # Pydantic request/response schemas
│   │   ├── routes/                   # API endpoints (students, courses, tests, etc.)
│   │   ├── services/                 # Business logic (auth, ML predictions, SHAP)
│   │   └── ml/                       # ML models (hybrid_model.pkl loaded at runtime)
│   └── requirements.txt               # Python dependencies
│
├── frontend/                          # React + Vite frontend
│   ├── src/
│   │   ├── components/               # React components (Dashboard, Login, etc.)
│   │   ├── context/                  # Context API (Authentication state)
│   │   ├── services/                 # API service client
│   │   ├── App.jsx                   # Root component
│   │   └── main.jsx                  # Entry point
│   ├── package.json                  # Node dependencies
│   ├── vite.config.js                # Vite configuration
│   └── tailwind.config.js            # Tailwind CSS configuration
│
└── ml_training/                       # Model training pipeline
    ├── train_model.py                # Training script (hybrid ensemble)
    ├── prepared_oulad_dataset.csv    # Training dataset
    └── model_metrics.json            # Stored training metrics
```

---

## 🔐 Authentication

The system uses **JWT-based authentication** with secure password hashing:

- **Login**: Users authenticate with email and password
- **Signup**: New users register with validation
- **Token Storage**: JWTs stored in browser localStorage
- **Protected Routes**: Frontend routes protected by authentication status
- **Role-Based Access**: Students and teachers have different permissions

---

## 📊 Database Schema

The backend uses SQLAlchemy ORM with the following main entities:

- **User**: Stores user profiles (email, password, role: student/teacher)
- **Course**: Course metadata and teacher assignments
- **Enrollment**: Student-Course relationships
- **Test**: Test definitions with questions and scoring
- **TestSubmission**: Student test attempts and scores
- **Prediction**: ML predictions for each student per course
- **ShapValue**: SHAP explanation data for feature attribution

---

## 🎯 System Objectives

✅ Improve academic performance prediction using ensemble learning

✅ Provide transparent, explainable AI-based insights

✅ Support teachers in identifying at-risk students early

✅ Enhance digital learning environments with intelligent analytics

✅ Integrate machine learning seamlessly with LMS workflows

✅ Ensure data privacy and secure authentication

---

## 🔮 Future Enhancements

- 🌐 Cloud deployment (AWS/GCP/Azure)
- 🎓 Personalized adaptive learning paths based on predictions
- 📈 Analytics dashboard for administrators and course analytics
- 🔔 Real-time alerts for at-risk students
- 🎯 Automated recommendation engine for learning resources
- 📱 Mobile app support
- 🤖 Real-time prediction updates

---

## 📝 License

This project is developed for educational purposes.

---

## 👩‍💻 Contributors

- **Gayathri G**
- **Arya KJ**
- **Shehin T Shaji**
- **Asvin Thadevoos**
