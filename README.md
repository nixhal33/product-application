# 🛒 Product Application

A full-stack product management web application built with a **microservice-oriented architecture** using Docker. Each service runs independently — if one goes down, the rest keep running.

---

## 🏗️ Architecture Overview

```
┌─────────────────┐     ┌─────────────────┐
│   Frontend      │     │   phpMyAdmin    │
│  React (Nginx)  │     │   DB UI         │
│  Port: 82       │     │  Port: 8082     │
└────────┬────────┘     └────────┬────────┘
         │                       │
         ▼                       ▼
┌─────────────────┐     ┌─────────────────┐
│   Backend       │────▶│   MySQL DB      │
│  Spring Boot    │     │  Database:      │
│  Port: 8080     │     │  products       │
└─────────────────┘     └─────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React + Nginx |
| Backend | Spring Boot (Java 17) |
| Database | MySQL 8 |
| DB UI | phpMyAdmin |
| Containerization | Docker + Docker Compose |

---

## 📁 Project Structure

```
product-application/
├── frontend/
│   ├── Dockerfile
│   └── src/
├── backend/
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/
├── mysql_data/          # Auto-generated, MySQL volume mount
├── docker-compose.yml
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Docker & Docker Compose installed

### Run the application

```bash
git clone https://github.com/nixhal33/product-application.git
cd product-application
docker compose up --build -d
```

### Access the services

| Service | URL |
|---|---|
| Frontend | http://localhost:82 |
| Backend API | http://localhost:8080 |
| phpMyAdmin | http://localhost:8082 |

---

## ⚙️ Environment Variables

### Backend
| Variable | Value |
|---|---|
| `SPRING_DATASOURCE_URL` | `jdbc:mysql://mysqldb:3306/products` |
| `SPRING_DATASOURCE_USERNAME` | `productuser` |
| `SPRING_DATASOURCE_PASSWORD` | `productpass123` |

### MySQL
| Variable | Value |
|---|---|
| `MYSQL_DATABASE` | `products` |
| `MYSQL_USER` | `productuser` |
| `MYSQL_PASSWORD` | `productpass123` |
| `MYSQL_ROOT_PASSWORD` | `root123` |

### phpMyAdmin
| Variable | Value |
|---|---|
| `PMA_HOST` | `mysqldb` |
| `PMA_PORT` | `3306` |

---

## 🐳 Services

### `mysqldb` — Database
- Image: `mysql:8`
- Database: `products`
- Data is persisted in `./mysql_data` volume — **database survives even if other services go down**

### `backend` — Spring Boot API
- Built from `./backend/Dockerfile`
- Runs on port `8080`
- Connects to MySQL via internal Docker network
- Depends on `mysqldb`

### `frontend` — React Web App
- Built from `./frontend/Dockerfile`
- Served via Nginx on port `82`
- Depends on `backend`

### `phpmyadmin` — Database UI
- Image: `phpmyadmin:latest`
- Accessible at port `8082`
- Connects directly to `mysqldb`

---

## 🔄 Useful Commands

```bash
# Start all services
docker compose up --build -d

# Stop all services
docker compose down

# View logs
docker compose logs -f

# View logs for a specific service
docker compose logs -f backend

# Rebuild a specific service
docker compose up --build --force-recreate backend -d
```

---

## 💡 Design Decision

Although this runs as a single `docker-compose.yml`, each service is designed to be **independent**:
- MySQL data is volume-mounted locally (`./mysql_data`) — DB data is never lost even if the container goes down
- Frontend, Backend, and DB UI are separate containers — one crashing doesn't affect the others
- Services communicate over Docker's internal network by service name (e.g. `mysqldb`, `backend`)

---

## 👤 Author

**Nischal Koirala (nixhal33)** — [GitHub](https://github.com/nixhal33/product-application)
