# Full-Stack Notes App (React + Django + MySQL + Nginx on AWS EC2)

**Author:** Eshant Sharma ([eshantsharma001](https://github.com{USER}{USER}))

A containerized, multi-tier Notes web application built with **React**, **Django REST Framework**, and **MySQL**, served behind an **Nginx** reverse proxy and deployed on **AWS EC2** using **Docker Compose**.

> **Deployment Note:** The live AWS EC2 instance was terminated after deployment verification to stay within AWS Free Tier limits. Screenshots below showcase the live running application, active Docker containers, and AWS infrastructure health checks.

---

## Application Preview

![Notes App Running on AWS](./screenshots/Noteapp.png)

---

## Architecture & Tech Stack

- **Frontend:** React (`mynotes/build` compiled static SPA served via Django/WhiteNoise)
- **Backend API:** Python 3.9, Django 4.1, Django REST Framework, Gunicorn WSGI server
- **Database:** MySQL (`db_cont`) with persistent Docker volume (`mysql-data`) and automated healthchecks
- **Reverse Proxy:** Nginx (`1.23.3-alpine`) routing external HTTP traffic (Port `80`) to Django/Gunicorn (Port `8000`)
- **Cloud & DevOps:** Docker, Docker Compose, AWS EC2 (Ubuntu)

### Container Architecture

```text
Client (Port 80) ──▶ Nginx (nginx_cont) ──▶ Django + Gunicorn (django_cont:8000) ──▶ MySQL (db_cont:3306)
```

---

## AWS EC2 & Docker Deployment Proof

### 1. Active Multi-Container Runtime (`docker ps`)
All three services (`nginx_cont`, `django_cont`, and `db_cont`) running cleanly with passing healthchecks:

![Docker Containers Running](./screenshots/Dockerps.png)

### 2. AWS Infrastructure Status Checks

![AWS EC2 Status Checks](./screenshots/statuscheck.png)

---

## Run Locally with Docker

1. **Clone the repository:**
   ```bash
   git clone https://github.com{USER}/django-notes-app.git{USER}/django-notes-app.git
   cd django-notes-app
   ```

2. **Create the external Docker network and volume:**
   ```bash
   docker network create notes-app
   docker volume create mysql-data
   ```

3. **Create a `.env` file in the root directory:**
   ```env
   SECRET_KEY=your_django_secret_key
   DEBUG=False
   DB_NAME=test_db
   DB_USER=root
   DB_PASSWORD=root
   DB_HOST=db
   DB_PORT=3306
   ```

4. **Build and launch the stack:**
   ```bash
   docker compose up --build -d
   ```

5. **Open in browser:** `http://localhost`
