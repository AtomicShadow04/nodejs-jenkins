# Node.js CI/CD Pipeline with Jenkins & Docker

A complete CI/CD pipeline for a simple Node.js web application using Jenkins and Docker. The pipeline automatically installs dependencies, runs tests, builds a Docker image, and pushes it to DockerHub whenever a build is triggered.

---

## Tech Stack

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## Project Structure

```
nodejs-jenkins/
├── Jenkinsfile            # Jenkins pipeline definition
├── Dockerfile             # Docker image instructions
├── index.js               # Express app (routes)
├── server.js              # App entry point
├── index.test.js          # Unit tests (Node built-in test runner)
└── package.json           # Project metadata and scripts
```

---

## Application

A minimal Express.js REST API with two endpoints:

| Endpoint | Response |
|---|---|
| `GET /` | `{ "message": "Hello World!" }` |
| `GET /health` | `{ "status": "ok" }` |

---

## CI/CD Pipeline

Defined in the `Jenkinsfile` at the root of the repo. The pipeline runs five sequential stages:

```
Checkout → Install Dependencies → Run Tests → Build Docker Image → Push to DockerHub
```

### Stage Breakdown

**1. Checkout**
Pulls the latest code from the GitHub repository.

**2. Install Dependencies**
Runs `npm install` to install all required Node.js packages.

**3. Run Tests**
Runs `npm test` using Node's built-in `node:test` runner. If tests fail, the pipeline stops and the Docker stages are skipped.

**4. Build Docker Image**
Builds a Docker image from the `Dockerfile` and tags it as `atomicshadow04/nodejs-demo-app:latest`.

**5. Push to DockerHub**
Logs into DockerHub using Jenkins credentials and pushes the built image to the registry.

---

## Jenkins Setup

### Prerequisites
- Jenkins 2.x installed on Windows
- Java 21 (Temurin LTS)
- Node.js 20.x
- Docker Desktop

### Plugins Required
- Pipeline
- NodeJS Plugin
- Docker Pipeline
- Git Plugin

### Tools Configuration
Go to **Manage Jenkins → Tools → NodeJS installations** and add:
- Name: `NodeJS-20`
- Version: `20.x`
- Install automatically: ✅

### Credentials Configuration
Go to **Manage Jenkins → Credentials → System → Global credentials → Add Credentials:**
- Kind: `Username with password`
- Username: your DockerHub username
- Password: your DockerHub access token
- ID: `dockerhub-credentials`

---

## Key Challenges & Fixes

**`sh` commands not found on Windows**
Jenkins pipelines use `sh` by default which is Linux-only. Fixed by replacing all `sh` commands with `bat` and environment variables from `$VAR` to `%VAR%`.

**Docker credential store issue**
Jenkins runs as a Windows service under a different user account, so it couldn't access Docker Desktop's credential store. Fixed by logging in directly with credentials inside the pipeline using `withCredentials` and bypassing the credential store.

**Port conflict on installation**
Default port 8080 was already in use. Jenkins was configured to run on port 8090 instead.

---

## Dockerfile

The app is containerized using a lightweight `node:20-alpine` base image. It copies the source files, installs production dependencies, exposes port 3000, and starts the server.

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

---

## Running Locally

```bash
# Install dependencies
npm install

# Start the server
npm start

# Run tests
npm test
```

Server runs at `http://localhost:3000`

---

## Jenkins vs GitHub Actions

| | GitHub Actions | Jenkins |
|---|---|---|
| Hosted | GitHub's servers | Your own machine |
| Config file | `.github/workflows/main.yml` | `Jenkinsfile` |
| Language | YAML | Groovy |
| Commands | `run: npm install` | `bat 'npm install'` |
| Secrets | GitHub repository secrets | Jenkins credentials store |
| Trigger | Automatic on push | Manual / Poll SCM |
| Cost | Free for public repos | Free but self-hosted |
| Setup | Zero setup | Requires full installation |

---

## Key Concepts Demonstrated

- **CI (Continuous Integration)** — automated dependency install and testing on every build
- **CD (Continuous Deployment)** — automated Docker build and push on passing tests
- **Jenkinsfile** — pipeline as code, version controlled alongside the application
- **Jenkins Credentials** — secure credential management without hardcoding sensitive values
- **Containerization** — packaging the app into a portable Docker image
- **DockerHub** — remote container image registry for storing and distributing images
