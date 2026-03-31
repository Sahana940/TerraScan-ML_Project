# 🌱 TerraScan – AI Soil Analysis & Recommendation System

TerraScan is an AI-powered web application that analyzes soil images and provides soil classification, nutrient insights, and region-specific recommendations using machine learning and geospatial data.

---

## 🚀 Features

- 📸 Soil Image Classification using CNN
- 📊 Soil Nutrient Analysis (N, P, K, pH)
- 🌍 Region-based Recommendations using GeoJSON & PostGIS
- 🔍 KNN-based Similar Soil Matching
- 📄 Auto-generated Soil Health Reports (PDF)
- 🌐 Full-stack Web Application (FastAPI + ML backend)

---

## 🛠️ Tech Stack

- **Frontend:** HTML, CSS
- **Backend:** FastAPI (Python)
- **ML/DL:** TensorFlow, CNN, KNN
- **Database:** PostgreSQL, PostGIS
- **Tools:** Git, Uvicorn

---

## 📂 Project Structure
TerraScan-ML_Project/
│── backend/ # FastAPI backend
│── dataset/ # Raw dataset
│── dataset_split/ # Train/test split
│── soil_images/ # Image dataset
│── Preprocessing/ # Data preprocessing scripts
│── train_cnn_model # CNN training script
│── train_knn # KNN training
│── model/ # Saved models
│── soil_health_app # Application logic
│── create_terrascan_schema # DB schema
│── preds_image_results # Prediction outputs
│── confusion_matrix # Model evaluation


---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository
```bash
git clone https://github.com/Sahana940/TerraScan-ML_Project.git
cd TerraScan-ML_Project

2️⃣ Create virtual environment
python -m venv venv
venv\Scripts\activate   # Windows
3️⃣ Install dependencies
pip install -r requirements.txt
▶️ Run the Application
uvicorn backend.main:app --reload

🔗 Open in browser:
http://127.0.0.1:8000/

📊 Model Performance
CNN model trained on soil image dataset for classification
Achieved good classification performance on test data
Model evaluation includes:
Confusion Matrix
Prediction result analysis

⚠️ Note: Accuracy may vary based on dataset size and preprocessing.

📸 Sample Workflow
Upload soil image
Model predicts soil type
Fetch region-based soil data
Generate soil health report

🔮 Future Improvements
Improve model accuracy with larger dataset
Deploy on cloud (AWS / Render)
Add real-time GPS integration
Enhance UI/UX

