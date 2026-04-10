# 📝 Notes App

A full-stack web app to create, view, edit, and delete notes — built with React on the frontend and Spring Boot + MongoDB on the backend.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 19, Vite, Tailwind CSS, Axios |
| Backend | Spring Boot 3.5, Java 17, Spring Web, Spring Data MongoDB |
| Database | MongoDB |

---

## 📌 Features

- User authentication (login / forgot password)
- Create, view, edit, and delete notes
- Modal-based note editor
- Persistent storage with MongoDB

---

## 📂 Project Structure

```
Crate/
├── frontend/        # React + Vite app
└── test/            # Spring Boot backend
```

---

## ⚙️ Prerequisites

Make sure you have these installed before starting:

- [Node.js](https://nodejs.org/) v18 or higher — `node -v`
- [Java 17](https://adoptium.net/) — `java -version`
- [Maven](https://maven.apache.org/) — `mvn -v` *(or use the included `mvnw` wrapper)*
- [MongoDB](https://www.mongodb.com/try/download/community) running locally on port `27017`

---

## 🚀 Setup & Running Locally

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/crate.git
cd crate/Crate
```

---

### 2. Start MongoDB

Make sure MongoDB is running locally:

```bash
# Linux / macOS
sudo systemctl start mongod

# macOS with Homebrew
brew services start mongodb-community

# Windows
net start MongoDB
```

Verify it's running:
```bash
mongosh
```

The backend connects to `mongodb://localhost:27017/userdatabase` by default.

---

### 3. Start the Backend

```bash
cd test
./mvnw spring-boot:run
```

> On Windows use `mvnw.cmd spring-boot:run`

The backend starts on **http://localhost:8080**

To verify:
```bash
curl http://localhost:8080
```

---

### 4. Start the Frontend

Open a new terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend starts on **http://localhost:5173**

Open that URL in your browser — you'll land on the login page.

---

## 🔧 Configuration

Backend config is in [`test/src/main/resources/application.properties`](test/src/main/resources/application.properties):

```properties
spring.application.name=test
spring.data.mongodb.uri=mongodb://localhost:27017/userdatabase
```

Change the MongoDB URI here if your setup is different (e.g. a remote Atlas cluster).

---

## 🧭 App Routes

| Route | Page |
|-------|------|
| `/` | Login |
| `/notes` | Notes dashboard |

---

## ❗ Common Issues

| Problem | Fix |
|---------|-----|
| `CORS error` in browser | Make sure the backend is running on port `8080` |
| `npm ERR! missing script: dev` | You're in the wrong folder — `cd frontend` first |
| `MongoServerError: connect ECONNREFUSED` | MongoDB isn't running — start it with the commands above |
| `Port 8080 already in use` | Run `lsof -ti:8080 \| xargs kill` then retry |
| `java: command not found` | Java 17 is not installed or not on your PATH |
| White screen on `/notes` | Backend is down — check the Spring Boot terminal for errors |

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution levels (Easy → Very Hard), setup tips, and PR guidelines.

Open issues are listed in [ISSUES.md](ISSUES.md) — pick one and get started!
