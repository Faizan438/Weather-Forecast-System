# 🌦️ Weather Forecast — ML-Powered Prediction App

A machine learning web application built with **Flask** that predicts weather conditions based on atmospheric input features. The app supports both a browser-based UI and a JSON REST API.

---

## 📁 Project Structure

```
weather-forecast/
│
├── app.py                  # Main Flask application
├── best_model.pkl          # Trained ML model (required, not included)
│
├── templates/
│   └── index.html          # Frontend HTML page
│
└── static/                 # CSS, JavaScript, and other static assets
```

---

## ⚙️ How It Works

1. The user inputs atmospheric readings via the web form or API.
2. The Flask backend parses and validates the inputs.
3. The trained model (`best_model.pkl`) runs a prediction.
4. The predicted weather condition is returned to the user.

---

## 🧠 ML Model

- The model is loaded lazily at first prediction request (not at startup).
- It is stored as a serialized pickle file: `best_model.pkl`.
- The model accepts **5 numerical features** and returns a weather prediction.

> ⚠️ `best_model.pkl` is **not included** in the repository. You must train and place it in the project root before running the app.

---

## 📥 Input Features

| Feature | Description | Type |
|---|---|---|
| `Temperature` | Ambient temperature (°C or °F) | Float |
| `Humidity` | Relative humidity (%) | Float |
| `Wind_Speed` | Wind speed (km/h or mph) | Float |
| `Cloud_Cover` | Cloud cover percentage (%) | Float |
| `Pressure` | Atmospheric pressure (hPa) | Float |

---

## 🔌 API Reference

### `GET /`
Serves the main HTML frontend page.

---

### `POST /predict`

Accepts input via **HTML form** or **JSON body**.

#### JSON Request
```http
POST /predict
Content-Type: application/json

{
  "Temperature": 28.5,
  "Humidity": 65.0,
  "Wind_Speed": 12.3,
  "Cloud_Cover": 40.0,
  "Pressure": 1013.2
}
```

#### JSON Response (Success)
```json
{
  "Prediction": "Sunny"
}
```

#### JSON Response (Error)
```json
{
  "error": "Missing field: Humidity"
}
```

#### HTML Form
Submit a standard form POST with the same field names. The prediction result is rendered directly on `index.html`.

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/weather-forecast.git
cd weather-forecast
```

### 2. Create a Virtual Environment
```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install flask numpy scikit-learn
```

> Add any other libraries your model training script requires.

### 4. Add Your Trained Model
Place your trained and serialized model file in the project root:
```
weather-forecast/
└── best_model.pkl   ← put it here
```

### 5. Run the App
```bash
python app.py
```

The app will start in debug mode at:
```
http://127.0.0.1:5000/
```

---

## 🛠️ Technologies Used

| Layer | Technology |
|---|---|
| Backend | Python, Flask |
| ML / Data | scikit-learn, NumPy, Pickle |
| Frontend | HTML, CSS, JavaScript (via `templates/` & `static/`) |

---

## ❗ Error Handling

| Scenario | Response |
|---|---|
| Missing input field | `400` — `"Missing field: <field_name>"` |
| Model file not found | `500` — Instructions to place `best_model.pkl` |
| Invalid / non-numeric input | `400` — Exception message returned |

---

## 📌 Notes

- Debug mode is enabled by default (`debug=True`). Disable it in production.
- The model is loaded only **once** and cached globally for performance.
- The `/predict` endpoint auto-detects whether the request is JSON or a form post and responds accordingly.

---

## 👤 Author

Developed as a machine learning + web development project for real-time weather condition prediction using trained classification/regression models.
