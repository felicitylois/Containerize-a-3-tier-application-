# Containerize-a-3-tier-application-
In this project, I demonstrate how to containerize and deploy a 3-tier application using Docker and Docker Compose. The application consists of:

- Frontend (Presentation Layer)
- Backend (Application Layer)
- Database (Data Layer)

The goal is to package each component into containers, enable communication between them, and create a scalable, portable environment.

## Architecture

Client → Frontend (React/HTML) → Backend (Node.js/Flask) → Database (MySQL/PostgreSQL)

Each layer runs in its own container and communicates over a Docker network.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/89d1872c-fd40-4271-994a-ba727b63f9ad" />

## Tech Stack

- Frontend: React.js or simple HTML/CSS
- Backend: Node.js (Express) or Python (Flask)
- Database: MySQL or PostgreSQL
- Containerization: Docker
- Orchestration: Docker Compose

## Step 1: Project Structure
```
project-root/
│── frontend/
│   └── Dockerfile
│── backend/
│   └── Dockerfile
│── database/
│── docker-compose.yml
```

## Step 2: Backend Setup

### Example (Node.js Express)

Create `server.js`:

```
const express = require('express');
const app = express();
const PORT = 5000;

app.get('/', (req, res) => {
    res.send('Backend is running');
});

app.listen(PORT, () => console.log(`Server running on ${PORT}`));
```

Create package.json:
```

{
  "name": "backend",
  "version": "1.0.0",
  "main": "server.js",
  "dependencies": {
    "express": "^4.18.2"
  }
}
```
Backend Dockerfile
```
FROM node:18
WORKDIR /app
COPY package.json .
RUN npm install
COPY . .
EXPOSE 5000
CMD ["node", "server.js"]
```

## Step 3: Frontend Setup (React)

Example API call (inside React app):
```
fetch('http://localhost:5000/tasks')
  .then(res => res.json())
  .then(data => console.log(data));
```

Frontend Dockerfile
```
FROM node:18 as build
WORKDIR /app
COPY . .
RUN npm install && npm run build

FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
```

## Step 4: Docker Compose Setup
```
Create docker-compose.yml:
version: '3.8'

services:
  frontend:
    build: ./frontend
    ports:
      - "3000:80"
    depends_on:
      - backend

  backend:
    build: ./backend
    ports:
      - "5000:5000"
    depends_on:
      - db

  db:
    image: mongo:6
    ports:
      - "27017:27017"
```

## Step 5: Run the Application
```
docker-compose up --build
```
Access the app:

Frontend → http://localhost:3000
Backend → http://localhost:5000/tasks
