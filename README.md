# ESP32 UDP Robot Dashboard

This project provides a real-time robot status dashboard that receives telemetry from multiple ESP32-C3 robots via UDP over Wi-Fi and displays live data through a Flask-based web interface.

## Overview

Each robot is equipped with a Xiao ESP32-C3 microcontroller and transmits telemetry data (such as battery level and orientation) over UDP. The Flask backend listens for these packets, stores the latest data per robot, and serves it to a web dashboard via a simple API.

This is designed for fast, lightweight robot monitoring in local network environments where low latency is preferred over guaranteed delivery.

## Features

- Receives and parses JSON packets from multiple ESP32 robots via UDP
- Displays battery, pitch, and roll per robot
- Tracks and shows the last received timestamp for each robot
- Live-updating dashboard built with HTML and Flask
- Lightweight, beginner-friendly backend design

## Architecture
[ESP32-C3 Robot] ---> (UDP over Wi-Fi) ---> [Flask Server]
|
V
[Browser Dashboard (Polling /status)]

## Technology Stack

- ESP32-C3 (Xiao)
- Python 3.11+
- Flask
- HTML
- UDP sockets

**##Folder Structure**

esp32-udp-robot-dashboard/
├── app.py                 # Flask server + UDP listener
├── templates/
│   └── index.html         # Web dashboard UI
└── README.md

## UDP Data Format

Each robot transmits a JSON payload over UDP in the following format:

{
  "id": "BOT_001",
  "battery": 3.7,
  "pitch": -1.2,
  "roll": 0.5
}

(to be changed later)

## Future Improvements
  - Shift to Django for improved scalability, integrated database support, and better project structure.
  - Persistent data storage (CSV or database)
  - Visual indicators for battery health



