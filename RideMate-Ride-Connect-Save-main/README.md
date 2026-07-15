# 🚗 RideMate — College Ride-Sharing Platform

RideMate is a full-stack ride-sharing platform designed specifically for college students. It enables verified students to offer or join rides, connect with fellow students traveling on similar routes, and share travel costs conveniently.

The platform aims to make college commuting more affordable, convenient, and collaborative by connecting students traveling along similar routes.

## ✨ Features

* 🔐 **User Authentication** — Secure user registration and login
* 🎓 **Student-Focused Platform** — Designed specifically for college students
* 🚘 **Create a Ride** — Users can offer rides by providing travel and route details
* 🔍 **Find a Ride** — Search for available rides based on travel requirements
* 🤝 **Join Rides** — Students can find and join available rides
* 💰 **Cost Sharing** — Helps students share travel expenses
* 📍 **Location & Route Support** — Route and location-based ride information
* 👤 **User Profiles** — Manage personal and ride-related information
* 📱 **Responsive Design** — Accessible across desktop and mobile devices

## 🛠️ Tech Stack

### Frontend

* React.js
* JavaScript
* HTML5
* CSS3

### Backend

* Python
* Django
* Django REST Framework
* RESTful APIs

### Database & Services

* Firebase
* Firebase Authentication

### APIs & Development Tools

* Google Maps API
* Git
* GitHub
* Postman

## 🏗️ Project Architecture

RideMate follows a full-stack architecture where the React frontend communicates with the Django backend through REST APIs.

```text
User
  │
  ▼
React.js Frontend
  │
  │  HTTP / REST API Requests
  ▼
Django Backend
  │
  ├── Business Logic
  ├── API Endpoints
  └── Data Processing
  │
  ▼
Firebase / Database Services
  │
  ▼
External Services
(Google Maps API)
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd RideMate
```

### 2. Install Frontend Dependencies

Navigate to the frontend directory:

```bash
cd frontend
npm install
```

Start the React development server:

```bash
npm run dev
```

### 3. Set Up the Django Backend

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux/macOS:**

```bash
source venv/bin/activate
```

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

Run database migrations:

```bash
python manage.py migrate
```

Start the Django development server:

```bash
python manage.py runserver
```

## 🔐 Environment Variables

Configure the required environment variables for Firebase, Google Maps API, and other services used by the application.

> ⚠️ Never commit API keys, passwords, Firebase credentials, secret keys, or other sensitive information to GitHub.

Make sure sensitive files are included in `.gitignore`.

## 📂 Project Structure

```text
RideMate/
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── manage.py
│   ├── requirements.txt
│   └── <django-apps>/
│
└── README.md
```

> The exact folder structure may vary depending on the current project implementation.

## 🎯 Project Objective

The main objective of RideMate is to address common transportation challenges faced by college students, including:

* High individual travel costs
* Difficulty finding students traveling along similar routes
* Lack of a dedicated student-focused ride-sharing platform
* Inefficient utilization of available vehicle seats

RideMate provides a centralized platform where students can coordinate rides and share travel expenses.

## 🔮 Future Enhancements

* Real-time chat between users
* Live location tracking
* Advanced route matching
* Ride request and approval system
* Ratings and reviews
* Push notifications
* Payment integration
* Emergency and safety features
* Enhanced student verification

## 👨‍💻 Developer

**Pratyansh Singh**

Developed as a full-stack software development project focused on solving transportation and ride-sharing challenges for college students.

## ⚠️ Usage Notice

This project was developed for educational and portfolio purposes. The source code is publicly available for viewing and learning purposes.

Please do not present this project or its source code as your own original work.

---

⭐ If you find this project useful, consider giving the repository a star.
