# Real-Time Anomaly Detection API & Dashboard (Isolation Forest + WebSockets)

A real-time machine learning microservice built with **Scikit-learn**, **FastAPI**, **WebSockets**, and **Chart.js**. It trains an unsupervised **Isolation Forest** model on normal baseline behavior, streams live telemetry every 0.8 seconds over a persistent WebSocket connection, and flags anomalies (`-1`) in real time on a live scatter chart.

![Real-Time Isolation Forest Anomaly Dashboard](Screenshot.jpeg)

## How It Works
1. **Model Training (`app.py`):** Trains a Scikit-learn `IsolationForest` model (`contamination=0.1`) on startup to learn normal operating patterns (`1` = Normal, `-1` = Anomaly).
2. **Real-Time Streaming:** Generates streaming readings and pushes predictions every 0.8 seconds through a live WebSocket connection (`ws://127.0.0.1:8000`).
3. **Live Visualization (`dashboard.html`):** Receives WebSocket payloads and plots normal readings as **blue dots** and flagged anomalies as **red dots** in real time.

## Tech Stack
* **Machine Learning:** Python, Scikit-learn (`IsolationForest`), NumPy
* **Backend & Real-Time Protocol:** FastAPI, Uvicorn, WebSockets
* **Frontend Visualization:** HTML5, JavaScript, Chart.js

## Project Structure
* `app.py` — FastAPI backend that trains the Isolation Forest model and streams live predictions via WebSocket
* `dashboard.html` — Real-time Chart.js scatter plot interface
* `requirements.txt` — Python dependencies
* `Screenshot.jpeg` — Preview of the live monitoring dashboard

## Quick Start (Windows PowerShell)

1. **Install dependencies:**
```powershell
pip install -r requirements.txt
```

2. **Start the FastAPI + WebSocket server:**
```powershell
py -m uvicorn app:app --host 127.0.0.1 --port 8000 --reload
```

3. **Open the live dashboard:**
Navigate to `http://127.0.0` in your browser—live streaming starts automatically, and red anomaly dots will appear within 10–20 seconds.

