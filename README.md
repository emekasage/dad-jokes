# Dad Joke Dashboard

---

## 🚀 Overview

A multi-container application that displays dad jokes from a simple html page using Docker Compose where one container fetches the jokes and another serves them.

┌─────────────────┐         ┌─────────────────┐
│     updater     │         │      nginx      │
│     (bash)      │         │                 │
│                 │         │                 │
│  fetch jokes    │         │   serve HTML    │
│  write HTML ────┼────────▶│                 │
└─────────────────┘         └─────────────────┘
         │                          │
         └──────── /html ───────────┘
              (shared volume) 

---

## 🧱 Architecture
- **updater**: Bash container that fetches dad jokes from an API every 30 seconds
- **nginx**: Serves the generated HTML page
- **shared volume**: Both containers access the same `/html` directory

---

## 🐳 Tech Stack
- Docker / Docker Compose
- Nginx (unprivileged)
- Shared volumes
- Healthchecks

---

## ⚙️  Features
- Multi-container architecture
- Non-root containers for security
- Shared volume between services
- Healthcheck for service monitoring
- Init container for permissions

### How To Run It

##### Start both containers
docker compose up -d

##### View logs
docker compose logs -f

#### Check running containers
docker compose ps

Open [http://localhost:8080](http://localhost:8080 "http://localhost:8080") in your browser. Refresh after 30 seconds to see a new joke.
