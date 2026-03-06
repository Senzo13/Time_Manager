<h1 align="center">⏱️ Time Manager</h1>

<p align="center">
  <strong>A full-stack time management and employee tracking platform built with Vue.js, Elixir/Phoenix, and React Native.</strong>
</p>

<p align="center">
  <a href="https://github.com/Senzo13/Time_Manager/stargazers"><img src="https://img.shields.io/github/stars/Senzo13/Time_Manager?style=for-the-badge&color=yellow" alt="Stars"></a>
  <a href="https://github.com/Senzo13/Time_Manager/issues"><img src="https://img.shields.io/github/issues/Senzo13/Time_Manager?style=for-the-badge" alt="Issues"></a>
  <a href="https://github.com/Senzo13/Time_Manager/network/members"><img src="https://img.shields.io/github/forks/Senzo13/Time_Manager?style=for-the-badge" alt="Forks"></a>
</p>

<div align="center">
  <img src="https://user-images.githubusercontent.com/52446531/204094999-5645d9ed-22d2-49d2-b112-3f0eba30706f.png" width="90%" alt="Time Manager Preview"/>
</div>

---

## 📋 About

**Time Manager** is a productivity-focused web and mobile application designed for teams and organizations to efficiently track employee working hours, manage teams, and visualize productivity through interactive charts. It provides role-based access control, real-time clock-in/clock-out functionality, and detailed analytics dashboards.

**Keywords:** time management, employee tracker, productivity tool, task tracker, team management, working hours, Vue.js app

---

## ✨ Features

- **Clock In / Clock Out** — Real-time timer to track working sessions with precision
- **Working Time Management** — Create, view, edit, and delete working time entries
- **Team Management** — Organize employees into teams and monitor team-level productivity
- **Interactive Charts & Analytics** — Visualize working hours and trends with ApexCharts dashboards
- **Role-Based Access Control** — Secure authentication with Guardian (JWT) and user roles
- **User Accounts** — Sign up, sign in, and manage personal profiles
- **Mobile App** — Cross-platform React Native (Expo) mobile companion app
- **Drag & Drop Interface** — Intuitive UI with draggable components via VueDraggable
- **Dockerized Deployment** — Full Docker Compose setup for easy deployment

---

## 🛠️ Tech Stack

| Layer        | Technology                                                                                                                                                       |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Frontend** | ![Vue.js](https://img.shields.io/badge/Vue.js_3-4FC08D?style=flat-square&logo=vue-dot-js&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Vuex](https://img.shields.io/badge/Vuex-4FC08D?style=flat-square&logo=vue-dot-js&logoColor=white) |
| **Backend**  | ![Elixir](https://img.shields.io/badge/Elixir-4B275F?style=flat-square&logo=elixir&logoColor=white) ![Phoenix](https://img.shields.io/badge/Phoenix_1.6-FD4F00?style=flat-square&logo=elixir&logoColor=white) |
| **Mobile**   | ![React Native](https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=black) ![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white) |
| **Database** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_15-4169E1?style=flat-square&logo=postgresql&logoColor=white)                                               |
| **DevOps**   | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) |
| **Auth**     | ![Guardian](https://img.shields.io/badge/Guardian_JWT-4B275F?style=flat-square&logo=elixir&logoColor=white) ![Argon2](https://img.shields.io/badge/Argon2-critical?style=flat-square) |

---

## 🚀 Getting Started

### Prerequisites

- [Docker](https://www.docker.com/) & Docker Compose
- [Node.js](https://nodejs.org/) (v16+)
- [Elixir](https://elixir-lang.org/) (~> 1.12)
- [PostgreSQL](https://www.postgresql.org/) 15

### Quick Start with Docker

```bash
# Clone the repository
git clone https://github.com/Senzo13/Time_Manager.git
cd Time_Manager

# Create a .env file with your database credentials
# (see docker-compose.yml for required variables)

# Build and run all services
docker-compose up --build
```

The web app will be available at `http://localhost:80` and the API at `http://localhost:4000`.

### Manual Setup

#### Backend (Elixir/Phoenix)

```bash
cd server/time_manager

# Install dependencies
mix deps.get

# Create and migrate the database
mix ecto.setup

# Start the Phoenix server
mix phx.server
```

#### Frontend (Vue.js)

```bash
cd app/web/time_manager

# Install dependencies
npm install

# Start the dev server
npm run dev
```

#### Mobile (React Native / Expo)

```bash
cd app/mobile/TIME_MANAGER_APP

# Install dependencies
npm install

# Start Expo
npm start
```

---

## 📁 Project Structure

```
Time_Manager/
├── app/
│   ├── web/time_manager/      # Vue.js 3 web application (Vite)
│   └── mobile/TIME_MANAGER_APP/ # React Native mobile app (Expo)
├── server/time_manager/        # Elixir/Phoenix REST API
├── docker-compose.yml          # Docker orchestration
└── README.md
```

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/my-feature`)
3. **Commit** your changes (`git commit -m "Add my feature"`)
4. **Push** to the branch (`git push origin feature/my-feature`)
5. **Open** a Pull Request

Please make sure your code follows the existing style and passes all tests before submitting.

---

## 📬 Contact

**Lorenzo** — [@Senzo13](https://github.com/Senzo13)

Project Link: [https://github.com/Senzo13/Time_Manager](https://github.com/Senzo13/Time_Manager)

---

<p align="center">If you found this project useful, please consider giving it a ⭐</p>
