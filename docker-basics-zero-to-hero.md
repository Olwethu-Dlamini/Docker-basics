# 🐳 Docker Basics — Zero to Hero
### A Real Learning Guide for Interns & Junior Developers
**Author: Olwethu Dlamini** | Plain HTML + MySQL | No Backend Required

---

> **How to use this guide:**
> Read top to bottom. Every section builds on the previous one.
> Type every command yourself — don't copy-paste. Muscle memory matters.
> The real project at the end ties everything together.

---

## ⚠️ Important Honest Note — Read This First

You're using **plain HTML** and **MySQL**. Before we go further, you need to understand one key fact:

> **A browser (HTML) cannot connect directly to a MySQL database.**

Why? Because MySQL speaks a database protocol. Browsers speak HTTP. They are different languages with no direct bridge.

So what do we do?

### The Solution for This Guide

We use **three containers**:

```
Browser
   │
   ▼
┌─────────────────────┐
│  nginx Container     │  ← Serves your HTML page (port 8080)
│  Your HTML/CSS/JS    │
└─────────────────────┘

┌─────────────────────┐
│ phpMyAdmin Container │  ← Web UI to manage your MySQL (port 8081)
│  (runs in browser)   │    No code needed. Point and click.
└─────────────────────┘
         │
         ▼
┌─────────────────────┐
│  MySQL Container     │  ← Your database (port 3306)
└─────────────────────┘
```

- Your **HTML page** is a static frontend — it shows what you build into it.
- **MySQL** holds your data.
- **phpMyAdmin** is a full database management UI that runs in Docker — you use it in the browser to create tables, insert data, run queries, everything. No code needed.

This is a real and valid Docker learning setup. Let's build it.

---

## Table of Contents

1. [What is Docker?](#1-what-is-docker)
2. [Why Docker Exists](#2-why-docker-exists)
3. [The Consistency Problem](#3-the-consistency-problem)
4. [What is a Container?](#4-what-is-a-container)
5. [Docker vs Virtual Machines](#5-docker-vs-virtual-machines)
6. [Installing Docker](#6-installing-docker)
7. [Important Docker Terms](#7-important-docker-terms)
8. [Your First Docker Command](#8-your-first-docker-command)
9. [Understanding Images](#9-understanding-images)
10. [Understanding Containers](#10-understanding-containers)
11. [Running Containers](#11-running-containers)
12. [Port Mapping Explained](#12-port-mapping-explained)
13. [Dockerfile Basics](#13-dockerfile-basics)
14. [Building Your Own HTML Image](#14-building-your-own-html-image)
15. [YAML Basics](#15-yaml-basics)
16. [Docker Compose](#16-docker-compose)
17. [Writing docker-compose.yml](#17-writing-docker-composeyml)
18. [Volumes — Keeping Your Data Safe](#18-volumes--keeping-your-data-safe)
19. [Environment Variables](#19-environment-variables)
20. [Networks — Containers Talking to Each Other](#20-networks--containers-talking-to-each-other)
21. [Running MySQL in Docker](#21-running-mysql-in-docker)
22. [phpMyAdmin — Your Database UI](#22-phpmyadmin--your-database-ui)
23. [Serving HTML with nginx](#23-serving-html-with-nginx)
24. [Common Docker Commands Cheatsheet](#24-common-docker-commands-cheatsheet)
25. [Debugging Containers](#25-debugging-containers)
26. [Best Practices](#26-best-practices)
27. [Real Project: Student Portal (HTML + MySQL + phpMyAdmin)](#27-real-project-student-portal-html--mysql--phpmyadmin)
28. [Final Notes & What to Learn Next](#28-final-notes--what-to-learn-next)

---

## 1. What is Docker?

Docker is a **tool that packages your application** and everything it needs to run — all in one bundle.

That bundle is called a **container**.

A container includes:
- Your code or files
- All libraries and dependencies
- The runtime environment
- Configuration

### The Key Idea

Before Docker, developers said:

> _"It works on my machine."_

After Docker:

> _"The container works everywhere."_

Because the container carries everything with it — it behaves the same on your laptop, your colleague's laptop, the test server, and production.

---

## 2. Why Docker Exists

### The Old Way (Without Docker)

You build a website. It works on your machine.

A colleague tries to run it. It fails. Why?

- Different software versions
- Missing dependencies
- Wrong configuration
- Different operating system

You spend hours debugging their machine. A new intern joins. Same problem again.

### The Docker Way

1. You define your app in a `Dockerfile` and `docker-compose.yml`
2. Colleague runs: `docker compose up`
3. App runs. Identically. Every time.

No setup. No dependency hell. No lost days.

---

## 3. The Consistency Problem

### Without Docker

| Machine | nginx Version | MySQL Version | Works? |
|---|---|---|---|
| Your laptop | 1.24 | 8.0 | ✅ Yes |
| Colleague's laptop | 1.18 | 5.7 | ❌ No |
| Test server | 1.22 | 8.0 | ⚠️ Maybe |
| Production | 1.24 | 8.1 | ⚠️ Maybe |

### With Docker

Every machine runs the exact same containers:

| Machine | nginx Container | MySQL Container | Works? |
|---|---|---|---|
| Your laptop | nginx:alpine | mysql:8.0 | ✅ Yes |
| Colleague's | nginx:alpine | mysql:8.0 | ✅ Yes |
| Test server | nginx:alpine | mysql:8.0 | ✅ Yes |
| Production | nginx:alpine | mysql:8.0 | ✅ Yes |

The container is identical everywhere.

---

## 4. What is a Container?

Think of a container like a **shipping container** on a cargo ship.

A shipping container:
- Is a standard sealed box
- Can hold anything inside
- Travels on ships, trucks, trains
- Contents work regardless of how it's transported

A Docker container:
- Is a standard isolated environment
- Holds your app and everything it needs
- Runs on any machine with Docker installed
- App behaves the same regardless of the host machine

### What You Can Run in Containers

- Web servers — nginx, Apache
- Databases — MySQL, PostgreSQL, MongoDB
- Database UIs — phpMyAdmin, pgAdmin
- Backend APIs — Node.js, .NET, PHP, Python
- Caches — Redis

### One Container, One Purpose

The golden rule:

> **Each container does one thing.**

```
Container 1 → nginx         (serves HTML)
Container 2 → MySQL         (stores data)
Container 3 → phpMyAdmin    (manages the database)
```

Not: one container doing all three. Separate concerns. Separate containers.

---

## 5. Docker vs Virtual Machines

This is a common interview question.

### Virtual Machine (VM)

```
Your Machine (Host)
└── Hypervisor (VMware/VirtualBox)
    ├── VM 1: Full OS + App 1    (GBs, minutes to start)
    ├── VM 2: Full OS + App 2
    └── VM 3: Full OS + Database
```

Each VM includes a full operating system — heavy and slow.

### Docker Container

```
Your Machine (Host OS)
└── Docker Engine
    ├── Container 1: nginx        (MBs, seconds to start)
    ├── Container 2: MySQL
    └── Container 3: phpMyAdmin
```

Containers share the host OS kernel — lightweight and fast.

### Comparison

| Feature | Virtual Machine | Docker Container |
|---|---|---|
| Size | GBs | MBs |
| Startup time | Minutes | Seconds |
| Resource usage | Heavy | Lightweight |
| OS overhead | Full OS per VM | Shared host kernel |
| Best for | Complete OS isolation | App isolation |

---

## 6. Installing Docker

### Step 1: Download Docker Desktop

Go to: **https://www.docker.com/products/docker-desktop**

Download for your OS (Windows, macOS, or Linux).

### Step 2: Install and Launch

Install Docker Desktop. Start it. Wait for the whale icon in your taskbar — that means Docker is running.

### Step 3: Verify

Open terminal:

```bash
docker --version
```

Expected:
```
Docker version 26.x.x, build xxxxxxx
```

```bash
docker compose version
```

Expected:
```
Docker Compose version v2.x.x
```

### Step 4: Test

```bash
docker run hello-world
```

If you see "Hello from Docker!" — you're ready.

---

## 7. Important Docker Terms

| Term | What It Means | Analogy |
|---|---|---|
| **Image** | Blueprint/template | A recipe |
| **Container** | Running instance of an image | A meal cooked from the recipe |
| **Dockerfile** | Instructions to build an image | How to write the recipe |
| **Volume** | Persistent storage | A USB drive that survives container deletion |
| **Network** | Communication between containers | A phone line between containers |
| **Registry** | Storage place for images | A library of recipes |
| **Docker Hub** | Public image registry | The biggest public recipe library |
| **Docker Compose** | Tool to manage multiple containers | A conductor managing an orchestra |
| **Tag** | Version label on an image | `mysql:8.0` means MySQL version 8.0 |
| **Port** | A numbered door into a container | A numbered entrance to a building |

### Image vs Container — Most Important Distinction

```
Image (Blueprint) ──────────► Container (Running App)
                   docker run

One image → many containers:

mysql:8.0 image ──► container 1 (running database)
                ──► container 2 (test database copy)
```

An **image** is static. Read-only. Doesn't change.  
A **container** is dynamic. It runs, stops, and can be deleted.

---

## 8. Your First Docker Command

### Run nginx

```bash
docker run nginx
```

What happens step by step:
1. Docker checks if `nginx` image exists locally
2. Not there — Docker downloads it from Docker Hub
3. Docker creates a container from the image
4. Docker starts the container

Press `Ctrl+C` to stop.

### Run nginx in the Background

```bash
docker run -d nginx
```

`-d` = detached mode (runs in background, gives your terminal back).

You get a container ID:
```
a3f8b9c2d1e4...
```

### Check What's Running

```bash
docker ps
```

### Stop It

```bash
docker stop <container_id>
```

You only need the first few characters:
```bash
docker stop a3f8
```

---

## 9. Understanding Images

### What is a Docker Image?

An image is a **read-only, layered template**.

Think of it like a stack of transparent slides:

```
Layer 3: Your HTML files              ← Your custom layer
Layer 2: nginx configured             ← App layer
Layer 1: Alpine Linux (tiny base OS)  ← Base layer
```

Each layer adds something on top. Docker caches layers — if two images share the same base, it's only stored once.

### Finding Images on Docker Hub

Go to: **https://hub.docker.com**

Common images you'll use:
```
nginx           Web server (serves HTML)
mysql           MySQL database
phpmyadmin      Web-based MySQL manager
postgres        PostgreSQL database
redis           In-memory cache
```

### Image Tags (Versions)

```bash
mysql           # Latest (avoid — can break)
mysql:8.0       # MySQL version 8.0 (use this)
nginx:alpine    # nginx on Alpine Linux (tiny, fast)
```

**Rule:** Always pin to a specific version. `latest` changes without warning.

### List Your Local Images

```bash
docker images
```

Output:
```
REPOSITORY    TAG       IMAGE ID       SIZE
nginx         alpine    3f8a4339aadd   23.5MB
mysql         8.0       3218b38490ce   524MB
phpmyadmin    latest    f0c6e5b39a9f   514MB
```

### Remove an Image

```bash
docker rmi nginx
```

Clean up unused images:
```bash
docker image prune
```

---

## 10. Understanding Containers

### Container States

```
Image ──► Created ──► Running ──► Stopped ──► Removed
```

Or with the shortcut:
```
Image ─── docker run ──► Running ──► Stopped ──► Removed
```

### Essential Container Commands

```bash
# See running containers
docker ps

# See ALL containers (including stopped)
docker ps -a

# Stop a container
docker stop <name_or_id>

# Start a stopped container
docker start <name_or_id>

# Restart
docker restart <name_or_id>

# Remove a stopped container
docker rm <name_or_id>

# Force remove a running container
docker rm -f <name_or_id>

# Remove all stopped containers
docker container prune
```

### Giving Containers Names

Always name your containers. Much easier than using IDs.

```bash
docker run -d --name my-nginx nginx
```

Now:
```bash
docker stop my-nginx
docker start my-nginx
docker rm my-nginx
```

---

## 11. Running Containers

### Full Command Breakdown

```bash
docker run -d -p 8080:80 --name web nginx
```

| Part | Meaning |
|---|---|
| `docker run` | Create and start a container |
| `-d` | Detached — run in background |
| `-p 8080:80` | Map port 8080 (your PC) to port 80 (container) |
| `--name web` | Name the container "web" |
| `nginx` | Use the nginx image |

Open **http://localhost:8080** — nginx welcome page.

### Passing Environment Variables

```bash
docker run -e MY_PASSWORD=secret mysql:8.0
```

### Mounting a Folder (Bind Mount)

```bash
docker run -v /your/local/folder:/container/path nginx
```

Shares a folder from your machine into the container.

### Getting a Shell Inside a Container

```bash
docker exec -it web sh
```

| Part | Meaning |
|---|---|
| `exec` | Run a command inside a running container |
| `-it` | Interactive terminal |
| `web` | Container name |
| `sh` | Shell (alpine uses `sh`, not `bash`) |

Type `exit` to leave.

---

## 12. Port Mapping Explained

### The Problem

A container is isolated. Its network is private.

By default: you **cannot access** the container from your browser.

Port mapping creates a **tunnel** between your machine and the container.

### Format

```
HOST_PORT:CONTAINER_PORT
  (yours)   (container's)
```

### Example

```bash
docker run -p 8080:80 nginx
```

```
Your Browser
     │
localhost:8080
     │
     ▼  (Docker routes traffic)
Container port 80
     │
     ▼
nginx serves your HTML
```

### Multiple Port Mappings

```bash
docker run -p 8080:80 -p 8443:443 nginx
```

### Practical Port Reference

| App | Container Port | Typical Host Port |
|---|---|---|
| nginx | 80 | 8080 |
| MySQL | 3306 | 3306 |
| phpMyAdmin | 80 | 8081 |
| PostgreSQL | 5432 | 5432 |
| Redis | 6379 | 6379 |

### Why Different Host Ports?

Two nginx containers both using port 80 inside — map to different host ports:

```bash
docker run -p 8080:80 nginx    # → localhost:8080
docker run -p 8081:80 nginx    # → localhost:8081
```

No conflict.

---

## 13. Dockerfile Basics

### What is a Dockerfile?

A Dockerfile is a **text file with step-by-step instructions** that tells Docker how to build your image.

Docker reads it top to bottom. Each instruction creates a new layer.

### Key Instructions

| Instruction | What It Does | Example |
|---|---|---|
| `FROM` | Base image to start from | `FROM nginx:alpine` |
| `WORKDIR` | Set working directory | `WORKDIR /app` |
| `COPY` | Copy files from host into image | `COPY ./html /usr/share/nginx/html` |
| `RUN` | Run a command during build | `RUN apk add curl` |
| `EXPOSE` | Document which port the app uses | `EXPOSE 80` |
| `ENV` | Set an environment variable | `ENV APP_ENV=production` |
| `CMD` | Default command when container starts | `CMD ["nginx", "-g", "daemon off;"]` |

### Simple Dockerfile for HTML + nginx

```dockerfile
# Start from the official nginx on Alpine (small image)
FROM nginx:alpine

# Copy your HTML folder into the nginx web root
COPY ./html /usr/share/nginx/html

# nginx listens on port 80
EXPOSE 80
```

That's it. Three lines. Your HTML is now in a Docker image.

### .dockerignore File

Prevents unnecessary files from being added to your image.  
Create `.dockerignore` next to your `Dockerfile`:

```
.git
.env
*.log
*.md
```

---

## 14. Building Your Own HTML Image

### Step 1: Create the Project Folder

```bash
mkdir my-html-site
cd my-html-site
```

### Step 2: Create Your HTML

Create folder `html/` and inside it `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Docker HTML Site</title>
  <style>
    body {
      font-family: sans-serif;
      background: #0f172a;
      color: #e2e8f0;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
    }
    .card {
      background: #1e293b;
      padding: 40px;
      border-radius: 12px;
      text-align: center;
    }
    h1 { color: #38bdf8; }
  </style>
</head>
<body>
  <div class="card">
    <h1>🐳 Hello from Docker!</h1>
    <p>This HTML page is running inside an nginx container.</p>
  </div>
</body>
</html>
```

### Step 3: Create the Dockerfile

`Dockerfile` (no extension, capital D):

```dockerfile
FROM nginx:alpine
COPY ./html /usr/share/nginx/html
EXPOSE 80
```

### Step 4: Build the Image

```bash
docker build -t my-html-site .
```

| Part | Meaning |
|---|---|
| `docker build` | Build an image |
| `-t my-html-site` | Name/tag the image |
| `.` | Look for Dockerfile in current folder |

### Step 5: Run It

```bash
docker run -d -p 8080:80 --name my-site my-html-site
```

Open **http://localhost:8080** — your HTML page!

### Step 6: Update HTML Without Rebuilding (Dev Mode)

For development, skip the build step. Use a bind mount:

```bash
docker run -d -p 8080:80 \
  -v $(pwd)/html:/usr/share/nginx/html \
  --name my-site-dev \
  nginx:alpine
```

Now edit your HTML files and just **refresh the browser**. No rebuild needed.

---

## 15. YAML Basics

Docker Compose uses **YAML** files. You must understand YAML to write Compose files correctly.

### Rule 1: Indentation Matters — Use Spaces, NEVER Tabs

```yaml
# ✅ CORRECT — 2 spaces
services:
  web:
    image: nginx

# ❌ WRONG — tabs will silently break things
services:
	web:
		image: nginx
```

### Rule 2: Key-Value Pairs

```yaml
name: olwethu
city: Manzini
port: 8080
```

### Rule 3: Lists (Start Each Item with `-`)

```yaml
ports:
  - "8080:80"
  - "3306:3306"

volumes:
  - db_data:/var/lib/mysql
```

### Rule 4: Nested Structure

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: secret
```

### Rule 5: Quote Strings with Special Characters

```yaml
password: "P@ssword123!"   # special chars → use quotes
ports:
  - "8080:80"              # ports → always quote
name: hello                # simple strings → quotes optional
```

### Common Mistakes

**Mistake 1: Wrong indentation level**
```yaml
# ❌ BAD
services:
web:
image: nginx

# ✅ GOOD
services:
  web:
    image: nginx
```

**Mistake 2: Unquoted ports**
```yaml
# ❌ BAD (YAML may misinterpret colons)
ports:
  - 8080:80

# ✅ GOOD
ports:
  - "8080:80"
```

**Tip:** Use a YAML validator if things break — https://www.yamllint.com

---

## 16. Docker Compose

### What is Docker Compose?

Docker Compose lets you define and run **multiple containers with one command**.

Without Compose, to run nginx + MySQL + phpMyAdmin you'd need three separate `docker run` commands with lots of flags. With Compose you write **one YAML file** and run:

```bash
docker compose up -d
```

All containers start. Networking is set up automatically. Volumes are created automatically.

### Essential Compose Commands

```bash
# Start all services in background
docker compose up -d

# Start and watch logs
docker compose up

# Stop all services (keeps data)
docker compose down

# Stop and DELETE volumes (data gone!)
docker compose down -v

# Rebuild images then start
docker compose up --build

# View running services
docker compose ps

# View logs (all services)
docker compose logs

# View logs for one service
docker compose logs db

# Follow logs live
docker compose logs -f web

# Open a shell in a service
docker compose exec db bash
```

---

## 17. Writing docker-compose.yml

### File Anatomy

```yaml
version: "3.8"        # Compose file version

services:             # Define your containers here
  service-one:
    image: nginx
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html
    environment:
      KEY: value
    depends_on:
      - service-two

  service-two:
    image: mysql:8.0
    volumes:
      - db_data:/var/lib/mysql

volumes:              # Declare named volumes here
  db_data:
```

### Key Fields

**`image`** — which Docker image to use
```yaml
image: nginx:alpine
image: mysql:8.0
image: phpmyadmin:latest
```

**`build`** — build from a local Dockerfile
```yaml
build: .          # Dockerfile in current directory
```

**`ports`** — expose ports
```yaml
ports:
  - "8080:80"
```

**`volumes`** — mount storage
```yaml
volumes:
  - db_data:/var/lib/mysql        # named volume
  - ./html:/usr/share/nginx/html  # bind mount (local folder)
```

**`environment`** — set env vars
```yaml
environment:
  MYSQL_ROOT_PASSWORD: secret
  MYSQL_DATABASE: mydb
```

**`depends_on`** — wait for another service to start first
```yaml
depends_on:
  - db
```

**`restart`** — auto-restart policy
```yaml
restart: unless-stopped    # Restart unless you manually stop it
```

---

## 18. Volumes — Keeping Your Data Safe

### The Problem

By default, **when you delete a container, all its data is gone**.

```
MySQL container running → stores data inside container
docker compose down → container removed → DATA GONE 😱
```

### The Solution: Volumes

A volume stores data **outside** the container in a Docker-managed location on your machine.

```
MySQL container → writes to → named volume (safe on host)
docker compose down → container gone → volume SURVIVES ✅
docker compose up → new container → mounts same volume → data there ✅
```

### Two Types of Volumes

**Named Volume** — Docker manages the storage location

```yaml
services:
  db:
    image: mysql:8.0
    volumes:
      - db_data:/var/lib/mysql   # container path for MySQL data

volumes:
  db_data:                        # declare it — Docker stores it safely
```

**Bind Mount** — You pick the folder on your machine

```yaml
services:
  web:
    image: nginx:alpine
    volumes:
      - ./html:/usr/share/nginx/html   # your local ./html folder
```

### When to Use Which

| Type | Use When |
|---|---|
| Named Volume | Databases — let Docker manage it |
| Bind Mount | HTML/CSS/JS files — edit and see changes live |

### Volume Commands

```bash
docker volume ls                   # List all volumes
docker volume inspect db_data      # See details (where it's stored)
docker volume rm db_data           # Delete a volume
docker volume prune                # Delete all unused volumes
```

---

## 19. Environment Variables

### What Are They?

Environment variables are **key-value pairs** used to configure containers without hardcoding values.

For MySQL, you pass them to set up the database on first start.

### Setting Them in docker-compose.yml

```yaml
environment:
  MYSQL_ROOT_PASSWORD: Password123!
  MYSQL_DATABASE: mydb
  MYSQL_USER: appuser
  MYSQL_PASSWORD: userpass
```

### Better: Use a .env File

Create `.env` in the same folder as `docker-compose.yml`:

```
MYSQL_ROOT_PASSWORD=Password123!
MYSQL_DATABASE=school_db
MYSQL_USER=schooluser
MYSQL_PASSWORD=SchoolPass123!
```

Reference in compose:
```yaml
environment:
  MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
  MYSQL_DATABASE: ${MYSQL_DATABASE}
  MYSQL_USER: ${MYSQL_USER}
  MYSQL_PASSWORD: ${MYSQL_PASSWORD}
```

Docker Compose automatically reads `.env` from the same directory.

**Critical:** Add `.env` to `.gitignore`. Never commit passwords to Git.

```
# .gitignore
.env
```

### MySQL Environment Variables Reference

| Variable | Purpose | Required? |
|---|---|---|
| `MYSQL_ROOT_PASSWORD` | Root account password | ✅ Yes |
| `MYSQL_DATABASE` | Creates this database on first start | Optional |
| `MYSQL_USER` | Creates this non-root user | Optional |
| `MYSQL_PASSWORD` | Password for `MYSQL_USER` | Required if USER set |

---

## 20. Networks — Containers Talking to Each Other

### The Problem

Containers are isolated. They can't see each other by default.

Your phpMyAdmin container needs to reach your MySQL container.

### Docker Compose Networks

Docker Compose **automatically creates a shared network** for all services in the same file.

Services can reach each other using the **service name** as the hostname.

```yaml
services:
  db:                    # ← this becomes the hostname
    image: mysql:8.0

  phpmyadmin:
    image: phpmyadmin
    environment:
      PMA_HOST: db       # ← use the service name "db"
```

### Why Not `localhost`?

Inside a container, `localhost` refers to **that container itself**.

To reach another container, use its **service name**:

```
# ❌ WRONG — phpMyAdmin can't find MySQL this way
PMA_HOST: localhost

# ✅ CORRECT — uses the Docker Compose network
PMA_HOST: db
```

### How It Looks

```
Docker Compose Network (created automatically)
┌────────────────────────────────────────────┐
│                                            │
│  [web]  nginx:alpine                       │
│                                            │
│  [phpmyadmin] ──────► [db]  mysql:8.0      │
│   PMA_HOST: db                             │
│                                            │
└────────────────────────────────────────────┘
```

All three containers are on the same network and talk to each other by service name.

---

## 21. Running MySQL in Docker

### Run MySQL with One Command

```bash
docker run -d \
  --name mysql-db \
  -e MYSQL_ROOT_PASSWORD=Password123! \
  -e MYSQL_DATABASE=mydb \
  -p 3306:3306 \
  mysql:8.0
```

### Connect to MySQL Shell Inside the Container

```bash
docker exec -it mysql-db mysql -u root -p
```

Enter your password. You're in the MySQL shell.

```sql
-- Show all databases
SHOW DATABASES;

-- Use your database
USE mydb;

-- Create a table
CREATE TABLE students (
  id     INT AUTO_INCREMENT PRIMARY KEY,
  name   VARCHAR(100),
  course VARCHAR(100)
);

-- Insert data
INSERT INTO students (name, course) VALUES ('Olwethu', 'Computer Science');

-- Query data
SELECT * FROM students;

-- Exit
EXIT;
```

### Auto-Create Tables with init.sql

MySQL can run SQL scripts automatically on **first start**.

Mount the file to a special directory:

```yaml
volumes:
  - ./init.sql:/docker-entrypoint-initdb.d/init.sql
```

MySQL runs all `.sql` files in `docker-entrypoint-initdb.d/` on the very first container start (when the data volume is empty).

**Important:** This only runs once. If the data volume already has data, it skips the script.

---

## 22. phpMyAdmin — Your Database UI

### What is phpMyAdmin?

phpMyAdmin is a **web-based MySQL management tool** that runs entirely in Docker.

Open it in your browser and you can:
- Create and drop databases
- Create and modify tables
- Insert, update, delete records
- Run SQL queries
- Export/import data (CSV, SQL)
- Manage users

Zero installation. Zero code.

### Run phpMyAdmin

```bash
docker run -d \
  --name phpmyadmin \
  -e PMA_HOST=db \
  -e PMA_USER=root \
  -e PMA_PASSWORD=Password123! \
  -p 8081:80 \
  phpmyadmin:latest
```

Open **http://localhost:8081** — phpMyAdmin login page.

### phpMyAdmin Environment Variables

| Variable | Purpose |
|---|---|
| `PMA_HOST` | MySQL service name or host |
| `PMA_PORT` | MySQL port (default 3306) |
| `PMA_USER` | Default login username |
| `PMA_PASSWORD` | Default login password |
| `MYSQL_ROOT_PASSWORD` | Alternative root password setting |

### Using phpMyAdmin

Once logged in:

1. **Left panel** — your databases and tables
2. **Browse tab** — view your table data
3. **Insert tab** — add records with a form (no SQL needed)
4. **SQL tab** — run any query
5. **Export tab** — download data as SQL or CSV
6. **Import tab** — upload a SQL file

---

## 23. Serving HTML with nginx

### What is nginx?

nginx (engine-x) is a **web server**. It serves static files (HTML, CSS, JS, images) to browsers.

It's fast, lightweight, and the Docker image is tiny (`nginx:alpine` = 23MB).

### Default nginx Web Root

Inside the nginx container, files are served from:

```
/usr/share/nginx/html/
```

Put your HTML there — nginx serves it automatically.

### Option 1: Bind Mount (Best for Development)

Your HTML files stay on your machine. Changes are instant.

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html   # your local files
```

Edit `./html/index.html` → refresh browser → see change immediately. No rebuild needed.

### Option 2: Copy Into Image (Best for Sharing)

HTML files are baked into the image permanently.

`Dockerfile`:
```dockerfile
FROM nginx:alpine
COPY ./html /usr/share/nginx/html
EXPOSE 80
```

Build:
```bash
docker build -t my-site .
```

Share the image — HTML is inside it.

### Custom nginx Config (Optional)

If you need to configure nginx further, create `nginx.conf`:

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Mount it:
```yaml
volumes:
  - ./html:/usr/share/nginx/html
  - ./nginx.conf:/etc/nginx/conf.d/default.conf
```

---

## 24. Common Docker Commands Cheatsheet

### Images

```bash
docker images                          # List local images
docker pull nginx:alpine               # Download image
docker build -t mysite .               # Build from Dockerfile
docker rmi nginx                       # Remove image
docker image prune                     # Remove unused images
```

### Containers

```bash
docker run -d -p 8080:80 --name web nginx:alpine   # Run with name and port
docker run -it ubuntu sh                            # Interactive shell
docker ps                                          # Running containers
docker ps -a                                       # All containers
docker stop web                                    # Stop
docker start web                                   # Start
docker restart web                                 # Restart
docker rm web                                      # Remove (must be stopped)
docker rm -f web                                   # Force remove
docker container prune                             # Remove all stopped
```

### Logs & Debugging

```bash
docker logs web                        # View logs
docker logs -f web                     # Stream logs live
docker logs --tail 100 web             # Last 100 lines
docker exec -it web sh                 # Shell into container
docker inspect web                     # Full container info (JSON)
docker stats                           # Live CPU/memory usage
```

### Volumes

```bash
docker volume ls                       # List volumes
docker volume inspect mydata           # Volume details
docker volume rm mydata                # Remove volume
docker volume prune                    # Remove unused volumes
```

### Docker Compose

```bash
docker compose up -d                   # Start in background
docker compose up --build              # Rebuild + start
docker compose down                    # Stop + remove containers
docker compose down -v                 # Stop + remove containers + volumes
docker compose ps                      # Running services
docker compose logs                    # All logs
docker compose logs -f db              # Follow db logs
docker compose exec web sh             # Shell into web service
docker compose restart web             # Restart one service
```

### System Cleanup

```bash
docker system prune                    # Remove all unused data
docker system prune -a                 # Remove ALL unused images too
docker system df                       # Show Docker disk usage
```

---

## 25. Debugging Containers

### Container Won't Start?

```bash
docker compose logs <service>
# or
docker logs <container_name>
```

Common errors:

| Error Message | Meaning | Fix |
|---|---|---|
| `port is already allocated` | That port is in use | Change the host port number |
| `No such file or directory` | A volume path doesn't exist | Check your folder paths |
| `Access denied for user` | Wrong MySQL credentials | Check env variables |
| `Cannot connect to MySQL` | MySQL isn't ready yet | Add `depends_on` + healthcheck |

### Container Starts then Immediately Exits?

```bash
docker ps -a           # Find it (shows as "Exited")
docker logs <id>       # See why it exited
```

### Can't Open the Website?

Step 1 — Check the container is running:
```bash
docker compose ps
```

Step 2 — Check the port mapping in the PORTS column:
```bash
docker ps
# Should show: 0.0.0.0:8080->80/tcp
```

Step 3 — Test from inside the container:
```bash
docker exec -it school-web sh
wget -qO- localhost:80    # Should return HTML
```

### phpMyAdmin Can't Connect to MySQL?

Common causes:
- `PMA_HOST` is wrong — must match the MySQL **service name** exactly
- MySQL is still starting — wait a moment, refresh phpMyAdmin
- Wrong password — double-check env vars

Check MySQL logs:
```bash
docker compose logs db
```

### Inspect Everything

```bash
docker inspect <container_name>
```

Shows: IP address, port bindings, volume mounts, env vars, network info.

---

## 26. Best Practices

### Always Do These

**Pin image versions**
```yaml
image: mysql:8.0        # ✅
image: mysql            # ❌ latest can break things
```

**Use named volumes for databases**
```yaml
volumes:
  - db_data:/var/lib/mysql    # ✅ data survives container deletion
```

**Use .env files for secrets**
```
# .env
MYSQL_ROOT_PASSWORD=SecurePass123!
```
```yaml
# docker-compose.yml
environment:
  MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
```

**Add restart policy**
```yaml
restart: unless-stopped
```

**Use .dockerignore**
```
.git
.env
*.log
```

**Use alpine images where possible**
```yaml
image: nginx:alpine    # 23MB instead of 187MB
```

### Never Do These

❌ Hardcode passwords in `docker-compose.yml`

❌ Commit `.env` to Git

❌ Use `latest` tag in production

❌ Skip volumes for databases — you will lose data

❌ Expose ports you don't need

---

## 27. Real Project: Student Portal (HTML + MySQL + phpMyAdmin)

Let's build a complete, working, multi-container project from scratch.

### What We're Building

```
http://localhost:8080  → Student Portal HTML page (nginx)
http://localhost:8081  → phpMyAdmin — manage your MySQL database
                         (MySQL stores real student data)
```

### Final Project Structure

```
student-portal/
├── docker-compose.yml
├── .env
├── .gitignore
├── init.sql
└── html/
    ├── index.html
    └── style.css
```

---

### Step 1: Create the Folder

```bash
mkdir student-portal
cd student-portal
```

---

### Step 2: Create .env

```
MYSQL_ROOT_PASSWORD=RootSecure123!
MYSQL_DATABASE=school_db
MYSQL_USER=schooluser
MYSQL_PASSWORD=SchoolPass123!
```

---

### Step 3: Create .gitignore

```
.env
*.log
```

---

### Step 4: Create init.sql

This SQL file runs automatically when MySQL starts for the very first time.

`init.sql`:
```sql
-- Students table
CREATE TABLE IF NOT EXISTS students (
  id          INT AUTO_INCREMENT PRIMARY KEY,
  name        VARCHAR(100) NOT NULL,
  email       VARCHAR(100) NOT NULL UNIQUE,
  course      VARCHAR(100) NOT NULL,
  year        INT NOT NULL DEFAULT 1,
  gpa         DECIMAL(3,2),
  enrolled_at DATE,
  active      TINYINT(1) DEFAULT 1
);

-- Courses table
CREATE TABLE IF NOT EXISTS courses (
  id      INT AUTO_INCREMENT PRIMARY KEY,
  code    VARCHAR(20)  NOT NULL UNIQUE,
  name    VARCHAR(200) NOT NULL,
  credits INT          NOT NULL,
  faculty VARCHAR(100)
);

-- Enrolments table
CREATE TABLE IF NOT EXISTS enrolments (
  id         INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT NOT NULL,
  course_id  INT NOT NULL,
  grade      VARCHAR(5),
  FOREIGN KEY (student_id) REFERENCES students(id),
  FOREIGN KEY (course_id)  REFERENCES courses(id)
);

-- Seed students
INSERT INTO students (name, email, course, year, gpa, enrolled_at) VALUES
  ('Olwethu Dlamini',  'olwethu@student.ac.sz',  'Computer Science',       3, 3.85, '2022-02-01'),
  ('Sipho Nkosi',      'sipho@student.ac.sz',     'Information Technology', 2, 3.60, '2023-02-01'),
  ('Zanele Mokoena',   'zanele@student.ac.sz',    'Data Science',           4, 3.92, '2021-02-01'),
  ('Bongani Dube',     'bongani@student.ac.sz',   'Software Engineering',   1, 3.45, '2024-02-01'),
  ('Nomvula Khumalo',  'nomvula@student.ac.sz',   'Computer Science',       3, 3.78, '2022-02-01'),
  ('Thabo Sithole',    'thabo@student.ac.sz',     'Cybersecurity',          2, 3.55, '2023-02-01');

-- Seed courses
INSERT INTO courses (code, name, credits, faculty) VALUES
  ('CS101', 'Introduction to Programming',     4, 'Science & Technology'),
  ('CS201', 'Data Structures & Algorithms',    4, 'Science & Technology'),
  ('CS301', 'Database Management Systems',     3, 'Science & Technology'),
  ('CS401', 'Software Engineering Principles', 4, 'Science & Technology'),
  ('IT201', 'Networking Fundamentals',         3, 'Science & Technology'),
  ('DS301', 'Machine Learning Basics',         4, 'Science & Technology'),
  ('CY201', 'Ethical Hacking Fundamentals',    3, 'Science & Technology');

-- Seed enrolments
INSERT INTO enrolments (student_id, course_id, grade) VALUES
  (1, 1, 'A'),  (1, 2, 'A-'), (1, 3, 'B+'),
  (2, 1, 'B+'), (2, 5, 'A'),
  (3, 1, 'A'),  (3, 2, 'A'),  (3, 6, 'A+'),
  (4, 1, 'B'),
  (5, 1, 'A-'), (5, 3, 'A'),
  (6, 1, 'B+'), (6, 7, 'A-');
```

---

### Step 5: Create the HTML Page

`html/index.html`:
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Student Portal — Docker Demo</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <header>
    <div class="header-inner">
      <div class="logo">🐳 Student Portal</div>
      <div class="subtitle">Docker Basics Demo · nginx + MySQL + phpMyAdmin</div>
    </div>
  </header>

  <main>

    <!-- Architecture Banner -->
    <section class="arch-banner">
      <h2>How This Stack Works</h2>
      <div class="arch-grid">
        <div class="arch-box">
          <div class="arch-icon">🌐</div>
          <div class="arch-label">nginx Container</div>
          <div class="arch-port">:8080</div>
          <div class="arch-desc">Serves this HTML page</div>
        </div>
        <div class="arch-arrow">⟷</div>
        <div class="arch-box highlight">
          <div class="arch-icon">🛢</div>
          <div class="arch-label">MySQL Container</div>
          <div class="arch-port">:3306</div>
          <div class="arch-desc">Stores all student data</div>
        </div>
        <div class="arch-arrow">⟷</div>
        <div class="arch-box">
          <div class="arch-icon">🔧</div>
          <div class="arch-label">phpMyAdmin Container</div>
          <div class="arch-port">:8081</div>
          <div class="arch-desc">Web UI to manage MySQL</div>
        </div>
      </div>
      <p class="arch-note">
        Start everything with one command: <code>docker compose up -d</code>
      </p>
    </section>

    <!-- Students Table -->
    <section class="card">
      <div class="card-header">
        <h2>🎓 Students (from MySQL via init.sql)</h2>
        <a href="http://localhost:8081" target="_blank" class="btn">Open phpMyAdmin →</a>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>ID</th>
              <th>Name</th>
              <th>Course</th>
              <th>Year</th>
              <th>GPA</th>
              <th>Enrolled</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>1</td><td>Olwethu Dlamini</td><td>Computer Science</td>
              <td><span class="badge">Year 3</span></td>
              <td><span class="gpa hi">3.85</span></td>
              <td>2022-02-01</td>
            </tr>
            <tr>
              <td>2</td><td>Sipho Nkosi</td><td>Information Technology</td>
              <td><span class="badge">Year 2</span></td>
              <td><span class="gpa mid">3.60</span></td>
              <td>2023-02-01</td>
            </tr>
            <tr>
              <td>3</td><td>Zanele Mokoena</td><td>Data Science</td>
              <td><span class="badge">Year 4</span></td>
              <td><span class="gpa hi">3.92</span></td>
              <td>2021-02-01</td>
            </tr>
            <tr>
              <td>4</td><td>Bongani Dube</td><td>Software Engineering</td>
              <td><span class="badge">Year 1</span></td>
              <td><span class="gpa mid">3.45</span></td>
              <td>2024-02-01</td>
            </tr>
            <tr>
              <td>5</td><td>Nomvula Khumalo</td><td>Computer Science</td>
              <td><span class="badge">Year 3</span></td>
              <td><span class="gpa hi">3.78</span></td>
              <td>2022-02-01</td>
            </tr>
            <tr>
              <td>6</td><td>Thabo Sithole</td><td>Cybersecurity</td>
              <td><span class="badge">Year 2</span></td>
              <td><span class="gpa mid">3.55</span></td>
              <td>2023-02-01</td>
            </tr>
          </tbody>
        </table>
      </div>
      <p class="note">
        💡 This table is static HTML. To see live data, open phpMyAdmin at
        <a href="http://localhost:8081" target="_blank">localhost:8081</a>
        and query the <strong>students</strong> table directly.
      </p>
    </section>

    <!-- phpMyAdmin Guide -->
    <section class="card">
      <h2>🔧 How to Use phpMyAdmin</h2>
      <ol class="steps">
        <li>Open <a href="http://localhost:8081" target="_blank">http://localhost:8081</a></li>
        <li>Login: username <strong>root</strong> · password <strong>RootSecure123!</strong></li>
        <li>Click <strong>school_db</strong> in the left sidebar</li>
        <li>Click any table (students, courses, enrolments)</li>
        <li>Use <strong>Browse</strong> tab to view data</li>
        <li>Use <strong>Insert</strong> tab to add records — no SQL needed</li>
        <li>Use <strong>SQL</strong> tab to run queries</li>
        <li>Use <strong>Export</strong> to download your database</li>
      </ol>
      <div class="sql-block">
        <div class="sql-title">Try this SQL query in phpMyAdmin → SQL tab:</div>
        <code>SELECT name, course, gpa FROM students ORDER BY gpa DESC;</code>
      </div>
    </section>

    <!-- Commands Reference -->
    <section class="card">
      <h2>🛠 Docker Commands Reference</h2>
      <div class="cmd-grid">
        <div class="cmd-block">
          <div class="cmd-title">Start everything</div>
          <code>docker compose up -d</code>
        </div>
        <div class="cmd-block">
          <div class="cmd-title">Check containers</div>
          <code>docker compose ps</code>
        </div>
        <div class="cmd-block">
          <div class="cmd-title">View DB logs</div>
          <code>docker compose logs -f db</code>
        </div>
        <div class="cmd-block">
          <div class="cmd-title">MySQL shell access</div>
          <code>docker exec -it school-db mysql -u root -p</code>
        </div>
        <div class="cmd-block">
          <div class="cmd-title">Stop (keep data)</div>
          <code>docker compose down</code>
        </div>
        <div class="cmd-block">
          <div class="cmd-title">Stop + wipe data</div>
          <code>docker compose down -v</code>
        </div>
      </div>
    </section>

  </main>

  <footer>
    <p>Docker Basics Guide · Author: Olwethu Dlamini · nginx:alpine + mysql:8.0 + phpmyadmin</p>
  </footer>

</body>
</html>
```

`html/style.css`:
```css
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: 'Segoe UI', system-ui, sans-serif;
  background: #0b1120;
  color: #e2e8f0;
  min-height: 100vh;
}

header {
  background: #0f172a;
  border-bottom: 1px solid #1e293b;
  padding: 20px 0;
}
.header-inner {
  max-width: 1000px;
  margin: 0 auto;
  padding: 0 24px;
}
.logo   { font-size: 1.6rem; font-weight: 700; color: #38bdf8; }
.subtitle { font-size: 0.85rem; color: #64748b; margin-top: 4px; }

main {
  max-width: 1000px;
  margin: 36px auto;
  padding: 0 24px;
  display: flex;
  flex-direction: column;
  gap: 28px;
}

/* Architecture Banner */
.arch-banner {
  background: #0f172a;
  border: 1px solid #1e3a5f;
  border-radius: 16px;
  padding: 28px;
  text-align: center;
}
.arch-banner h2 {
  color: #38bdf8;
  margin-bottom: 24px;
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 2px;
}
.arch-grid {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  flex-wrap: wrap;
}
.arch-box {
  background: #1e293b;
  border: 1px solid #334155;
  border-radius: 12px;
  padding: 20px 24px;
  min-width: 160px;
}
.arch-box.highlight { border-color: #0ea5e9; background: #0c2340; }
.arch-icon  { font-size: 2rem; margin-bottom: 8px; }
.arch-label { font-weight: 600; font-size: 0.9rem; }
.arch-port  { color: #38bdf8; font-family: monospace; font-size: 1.1rem; margin: 4px 0; }
.arch-desc  { color: #64748b; font-size: 0.78rem; }
.arch-arrow { font-size: 1.4rem; color: #334155; }
.arch-note  { margin-top: 20px; color: #64748b; font-size: 0.85rem; }
.arch-note code {
  background: #1e293b;
  padding: 2px 8px;
  border-radius: 4px;
  color: #38bdf8;
  font-size: 0.85rem;
}

/* Card */
.card {
  background: #0f172a;
  border: 1px solid #1e293b;
  border-radius: 16px;
  padding: 28px;
}
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  flex-wrap: wrap;
  gap: 12px;
}
.card h2 { color: #e2e8f0; font-size: 1.05rem; margin-bottom: 20px; }
.card-header h2 { margin-bottom: 0; }

.btn {
  background: #0ea5e9;
  color: white;
  text-decoration: none;
  padding: 8px 16px;
  border-radius: 8px;
  font-size: 0.85rem;
  font-weight: 600;
}
.btn:hover { background: #0284c7; }

/* Table */
.table-wrap { overflow-x: auto; }
table { width: 100%; border-collapse: collapse; }
th {
  background: #1e293b;
  color: #94a3b8;
  font-size: 0.72rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  padding: 12px 16px;
  text-align: left;
}
td { padding: 13px 16px; border-bottom: 1px solid #1e293b; font-size: 0.9rem; }
tr:last-child td { border-bottom: none; }
tr:hover td { background: #111827; }

.badge {
  display: inline-block;
  background: #1e293b;
  border: 1px solid #334155;
  padding: 3px 10px;
  border-radius: 20px;
  font-size: 0.75rem;
  color: #94a3b8;
}
.gpa {
  display: inline-block;
  padding: 3px 10px;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 700;
}
.gpa.hi  { background: #052e16; color: #4ade80; }
.gpa.mid { background: #0c2340; color: #60a5fa; }

.note { margin-top: 16px; color: #475569; font-size: 0.82rem; line-height: 1.6; }
.note a { color: #38bdf8; }

/* Steps */
.steps { padding-left: 20px; margin-bottom: 20px; }
.steps li { padding: 7px 0; color: #cbd5e1; font-size: 0.9rem; line-height: 1.6; }
.steps a { color: #38bdf8; }
.steps strong { color: #e2e8f0; }

.sql-block {
  background: #0b1120;
  border: 1px solid #1e293b;
  border-left: 3px solid #38bdf8;
  border-radius: 8px;
  padding: 14px 16px;
}
.sql-title { font-size: 0.75rem; color: #64748b; margin-bottom: 8px; }
.sql-block code { font-family: monospace; font-size: 0.88rem; color: #4ade80; }

/* Commands */
.cmd-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 12px;
}
.cmd-block {
  background: #0b1120;
  border: 1px solid #1e293b;
  border-left: 3px solid #0ea5e9;
  border-radius: 8px;
  padding: 14px 16px;
}
.cmd-title { font-size: 0.72rem; color: #64748b; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 6px; }
.cmd-block code { font-family: monospace; font-size: 0.82rem; color: #4ade80; word-break: break-all; }

footer {
  text-align: center;
  padding: 32px 24px;
  color: #334155;
  font-size: 0.8rem;
  border-top: 1px solid #1e293b;
  margin-top: 20px;
}
```

---

### Step 6: Create docker-compose.yml

`docker-compose.yml`:
```yaml
version: "3.8"

services:

  # ─── MySQL Database ───────────────────────────────────────────────
  db:
    image: mysql:8.0
    container_name: school-db
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    ports:
      - "3306:3306"
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ─── phpMyAdmin ───────────────────────────────────────────────────
  phpmyadmin:
    image: phpmyadmin:latest
    container_name: school-phpmyadmin
    restart: unless-stopped
    environment:
      PMA_HOST: db
      PMA_PORT: 3306
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
    ports:
      - "8081:80"
    depends_on:
      db:
        condition: service_healthy

  # ─── nginx Web Server ─────────────────────────────────────────────
  web:
    image: nginx:alpine
    container_name: school-web
    restart: unless-stopped
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
    depends_on:
      - db

volumes:
  db_data:
    driver: local
```

---

### Step 7: Final Structure Check

```
student-portal/
├── docker-compose.yml   ✅
├── .env                 ✅
├── .gitignore           ✅
├── init.sql             ✅
└── html/
    ├── index.html       ✅
    └── style.css        ✅
```

---

### Step 8: Start Everything

```bash
docker compose up -d
```

Watch the logs:
```bash
docker compose logs -f
```

Wait until you see MySQL output `ready for connections`. Then phpMyAdmin comes up.

---

### Step 9: Open Your Apps

| URL | What You See |
|---|---|
| http://localhost:8080 | Your Student Portal HTML page |
| http://localhost:8081 | phpMyAdmin — full database management |

---

### Step 10: Explore in phpMyAdmin

1. Go to **http://localhost:8081**
2. Login: username `root`, password `RootSecure123!`
3. Click `school_db` in the left panel
4. Click `students` → Browse to see your 6 students
5. Click Insert to add a new student (no SQL needed)
6. Click SQL tab and run:

```sql
SELECT name, course, gpa FROM students ORDER BY gpa DESC;
```

```sql
SELECT s.name, c.name AS course, e.grade
FROM enrolments e
JOIN students s ON e.student_id = s.id
JOIN courses c  ON e.course_id  = c.id
ORDER BY s.name;
```

---

### Step 11: Stop the Project

```bash
docker compose down
```

Data is safe in the volume.

### Step 12: Start Again — Data Still There

```bash
docker compose up -d
```

Open phpMyAdmin — all your students are still there. The volume persisted them.

### Step 13: Full Reset (Start Fresh)

```bash
docker compose down -v    # removes containers AND the volume
docker compose up -d      # fresh start — init.sql runs again
```

---

## 28. Final Notes & What to Learn Next

### What You Now Know

✅ What Docker is and why it exists  
✅ The difference between images and containers  
✅ Dockerfile instructions  
✅ Docker Compose and YAML  
✅ Volumes — how data persists  
✅ Networks — how containers talk by service name  
✅ MySQL in Docker with init.sql  
✅ phpMyAdmin — zero-code database management  
✅ Serving HTML with nginx  
✅ A full three-container app with healthchecks and depends_on  
✅ Debugging and best practices  

### Why HTML Can't Directly Talk to MySQL — Summary

```
Browser (HTML/JS)
      │
      │  HTTP — what browsers speak
      │
   nginx
      │
      ✗ ──── MySQL speaks a binary protocol, not HTTP
```

To make data dynamic in the browser, the chain needs a backend:

```
Browser ──HTTP──► nginx ──► PHP / Node.js / Python ──► MySQL
```

That's the next step to learn. Start with PHP — it connects to MySQL natively and is easy to add as a fourth container.

### What to Learn Next

**Immediate next step**
- Add a PHP container — makes your HTML dynamically show real database data
- PHP connects to MySQL using `mysqli` or `PDO`
- Add it as a fourth service in your compose file

**Intermediate**
- Multi-stage Docker builds (smaller images)
- Push images to Docker Hub
- Docker secrets (safer than .env files)

**Advanced**
- Kubernetes (k8s) — industry-standard orchestration
- CI/CD with GitHub Actions + Docker
- Container monitoring with Prometheus + Grafana

### Practice Projects (No Backend Needed)

1. Dockerize WordPress — nginx + MySQL + WordPress (all official images, zero code)
2. Set up pgAdmin + PostgreSQL — same pattern as this guide, different database
3. Set up Gitea (self-hosted Git) + MySQL — real dev tool, all Docker
4. Add Adminer as an alternative to phpMyAdmin (lighter, single PHP file)

---

### Quick Reference

```
docker compose up -d          Start all containers
docker compose down           Stop (data safe)
docker compose down -v        Stop + delete all data
docker compose ps             See running containers
docker compose logs -f db     Stream database logs
docker compose exec db bash   Shell into database container

localhost:8080  → Your HTML page (nginx)
localhost:8081  → phpMyAdmin (MySQL web UI)
localhost:3306  → MySQL direct (for DB tools like DBeaver)
```

---

*Guide by Olwethu Dlamini · nginx:alpine + mysql:8.0 + phpmyadmin · Manzini, Eswatini*

*Docker makes sense once you stop memorising commands and start understanding what each container does and why. Build things. Break things. Read the logs. Fix things. That's the path.*

🐳
