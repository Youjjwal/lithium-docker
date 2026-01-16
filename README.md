# 🚀 Lithium Dockerized – Django Starter Project

A **production-ready Django starter project** fully containerized with **Docker & Docker Compose**.  
Built on top of the Lithium boilerplate by Will Vincent, this project is ideal for learning **Docker + Django + PostgreSQL** and for bootstrapping real-world web apps.

---

## ✨ Features

- 🐍 **Django 5.x**
- 🐳 **Docker & Docker Compose**
- 🐘 **PostgreSQL database**
- 🔐 Authentication with **django-allauth**
- 🎨 UI with **Bootstrap 5**
- 📦 Static files via **Whitenoise**
- 🧪 Debug toolbar enabled
- ⚡ Fast dependency management with **uv**
- 🔒 Secure & scalable project structure

---

## 🏗️ Tech Stack

- **Backend:** Django, Python  
- **Database:** PostgreSQL  
- **Containerization:** Docker, Docker Compose  
- **Auth:** django-allauth  
- **Styling:** Bootstrap 5  

---

## 📂 Project Structure

```text
lithium/
├── accounts/          # Custom user model
├── pages/             # Static pages
├── templates/         # HTML templates
├── static/            # Static assets
├── django_project/    # Project settings
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── manage.py
````

---

## ⚙️ Setup Instructions (Docker)

### 1️⃣ Clone the repository

```bash
git clone https://github.com/youjjwal/lithium-docker.git
cd lithium-docker
```

---

### 2️⃣ Build & start containers

```bash
DOCKER_BUILDKIT=1 docker-compose up -d --build
```

---

### 3️⃣ Run migrations

```bash
docker-compose exec web python manage.py migrate
```

---

### 4️⃣ Create superuser

```bash
docker-compose exec web python manage.py createsuperuser
```

---

### 5️⃣ Open in browser

* 🌐 App: [http://127.0.0.1:8000](http://127.0.0.1:8000)
* 🔐 Admin: [http://127.0.0.1:8000/admin](http://127.0.0.1:8000/admin)

---

## 🧪 Useful Commands

```bash
# View logs
docker-compose logs web

# Stop containers
docker-compose down

# Restart containers
docker-compose restart
```

---

## 🧠 Learning Goals

This project helped me practice:

* Dockerizing a Django application
* Multi-container setup (Web + DB)
* Debugging Docker build issues
* Git & GitHub workflow
* Writing production-ready README documentation

---

## 🚀 Future Improvements

* Add `.env` based configuration
* Production setup with **Gunicorn + Nginx**
* GitHub Actions CI/CD
* Docker Compose for production
* Environment-specific settings

---

## 🙌 Credits

* Original Project: [wsvincent/lithium](https://github.com/wsvincent/lithium)
* Maintained & Dockerized by **[@youjjwal](https://github.com/youjjwal)**

---

## ⭐ Support

If you find this project useful, give it a ⭐ on GitHub
and feel free to fork or contribute!

````

---

## ✅ Next step (important)

Run:
```bash
git add README.md
git commit -m "Add professional README with Docker setup"
git push
````
