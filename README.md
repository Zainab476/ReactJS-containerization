# 🐳 ReactJS Containerization

A step-by-step guide and implementation project demonstrating how to containerize a ReactJS web application using **Docker**, apply **Semantic Versioning** tags, and deploy the images to **Docker Hub**.

---

## 💡 Project Idea & Overview

The goal of this project is to take a single-page ReactJS web application and containerize it for consistent deployment across different environments. 

The workflow covers two distinct release cycles:
1. **Initial Release (`v1.0.0`):** Containerizing the base React application.
2. **Updated Release (`v1.0.1`):** Modifying application elements (such as updating the project title in the code) and packaging the update into a new semantically versioned container image.

---

## 🛠️ Tools & Technologies Used

* **Frontend:** React.js
* **Containerization Engine:** Docker Desktop / Docker Engine
* **Container Web Server:** Nginx (Alpine-based, used to serve static production builds)
* **Image Registry:** Docker Hub[cite: 10]
* **Version Control:** Git

---

## 🎯 Learning Objectives

* Write a production-ready multi-stage `Dockerfile` for a React app[cite: 10].
* Build Docker images and tag them using **Semantic Versioning** (`v1.0.0`, `v1.0.1`)[cite: 10].
* Push images to a public/private repository on **Docker Hub**[cite: 10].

---

## 🚀 Step-by-Step Implementation

### 1. Dockerfile Setup
Create a `Dockerfile` in the root directory using a multi-stage build strategy to optimize image size:

```dockerfile
# Stage 1: Build the React application
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Stage 2: Serve application using Nginx
FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
