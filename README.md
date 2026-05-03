# SecureLink — Phishing URL Detection System

## 📌 Overview

**SecureLink** is an interactive phishing URL detection system designed to analyze suspicious links and classify them as **Safe**, **Suspicious**, or **Risky** using multiple security checks and heuristics.

The system provides:

* Real‑time URL safety analysis
* Trust score generation
* Screenshot preview of webpages
* Domain intelligence checks
* Admin analytics dashboard
* Browser extension support

This project was developed as a **B.Tech Computer Science Final Year Project**.

---

## 🚀 Features

* 🔍 URL structure analysis
* 🌐 Domain reputation checks
* 🔐 SSL certificate validation
* 📸 Live webpage screenshot preview
* ⚠️ Risky keyword detection
* 🌎 Trusted & risky TLD detection
* 🔁 Redirect tracking
* 🧠 Trust score calculation engine
* 📊 Admin dashboard with scan analytics
* 🧩 Chrome extension integration
* 🎨 Modern responsive UI using SvelteKit + Tailwind CSS

---

## 🏗️ System Architecture

SecureLink follows a modular architecture:

Frontend:

* SvelteKit
* Tailwind CSS

Backend:

* Go (Golang)
* REST API services

Additional Components:

* Screenshot service
* Analyzer modules
* Threat intelligence checks
* Cache layer

---

## 📂 Project Structure

```
SecureLink/
 ├── server/                 # Backend services (Go)
 ├── web/
 │   ├── website/            # Frontend (SvelteKit)
 │   └── chrome-extension/   # Browser extension
 ├── docs/                   # Documentation files
 └── docker/                 # Deployment configs
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone Repository

```
git clone https://github.com/aryantomar0502/SecureLink.git
cd SecureLink
```

### 2️⃣ Run Backend

```
cd server
make run
```

### 3️⃣ Run Frontend

```
cd web/website
npm install
npm run dev
```

Frontend runs at:

```
http://localhost:5173
```

Backend runs at:

```
http://localhost:8080
```

---

## 📊 How It Works

1. User enters a URL
2. Frontend sends request to backend API
3. Backend performs phishing detection checks
4. Analyzer modules evaluate risk indicators
5. Trust score is generated
6. Screenshot preview captured
7. Final verdict displayed to user

---

## 🧪 Detection Parameters Used

SecureLink evaluates URLs based on:

* URL length
* Suspicious keywords
* Subdomain depth
* SSL certificate presence
* Domain age & WHOIS data
* Redirect behavior
* Risky TLD detection
* IP address usage in URL
* Punycode detection
* Domain reputation signals

---

## 📸 Admin Dashboard

Admin panel provides:

* Scan statistics
* Cache monitoring
* Error tracking
* Recent scans history
* Domain analytics

Access:

```
/admin
```

---

## 🧩 Chrome Extension Support

SecureLink includes a browser extension that:

* Detects suspicious links
* Provides instant safety feedback
* Prevents phishing attempts

Located inside:

```
web/chrome-extension/
```

---

## 📚 Technologies Used

Frontend:

* SvelteKit
* Tailwind CSS
* TypeScript

Backend:

* Golang

Other Tools:

* Docker
* REST APIs
* Threat Intelligence Services

---

## 🎯 Project Objectives

* Detect phishing URLs efficiently
* Provide real‑time safety feedback
* Improve user awareness against cyber threats
* Build an extensible modular detection engine

---

## 👨‍💻 Author

**Aryan Tomar**
B.Tech Computer Science Engineering

---

## 📄 License

This project is developed for academic and educational purposes.
