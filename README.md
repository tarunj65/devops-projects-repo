# AWS EC2 Docker Web Server Deployment

This repository demonstrates how to build and host a containerised Nginx web server on an AWS EC2 Ubuntu instance using Docker.

## 🏗️ Architecture Diagram
![Architecture Diagram](assets/architecture.png)

## 🚀 Deployment Steps

1. **Launch EC2 Instance**: Created an Ubuntu 24.04 LTS instance on AWS.
2. **Configure Security Group**: Opened Inbound Port `80` (HTTP) from anywhere (`0.0.0.0/0`).
3. **Install Docker**: Connected via SSH and installed Docker Engine.
4. **Build & Run**: 
   - Created a custom `Dockerfile` using the base Nginx image.
   - Built the image and mapped host port 80 to container port 80.

## 📸 Verification & Screenshots

### Terminal Status
![Docker Status](assets/terminal-proof.png)

### Live Webpage
![Live Page](assets/web-proof.png)

