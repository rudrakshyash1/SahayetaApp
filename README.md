# 🚨 SahayetaApp – CrisisLink AI Emergency Response System

## 📌 Overview

**SahayetaApp** is a real-time emergency response system designed to improve crisis communication, coordination, and response time in hospitality and urban environments.

The platform connects **mobile users (guests)** with a **centralized command dashboard** using a cloud-based backend, enabling instant alert generation, real-time tracking, and coordinated emergency response.

---

## 🎯 Problem Statement

Emergency response in hospitality and urban environments is often hindered by delayed reporting, poor coordination, and lack of centralized visibility.
**SahayetaApp addresses these challenges through real-time crisis communication, location-based alerts, and a unified command system.**

---

## ⚙️ Key Features

### 📱 Mobile Application (Guest Side)

* 🔴 SOS emergency button
* 📍 Automatic location capture
* ⚡ Instant alert generation
* 📞 Quick actions (contacts, helpline)
* 📚 Safety resources

---

### 🖥️ Web Dashboard (Command Center)

* 📊 Live alert monitoring
* 🔄 Real-time updates (Active / In Progress / Resolved)
* 🗺️ Live map with emergency markers
* 🧑‍🚒 First responders directory
* 🚑 Vehicle dispatch system
* 📈 Analytics dashboard

---

### ☁️ Backend (Cloud)

* Firebase Firestore (real-time database)
* Instant synchronization using onSnapshot listeners
* Stores alerts, locations, and status

---

### 🗺️ Map Integration

* Google Maps API
* Real-time location tracking
* Marker-based visualization of incidents

---

## 🔄 System Workflow

1. User presses **SOS button**
2. Location is captured (latitude & longitude)
3. Alert is stored in **Firebase Firestore**
4. Dashboard receives real-time update
5. Alert appears on:

   * Alert list
   * Live map
6. Staff assigns responders
7. Status updated:

   * Active → In Progress → Resolved

---

## 🧩 Architecture

```plaintext
📱 Mobile App (React Native - Expo)
        ↓
☁️ Firebase Firestore (Realtime DB)
        ↓
🖥️ Web Dashboard (React + Vite)
        ↓
🗺️ Google Maps API (Visualization)
```

---

## 🌐 Live Demo

### 🖥️ Web Dashboard

👉 https://sahayeta-app.vercel.app/

### 📱 Mobile App (Live Demo)

[Try SahayetaApp in your browser](https://sahayeta-mobile-rudraksh.vercel.app/)

No installation required. This demo does not transmit alerts or contact emergency services.

### 📱 Android preview

[Open Android builds](https://github.com/rudrakshyash1/SahayetaApp/actions/workflows/android-preview.yml)

Sign in to GitHub, open a successful run, and download **Sahayeta-Android** from Artifacts. Extract the ZIP to find `Sahayeta-preview.apk`. The test build uses the Expo template debug key and runs independently of Expo Go. It is for ARM Android phones and is unsuitable for store release.

This demo does not send SOS alerts or contact responders. It uses a separate package, `com.rudrakshyash1.sahayeta`, so it can coexist with the original app.

Repository maintainers can select **Run workflow** on `main` to build a fresh APK when the artifact expires or the app changes.

---

## 🛠️ Tech Stack

| Layer         | Technology                  |
| ------------- | --------------------------- |
| Mobile App    | React Native (Expo)         |
| Web Dashboard | React + Vite + Tailwind CSS |
| Backend       | Firebase Firestore          |
| Maps          | Google Maps API             |
| Hosting       | Vercel                      |
| Realtime Sync | Firestore onSnapshot        |

---

## 🚀 Installation & Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/rudrakshyash1/SahayetaApp.git
cd SahayetaApp
```

---

### 2️⃣ Setup Web Dashboard

```bash
cd web-dashboard
npm install
npm run dev
```

---

### 3️⃣ Setup Mobile App

```bash
cd mobile-app
npm install
npm start
```

Scan the QR code with an Expo Go client compatible with SDK 54.

For a separate Expo-hosted build, run these commands from `mobile-app` in your own terminal. Check that `whoami` shows your Expo account before creating the new project.

```bash
npx eas-cli@latest login
npx eas-cli@latest whoami
npx eas-cli@latest init
npx eas-cli@latest build --platform android --profile preview
```

Commit the new project ID in `app.json` after linking. Keep account tokens and signing credentials private.

---

## 🔑 Environment Variables

Create `.env` file in `web-dashboard`:

```env
VITE_FIREBASE_API_KEY=your_key
VITE_FIREBASE_AUTH_DOMAIN=your_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_GOOGLE_MAPS_API_KEY=your_maps_key
```

---

## 🧪 Demo Flow

1. Open mobile app
2. Press SOS
3. Dashboard updates instantly
4. Map shows alert location
5. Assign responder
6. Mark as resolved

---

## 💡 Unique Highlights

* ⚡ Real-time alert system
* 🗺️ Live map visualization
* 📡 Cloud-based synchronization
* 🧑‍🚒 Emergency responder management
* 🚑 Vehicle dispatch tracking
* 📊 Interactive dashboard

---

## 🏆 Future Improvements

* 🤖 AI-based emergency classification
* 📡 Offline mesh communication
* 🔔 Push notifications
* 🧠 Predictive response optimization

---

## Maintainer and credits

**Rudraksh Singh** maintains this version and its Android builds.

Original project by **Dhruv Parashar**.
Engineering Student | Developer

---

## 📜 License

This project is open-source and available under the MIT License.

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
