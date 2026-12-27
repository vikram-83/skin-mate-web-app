# 🧴 SkinMate AI — Intelligent Skincare Analysis & Consultation Platform

<div align="center">

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://skin-mate-web-app.vercel.app/)
[![GitHub Repo](https://img.shields.io/badge/GitHub-vikram--83-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/vikram-83/skin-mate-web-app)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

**An AI-powered full-stack web application that analyzes skin conditions, delivers personalized skincare routines, and provides real-time AI skincare consultations.**

[🌐 View Live Deployment](https://skin-mate-web-app.vercel.app/) · [🐞 Report Bug](https://github.com/vikram-83/skin-mate-web-app/issues) · [✨ Request Feature](https://github.com/vikram-83/skin-mate-web-app/issues)

</div>

---

## 📖 Table of Contents
- [🎯 Problem Statement & Solution](#-problem-statement--solution)
- [✨ Key Features](#-key-features)
- [🛠️ Tech Stack & Tools](#️-tech-stack--tools)
- [📂 Project Structure](#-project-structure)
- [⚙️ How to Run Locally](#️-how-to-run-locally)
- [🚀 Deployment Architecture](#-deployment-architecture)
- [👨‍💻 Author](#-author)

---

## 🎯 Problem Statement & Solution

### The Problem
Many individuals struggle to identify their exact skin type and underlying skin concerns (such as acne, dryness, hyperpigmentation, or sensitivity). Buying skincare products through trial and error often leads to wasted money, skin irritation, and delayed dermatological care—especially when quick, accessible preliminary guidance is unavailable.

### How SkinMate AI Solves It
**SkinMate AI** bridges the gap between everyday skincare confusion and structured, data-driven recommendations:
1. **Instant Assessment:** Users log in and submit their skin parameters or facial scan data to receive automated skin-type classification and condition analysis.
2. **Actionable Results:** Instead of generic advice, the platform generates a structured morning/evening routine and ingredient suggestions tailored to the user's diagnostic results.
3. **24/7 AI Skincare Assistant:** An integrated interactive chatbot answers follow-up questions about ingredients, product compatibility, and daily routines in real time.
4. **Progress Tracking:** A personal user dashboard stores past skin analysis results so users can monitor improvements over time.

---

## ✨ Key Features

- 🔐 **Secure User Authentication:** Complete user registration and login system (`register.html` & `login.html`) with protected user sessions.
- 📊 **Interactive User Dashboard:** Centralized hub (`dashboard.html`) displaying user profile details, recent skin assessments, and quick navigation.
- 🧠 **AI Skin Analysis & Diagnostic Results:** Automated evaluation engine that processes user inputs and renders clear, structured reports (`result.html`).
- 💬 **Real-Time AI Skincare Chatbot:** Dedicated conversational assistant (`chatbot.html`) capable of answering skincare queries, explaining active ingredients, and suggesting routines.
- 📱 **Fully Responsive UI:** Clean, modern interface built for seamless browsing across desktop, tablet, and mobile devices.
- 🌐 **Cloud-Connected Architecture:** Decoupled frontend hosted on **Vercel** communicating seamlessly with a RESTful backend hosted on **Render**.

---

## 🛠️ Tech Stack & Tools

### Frontend
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript_(ES6+)-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

### Backend & Database
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

### Deployment & Development Tools
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

---

## 📂 Project Structure

```text
skin-mate-web-app/
├── client/                  # Frontend static & dynamic web pages
│   ├── css/                 # Custom stylesheets and responsive layouts
│   ├── js/                  # Client-side logic, API calls, and DOM manipulation
│   ├── index.html           # Landing page & feature overview
│   ├── login.html           # User authentication (Sign In)
│   ├── register.html        # New user registration (Sign Up)
│   ├── dashboard.html       # Main user dashboard & skin analysis hub
│   ├── result.html          # Detailed skin diagnosis & routine recommendations
│   └── chatbot.html         # Interactive AI skincare assistant interface
├── server/                  # Backend REST API, authentication & AI logic
│   ├── models/              # MongoDB Mongoose schemas
│   ├── routes/              # Express API endpoints
│   └── server.js            # Entry point for the backend server
└── README.md                # Project documentation
```
git clone [https://github.com/vikram-83/skin-mate-web-app.git](https://github.com/vikram-83/skin-mate-web-app.git)
cd skin-mate-web-app

cd server
npm install

PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
AI_API_KEY=your_ai_service_api_key

npm start

Run the Frontend Client
cd ../client
👨‍💻 Author
Vikram Chaudhari

GitHub: @vikram-83

LinkedIn: @https://www.linkedin.com/in/vikram-chaudhari-g101/
