# DevPulse 📊

### Real-Time GitHub Developer Analytics Dashboard

---

## 🚀 Overview

DevPulse is a full-stack analytics platform that takes any GitHub username and generates a complete developer profile including language breakdown, repository insights, commit activity, and a calculated Developer Score.

The platform helps recruiters, students, developers, and hiring managers quickly understand coding activity and technical strengths through visual analytics.

---

## 🎯 Problem It Solves

Analyzing a developer's GitHub profile manually takes time and effort.

DevPulse automates this process by collecting GitHub data, processing it through an analytics engine, and displaying meaningful insights through an interactive dashboard.

---

## ✨ Features

* 🔍 Search any GitHub username
* 🥧 Programming language breakdown visualization
* ⭐ Top repositories by stars and activity
* 📅 Commit activity analysis
* 🏆 Developer Score calculation
* ⚡ MySQL caching for faster repeated lookups
* 📊 Interactive analytics dashboard
* 🔄 Integration with GitHub REST API

---

## 🛠️ Tech Stack

| Layer            | Technology            |
| ---------------- | --------------------- |
| Backend          | Java Spring Boot 3    |
| Analytics Engine | Python Flask + Pandas |
| Frontend         | React.js + Recharts   |
| Database         | MySQL                 |
| External API     | GitHub REST API       |
| Version Control  | Git & GitHub          |

---

## 🏗️ Project Structure

```text
devpulse/
├── backend/
│   ├── src/main/java/
│   │   ├── controller/      # REST endpoints
│   │   ├── service/         # GitHub API calls
│   │   ├── model/           # User and Repository entities
│   │   └── repository/      # Database access layer
│   └── pom.xml
│
├── analytics-service/
│   ├── scorer.py            # Developer score calculation
│   ├── app.py               # Flask API
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── components/      # Charts, cards, search components
│   │   └── pages/           # Dashboard pages
│   └── package.json
│
└── README.md
```

---

## ⚙️ How It Works

1. User enters a GitHub username.
2. Spring Boot backend calls the GitHub REST API.
3. Repository, language, and activity data are collected.
4. Data is sent to the Python analytics service.
5. Developer Score is calculated.
6. Results are stored in MySQL.
7. React dashboard displays charts and insights.

---

## 🔑 GitHub API

Base Endpoint:

```text
https://api.github.com/users/{username}
```

Benefits:

* Free to use
* Public GitHub data
* Supports authentication tokens
* Up to 5000 requests/hour with token authentication

---

## 🚦 Current Status

🚧 In Development

Planned Modules:

* GitHub User Search
* Repository Analytics
* Language Statistics
* Developer Score Engine
* Interactive Dashboard
* Database Caching
* Deployment Support

---

## 📸 Screenshots

Coming Soon

---

## 👨‍💻 Author

Ravuri Vinay

B.Tech CSE-AIML

GitHub:
https://github.com/Vinay-ravuri