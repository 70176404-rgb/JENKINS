# 🚀 JENKINS: CI/CD Pipeline Project

A hands-on DevOps project that automatically tests, scans and deploys a website every time code is pushed to GitHub.

## 🔄 Pipeline Flow

GitHub Push → Jenkins Build → SonarQube Code Scan → Docker Build → Live on AWS EC2

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **GitHub** | Source code and webhook trigger |
| **Jenkins** | CI/CD automation server |
| **SonarQube** | Code quality and security analysis |
| **Docker** | Containerizes the website (Nginx) |
| **AWS EC2** | Hosts Jenkins, SonarQube and the Docker server |

## 📁 Project Files

| File | Description |
|------|-------------|
| `index.html` | The website (ECLIPSE PROTOCOL page) |
| `Dockerfile` | Builds an Nginx image with the website |
| `Jenkinsfile` | Pipeline steps for Jenkins |
| `sonar-project.properties` | SonarQube scan settings |

## ⚙️ How It Works

1. Code is pushed to the `main` branch.
2. A GitHub webhook triggers Jenkins automatically.
3. Jenkins runs a SonarQube scan. The Quality Gate must pass.
4. Jenkins sends the files to the Docker server over SSH.
5. The Docker server rebuilds the image and restarts the container on port 80.

## 👤 Author

**Haseeb Asghar**: Informatin & Engineering Technology student | Data Analyst | Learning DevOps
