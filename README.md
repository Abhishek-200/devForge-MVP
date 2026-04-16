#  DevForge MVP — AI-Powered Internal Developer Platform

DevForge is a self-service platform that allows developers to deploy applications on Kubernetes using simple natural language commands.

---

##  What It Does

Instead of writing YAML or waiting for DevOps teams:

👉 You type:

deploy node app  
deploy nginx server  
run python service  

👉 DevForge:
- Understands request (AI-like parsing)
- Generates Kubernetes YAML
- Deploys app automatically on K3s
- Tracks deployment history

---

##  Architecture

Frontend (HTML UI)  
        ↓  
Backend API (FastAPI)  
        ↓  
Smart Parser (AI-like logic)  
        ↓  
Kubernetes (K3s)  
        ↓  
Deployed Application  

---

## Features

- ✅ Natural language-based deployment  
- ✅ Multi-app support (Python, Node.js, Nginx)  
- ✅ Automatic Kubernetes deployment  
- ✅ Deployment history tracking (SQLite DB)  
- ✅ Lightweight & AWS Free Tier compatible  
- ✅ Frontend dashboard  

---

##  Tech Stack

- Backend: FastAPI (Python)  
- Frontend: HTML, CSS, JavaScript  
- Containerization: Docker  
- Orchestration: Kubernetes (K3s)  
- Database: SQLite  
- Cloud: AWS EC2  

---

##  How to Run

### 1. Clone repo
git clone https://github.com/abhishek-200/devForge-mvp  
cd devforge-mvp  

### 2. Setup backend
cd backend  
python3 -m venv venv  
source venv/bin/activate  
pip install fastapi uvicorn  

### 3. Run backend
uvicorn main:app --host 0.0.0.0 --port 8000  

### 4. Run frontend
cd ../frontend  
python3 -m http.server 8080  

---

## 🌐 Access

- Frontend → http://<EC2-IP>:8080  
- Backend API → http://<EC2-IP>:8000/docs  

---

##  Demo

- Deploy apps using simple text input  
- View deployment history  
- Access apps via NodePort  

---

##  Future Improvements

- 🔹 Real AI integration (OpenAI/Groq)  
- 🔹 Authentication system  
- 🔹 CI/CD pipeline integration  
- 🔹 Monitoring dashboard  

---

##  Use Case

This project demonstrates:
- DevOps automation  
- Platform engineering concepts  
- Kubernetes deployment workflow  
- AI-driven infrastructure idea  

