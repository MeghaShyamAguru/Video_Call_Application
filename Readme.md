# 🚀 Video Call Application

A real-time video calling web application that enables users to connect seamlessly through one-on-one or group video calls. The platform provides an intuitive interface for initiating and joining meetings, along with interactive communication during sessions.

The application supports secure user authentication using Google OAuth, ensuring a smooth and reliable login experience.

---

## ✨ Features

* 🎥 Real-time video and audio communication
* 👥 One-to-one and group video calls
* 🔐 Google Authentication (OAuth 2.0)
* 💬 In-call interaction support
* ⚡ Low-latency communication using WebRTC
* 🎨 Clean and responsive UI inspired by modern meeting platforms

---

## 🛠️ Tech Stack

* **Frontend:** HTML, CSS, JavaScript
* **Backend:** Node.js, Express.js
* **Real-time Communication:** WebRTC, Socket.io, PeerJS
* **Authentication:** Google OAuth 2.0

---

## 📌 Project Overview

This project demonstrates the implementation of real-time peer-to-peer communication using WebRTC along with a signaling server powered by Socket.io. It replicates the core functionality of modern video conferencing platforms while maintaining simplicity and performance.

---

## ⚙️ How to Run Locally

1. Clone the repository

```
git clone https://github.com/your-username/video-call-app.git
```

2. Navigate to project folder

```
cd video-call-app
```

3. Install dependencies

```
npm install
```

4. Create `.env` file and add:

```
GOOGLE_CLIENT_ID=your_client_id  
GOOGLE_CLIENT_SECRET=your_client_secret  
```

5. Run the server

```
node server.js
```

6. Open in browser

```
http://localhost:5000
```

---
