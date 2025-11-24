# weather---alert---system-
Python-based Weather Alert System for VITyarthi – Build Your Own Project.

Great — here is your complete, technically detailed README.md for the Weather Alert System (Python).


---

📘 Weather Alert System – README.md

🌦 Project Overview

The Weather Alert System is a Python-based application that fetches real-time weather data using the OpenWeatherMap API and automatically detects extreme conditions such as heavy rainfall, storms, heatwaves, and low visibility.
It alerts the user instantly through terminal notifications and provides clear weather insights to support safety and planning.

This project demonstrates concepts of APIs, JSON parsing, modular programming, error handling, automation, and file logging.


---

🚀 Features

✔ Real-time weather data fetching

✔ Alerts for extreme conditions

✔ Modular Python architecture

✔ API error handling & logging

✔ Configurable city selection

✔ Lightweight & fast execution



---

🛠 Technologies Used

Python 3.8+

OpenWeatherMap API

requests – for API calls

json – data parsing

datetime – timestamping

logging – event logs



---

📁 Project Folder Structure

WeatherAlert/
│── weather_alert.py
│── config.py
│── utils.py
│── README.md
│── requirements.txt

File Description

File	Purpose

weather_alert.py	Main executable file, handles API call & alert detection
config.py	Stores the API key and city name
utils.py	Helper functions (temperature checks, alert logic, formatting)
requirements.txt	Required Python libraries
README.md	Project documentation



---

🔧 Installation & Setup

1. Clone or Download the Project

git clone https://github.com/yourusername/WeatherAlert.git
cd WeatherAlert

2. Install Dependencies

pip install -r requirements.txt

3. Get Your OpenWeatherMap API Key

Sign up at: https://openweathermap.org/api

Copy your API key and paste it inside config.py:

API_KEY = "YOUR_API_KEY"
CITY = "YourCityName"


---

▶ How to Run the Project

Run the main script:

python weather_alert.py

The terminal will display:

✔ Temperature
✔ Weather type
✔ Humidity
✔ Wind speed
✔ Alerts if dangerous conditions appear


---

🔍 How the Code Works (Technical Details)

1. weather_alert.py

Handles the workflow:

response = requests.get(api_url)
data = response.json()
alert = check_alert_conditions(data)

Makes API request

Parses JSON

Calls alert-checking function

Prints results


2. utils.py

Contains the logic for detecting extreme weather:

def check_alert_conditions(data):
    temp = data['main']['temp']
    weather = data['weather'][0]['main']

    if temp > 40:
        return "⚠ Heatwave Alert!"
    if weather == "Rain":
        return "⚠ Heavy Rain Alert!"
    return "Weather is normal."

3. config.py

Stores important settings:

API_KEY = "your_api_key"
CITY = "Mumbai"


---

🧪 Testing Instructions

Run tests by giving different API responses:

Simulate high temperature

Simulate rain or storm

Simulate invalid API key

Test with no internet


Expected behavior:

✔ Script should not crash
✔ Errors should be logged
✔ Alerts should trigger correctly


---

🖼 Screenshots (Optional Section)

You can add these after generating project images:

/screenshots/
  ├── output_normal.png
  ├── output_alert.png


---

📌 Future Enhancements

SMS alerts (Twilio)

Email notifications

Mobile app integration

Multiple-city monitoring

24-hour weather forecast: 

1) Project files — full code

File: config.py

# config.py
# Put configuration constants here. You may also use environment variables.

import os

# Example: Use OpenWeatherMap (or any API with similar JSON)
# Get an API key from and set as env var OWM_API_KEY
OWM_API_KEY = os.getenv("OWM_API_KEY", "YOUR_API_KEY_HERE")
DEFAULT_CITY = os.getenv("CITY", "Mumbai,IN")
UPDATE_INTERVAL_SECONDS = 300  # polling interval (seconds). Adjust as needed.

# Alert thresholds (simple, tweak to your needs)
THRESHOLDS = {
    "high_temp_c": 40.0,     # high temperature alert (°C)
    "low_temp_c": -5.0,      # low temperature alert (°C)
    "high_wind_kmh": 60.0,   # high wind (km/h)
    "heavy_rain_mm": 10.0,   # heavy rainfall threshold (mm in last hour)
    "poor_aqi": 200          # poor air quality index (if AQI provided)
}

LOG_FILE = "logs/alerts.txt"


---

File: fetcher.py

# fetcher.py
import requests
from typing import Dict, Optional
from config import OWM_API_KEY

# This module fetches weather data from the OpenWeatherMap API.
# It returns a normalized dict suitable for the AlertEngine.

OWM_BASE_URL = "https://api.openweathermap.org/data/2.5/weather"
# For precipitation details, some APIs return "rain" or "snow" keys.

def kelvin_to_celsius(k: float) -> float:
    return k - 273.15

def mps_to_kmh(mps: float) -> float:
    return mps * 3.6

def fetch_weather_for_city(city: str) -> Optional[Dict]:
    """
    Returns normalized weather info for the city, or None on failure.
    Example normalized output:
    {
      "temperature_c": 30.2,
      "humidity": 70,
      "wind_kmh": 14.4,
      "weather_main": "Rain",
      "weather_desc": "light rain",
      "rain_1h_mm": 2.5,  # may be 0.0 if not present
      "aqi": None  # optional, depends on API
    }
    """
    if not OWM_API_KEY or OWM_API_KEY == "YOUR_API_KEY_HERE":
        raise RuntimeError("OWM_API_KEY not set in environment or config.py")

    params = {"q": city, "appid": OWM_API_KEY}
    try:
        r = requests.get(OWM_BASE_URL, params=params, timeout=10)
        r.raise_for_status()
        data = r.json()
    except requests.RequestException as e:
        print(f"[fetcher] Network/API error: {e}")
        return None

    main = data.get("main", {})
    wind = data.get("wind", {})
    weather = (data.get("weather") or [{}])[0]

    temperature_c = kelvin_to_celsius(main.get("temp", 0))
    humidity = main.get("humidity")
    wind_kmh = mps_to_kmh(wind.get("speed", 0))

    # precipitation (check 'rain' for last 1h)
    rain_1h = 0.0
    if "rain" in data and isinstance(data["rain"], dict):
        rain_1h = data["rain"].get("1h", 0.0)

    # Note: OpenWeatherMap has a separate Air Pollution API for AQI (not used here by default)
    normalized = {
        "temperature_c": round(temperature_c, 2),
        "humidity": humidity,
        "wind_kmh": round(wind_kmh, 2),
        "weather_main": weather.get("main"),
        "weather_desc": weather.get("description"),
        "rain_1h_mm": rain_1h,
        "raw": data
    }
    return normalized


---

File: alert_engine.py

# alert_engine.py
from typing import Dict, List
from config import THRESHOLDS

def evaluate_conditions(weather: Dict) -> List[Dict]:
    """
    Check normalized weather dict against thresholds and return list of alerts.
    Each alert is a dict: {"type": "High Temp", "message": "...", "level": "WARNING"}
    """
    alerts = []

    temp = weather.get("temperature_c")
    if temp is not None:
        if temp >= THRESHOLDS["high_temp_c"]:
            alerts.append({"type": "High Temperature",
                           "message": f"High temperature detected: {temp}°C (>= {THRESHOLDS['high_temp_c']}°C)",
                           "level": "CRITICAL"})
        elif temp <= THRESHOLDS["low_temp_c"]:
            alerts.append({"type": "Low Temperature",
                           "message": f"Low temperature detected: {temp}°C (<= {THRESHOLDS['low_temp_c']}°C)",
                           "level": "WARNING"})

    wind = weather.get("wind_kmh")
    if wind is not None and wind >= THRESHOLDS["high_wind_kmh"]:
        alerts.append({"type": "High Wind",
                       "message": f"High wind speed detected: {wind} km/h (>= {THRESHOLDS['high_wind_kmh']} km/h)",
                       "level": "CRITICAL"})

    rain = weather.get("rain_1h_mm", 0.0)
    if rain >= THRESHOLDS["heavy_rain_mm"]:
        alerts.append({"type": "Heavy Rain",
                       "message": f"Heavy rainfall detected: {rain} mm in last 1 hour (>= {THRESHOLDS['heavy_rain_mm']} mm)",
                       "level": "CRITICAL"})

    # Additional checks (AQI) can be added if AQI available:
    aqi = weather.get("aqi")
    if aqi is not None and aqi >= THRESHOLDS["poor_aqi"]:
        alerts.append({"type": "Poor Air Quality",
                       "message": f"Poor Air Quality Index: {aqi} (>= {THRESHOLDS['poor_aqi']})",
                       "level": "WARNING"})

    # Generic severe weather from weather_main (e.g., Thunderstorm)
    main = (weather.get("weather_main") or "").lower()
    if main in ("thunderstorm", "tornado", "squall"):
        alerts.append({"type": "Severe Weather",
                       "message": f"Severe weather condition detected: {weather.get('weather_main')}",
                       "level": "CRITICAL"})

    return alerts


---

File: notify.py

# notify.py
import os
from datetime import datetime
from pathlib import Path
from config import LOG_FILE

def ensure_logs_dir():
    p = Path(LOG_FILE).parent
    p.mkdir(parents=True, exist_ok=True)

def show_console_alerts(alerts, weather, city):
    """
    Print alerts to console in a readable format.
    """
    now = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    header = f"\n[{now}] Weather update for {city}\n"
    header += f"Temp: {weather.get('temperature_c')}°C | Humidity: {weather.get('humidity')}% | Wind: {weather.get('wind_kmh')} km/h\n"
    print(header)

    if not alerts:
        print("✅ No critical alerts. Weather looks normal.\n")
    else:
        for a in alerts:
            level = a.get("level", "INFO")
            print(f"⚠ [{level}] {a['type']}: {a['message']}")
        print("")

def log_alerts(alerts, weather, city):
    """
    Append alerts (or normal status) to LOG_FILE.
    """
    ensure_logs_dir()
    now = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    with open(LOG_FILE, "a", encoding="utf-8") as f:
        f.write(f"[{now}] City={city} Temp={weather.get('temperature_c')}C Humidity={weather.get('humidity')}% Wind={weather.get('wind_kmh')}km/h\n")
        if not alerts:
            f.write("No alerts.\n\n")
        else:
            for a in alerts:
                f.write(f"ALERT: [{a.get('level')}] {a.get('type')} - {a.get('message')}\n")
            f.write("\n")


---

File: utils.py

# utils.py
import time

def pretty_print_weather(weather):
    lines = [
        f"Temperature: {weather.get('temperature_c')} °C",
        f"Humidity: {weather.get('humidity')} %",
        f"Wind Speed: {weather.get('wind_kmh')} km/h",
        f"Weather: {weather.get('weather_desc')}"
    ]
    return "\n".join(lines)

def wait_seconds(seconds):
    try:
        time.sleep(seconds)
    except KeyboardInterrupt:
        print("\nInterrupted by user.")
        raise


---

File: main.py

# main.py
import argparse
from fetcher import fetch_weather_for_city
from alert_engine import evaluate_conditions
from notify import show_console_alerts, log_alerts
from config import DEFAULT_CITY, UPDATE_INTERVAL_SECONDS
from utils import pretty_print_weather, wait_seconds

def run_once(city):
    weather = fetch_weather_for_city(city)
    if weather is None:
        print("Failed to fetch weather data. Check network/API key.")
        return
    alerts = evaluate_conditions(weather)
    show_console_alerts(alerts, weather, city)
    log_alerts(alerts, weather, city)

def main():
    parser = argparse.ArgumentParser(description="Weather Alert System - Python")
    parser.add_argument("--city", "-c", default=DEFAULT_CITY, help="City name (e.g., 'Mumbai,IN')")
    parser.add_argument("--once", action="store_true", help="Fetch once and exit")
    parser.add_argument("--interval", "-i", type=int, default=UPDATE_INTERVAL_SECONDS, help="Polling interval in seconds")
    args = parser.parse_args()

    city = args.city
    if args.once:
        run_once(city)
        return

    print(f"Starting Weather Alert System for {city}. Polling every {args.interval} seconds. Ctrl+C to stop.\n")
    try:
        while True:
            run_once(city)
            wait_seconds(args.interval)
    except KeyboardInterrupt:
        print("\nExiting. Goodbye!")

if _name_ == "_main_":
    main()


---

File: requirements.txt

requests>=2.28


---

Optional: .env (not a code file, but helpful)

OWM_API_KEY=your_real_openweathermap_api_key_here
CITY=Mumbai,IN


---

2) README.md

File: README.md

# Weather Alert System (Python)

A compact Python-based Weather Alert System that fetches real-time weather data and raises alerts when specified thresholds are crossed (high temperature, heavy rain, high wind, etc.).

## Features
- Fetches current weather via OpenWeatherMap API.
- Evaluates weather against configurable thresholds.
- Console notification and persistent alert logging.
- CLI: run once or run continuously at interval.
- Modular structure for easy extension (email/SMS, AQI, GUI).

## Requirements
- Python 3.8+
- requests library

## Installation
1. Clone or copy the project folder:
   bash
   git clone <your-repo-url> weather-alert-system
   cd weather-alert-system

2. (Optional) Create a virtual environment:

python -m venv venv
source venv/bin/activate   # on Windows: venv\Scripts\activate


3. Install dependencies:

pip install -r requirements.txt


4. Set environment variables or edit config.py:

OWM_API_KEY — get from https://openweathermap.org/

CITY — e.g., Mumbai,IN


You can also create a .env file and load it with your preferred method, or export env var:

export OWM_API_KEY="your_api_key"
export CITY="Mumbai,IN"



Usage

Run once:

python main.py --once --city "Mumbai,IN"

Run continuously (default interval 300s):

python main.py --city "Mumbai,IN"

Change polling interval:

python main.py --city "Mumbai,IN" --interval 120


Configuration

Edit config.py to change thresholds, logging path, and default city.

Logs

Alerts and regular updates are appended to logs/alerts.txt.

Extending

Add email/SMS notifications (use notify.py to send).

Add AQI by calling OpenWeatherMap Air Pollution API.

Create a GUI (Tkinter) or web dashboard (Flask/FastAPI + React).


License

This project is for academic use. Adapt and extend as needed.

---

# 3) statement.md

**File: `statement.md`**
markdown
# Project Statement

## Project Title
Weather Alert System (Python)

## Problem Statement
Users often don't receive timely, actionable warnings about sudden severe weather (heavy rain, storms, heatwaves, extremely high winds, poor air quality). Raw weather information is not always sufficient for quick decision-making.

## Scope of the Project
- Fetch real-time weather for a user-specified city.
- Evaluate weather conditions against pre-defined thresholds.
- Display alerts on console and log them.
- Provide a modular codebase that can be extended for email/SMS or GUI.

## Target Users
- General public who want simple alerts for local weather
- Farmers and outdoor workers
- School/office administrators responsible for safety
- Developers learning API integration and alerting systems

## High-level Features
- Weather fetching (API integration)
- Alert evaluation module (threshold checks)
- Notification & logging (console + file)


---

4) How to run locally 

1. Put your real API key in OWM_API_KEY environment variable or edit config.py.


2. Install dependencies: pip install -r requirements.txt


3. Run python main.py --city "YourCity,COUNTRYCODE" or python main.py --once --city "YourCity,IN"
