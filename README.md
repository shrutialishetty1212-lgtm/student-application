# student-application
EasyCRUD Application (Docker + AWS EC2 + RDS)
 Project Overview

EasyCRUD is a full-stack CRUD application deployed on AWS using:

Frontend (Dockerized)
Backend (Spring Boot) (Dockerized)
MySQL Database (AWS RDS)

The application demonstrates how to deploy a production-like setup using EC2 + Docker + RDS.

 Architecture
User → Frontend (Port 81) → Backend (Port 8080) → RDS MySQL
Prerequisites
AWS Account
EC2 Instance (Ubuntu/Amazon Linux)
RDS MySQL Database
Required Ports (Security Groups)
22 → SSH
80/81 → Frontend
8080 → Backend
3306 → MySQL
 Setup Instructions
 
## 1. Connect to EC2
```bash
ssh ec2-user@<your-public-ip>
```

## 2. Install Docker
```bash
sudo apt update
```
```bash
sudo apt install docker.io -y
```
```bash
sudo systemctl start docker
```
```bash
sudo systemctl enable docker
```

## 3.Clone Repository
```bash
git clone https://github.com/<your-username>/EasyCRUD-Updated.git
```
```bash
cd EasyCRUD-Updated
```

4.Configure Backend
```bash
cd backend
```
```bash
nano src/main/resources/application.properties
```

Update:
```bash
spring.datasource.url=jdbc:mysql://<rds-endpoint>:3306/<dbname>
spring.datasource.username=admin
spring.datasource.password=<password>
```

5. Build & Run Backend
```bash
docker build -t backend:v1 .
```
```bash
docker run -d -p 8080:8080 --name backend backend:v1
```

6.Configure Frontend
```bash
cd ../frontend
```
```bash
nano .env
```

7. Build & Run Frontend
```bash
docker build -t frontend:v1 .
```
```bash
docker run -d -p 81:80 --name frontend frontend:v1
```
