## 🏗️ System Architecture

The application is orchestrated using **Docker Compose**, separating concerns into two main services:

* **Frontend (React):** Served via Nginx on port `3000`.
* **Backend (Flask):** API handling image processing, ZIP generation, and MJPEG streaming on port `5000`.
* **Persistent Storage:** A Docker named volume (`processed_data`) ensures fast I/O and shared data access between services.


---

## 🚀 Quick Start

### 1. Prerequisites
Ensure you have installed and running.
Install 
1. [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows/Mac) or Docker Engine (Linux).
2. Docker Compose (included with Docker Desktop).

### 2. Launch the Application
Navigate to the project root (where `docker-compose.yml` is located) and run:

```bash
docker compose up -d
```

### 3. Access the App
Frontend UI: http://localhost:3000

#### 4.️ Common Commands

| Task           | Command |
|----------------| ------------ |
| Start Services | docker compose up -d |
| View Live Logs | docker compose logs -f |
| Rebuild After Code Changes | docker compose up --build |
| Stop Services | docker compose stop | 
| Complete Reset (Wipe Data) | docker compose down -v |
