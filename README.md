# QARVEX
Futuristic, voice-first automotive workshop management platform built for India's automotive ecosystem.
# QARVEX | Smart Automotive Workshop Platform 🚗⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-00F0FF?logo=python)](https://www.python.org/)
[![Flask API](https://img.shields.io/badge/Backend-Flask REST API-00E5FF)](https://flask.palletsprojects.com/)
[![Voice Engine](https://img.shields.io/badge/Voice%20AI-Web%20Speech%20en--IN-39FF14)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API)
[![Docker Ready](https://img.shields.io/badge/Docker-compose%20up-2496ED?logo=docker)](https://www.docker.com/)

> A futuristic, voice-first automotive service and workshop management platform tailored for India's automotive ecosystem. 

---

## 🌟 Key Features

* 🎙️ **Indian Voice Command HUD**: Native speech-to-text navigation, customer lookup, and service booking tuned for Indian accent variations (`en-IN`). Includes TTS audio feedback.
* 📊 **Live Operations Dashboard**: Real-time KPI counters tracking active repair bays, total registered fleet vehicles, pending payments, and overall workshop revenue.
* 🛠️ **Service Bay Management**: Lifecycle tracking for job sheets (`Requested` ➔ `Accepted` ➔ `In Progress` ➔ `Completed` ➔ `Cancelled`).
* 🚘 **Fleet & Customer Registry**: Multi-vehicle customer association with support for Indian vehicle numbering (`MH 02 CZ 4921`) across ICE, EV, and 2W/4W segments.
* 💳 **INR Settlement & Billing Ledger**: Revenue analytics and pending payment tracking formatted in Indian Rupees (₹).
* 📈 **Smart Analytics**: Interactive performance graphs displaying revenue trends, category breakdown, and popular vehicle makes.

---

## 🏗️ Tech Stack

* **Frontend**: HTML5, Modern CSS3 (Glassmorphism & Cyberpunk Theme), Vanilla JS (ES6+), Web Speech API.
* **Backend**: Python 3.10+, Flask REST API.
* **Database**: SQLite3 / SQLAlchemy ORM.
* **DevOps**: Docker, Docker Compose (Gunicorn WSGI server).

---

## 🚀 Quick Start (Local Setup)

### Option A: Using Docker Compose (Recommended)

```bash
# 1. Clone the repository
git clone [https://github.com/YOUR_USERNAME/QARVEX.git](https://github.com/YOUR_USERNAME/QARVEX.git)
cd QARVEX

# 2. Launch containerized instance
docker-compose up --build

# Access the application at http://localhost:3000
