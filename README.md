# 🧩 Java + Maven + Docker + SonarQube CI/CD with GitLab

This project demonstrates a **complete CI/CD pipeline** using **GitLab**, **SonarQube**, **Docker**, and **AWS EC2**.

---



## 🚀 Overview

- **Builds and tests** a Java Spring Boot app using Maven.  
- **Analyzes code quality** using SonarQube.  
- **Builds Docker image** and pushes it to Docker Hub.  
- Runs entirely on **AWS EC2** with GitLab Runner (Docker executor).

---

<img width="1893" height="915" alt="Screenshot 2025-08-19 182511" src="https://github.com/user-attachments/assets/3df7d520-2c6e-4b05-be18-82e3261dcffe" />
<img width="1919" height="889" alt="sonarkube" src="https://github.com/user-attachments/assets/fed027dd-a571-4716-b09c-7c575eca16eb" />
<img width="1902" height="863" alt="Screenshot 2025-08-19 183835" src="https://github.com/user-attachments/assets/0b53736a-575b-408b-a78f-59a9480963c7" />
<img width="1911" height="971" alt="Screenshot 2025-08-19 182548" src="https://github.com/user-attachments/assets/a2131f45-6216-4836-8a7c-1d6cb90f4909" />



## ⚙️ Prerequisites

1. AWS EC2 instance with Docker installed.
2. GitLab Runner registered on EC2.
3. SonarQube running on EC2 (`port 9000`).
4. Docker Hub account for pushing images.

---

## 🔐 Required Tokens

| Variable | Description |
|-----------|-------------|
| `SONAR_HOST_URL` | SonarQube server URL (e.g., http://<EC2-IP>:9000) |
| `SONAR_LOGIN` | SonarQube authentication token |
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_PASSWORD` | Docker Hub password |

Add them in **GitLab → Settings → CI/CD → Variables**.

---

## 🧱 Pipeline Stages

| Stage | Description |
|--------|--------------|
| **Build** | Compiles the Java app with Maven |
| **Test** | Runs unit tests |
| **SonarQube** | Performs static code analysis |
| **Dockerization** | Builds and pushes Docker image |

---

## 🧩 Ports & Network

| Port | Purpose |
|------|----------|
| 9000 | SonarQube analysis |
| 80 | HTTP access |
| 443 | HTTPS access |

Ensure your EC2 security group allows these inbound rules.

---

## 📦 Example Commands

**Build locally:**
```bash
mvn clean package
Run Docker locally:

bash
Copy code
docker build -t my-java-app .
docker run -p 8080:8080 my-java-app
✅ Summary
GitLab CI automates build → test → analyze → dockerize.

SonarQube ensures code quality gates.

Docker ensures consistent environment.

