# VProfile Microservices Containerization - DevOps Portfolio Project

[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)
[![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)](https://nginx.org/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat&logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)
[![Memcached](https://img.shields.io/badge/Memcached-2C3A3E?style=flat&logo=memcached&logoColor=white)](https://memcached.org/)
[![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=java&logoColor=white)](https://www.java.com/)

## 🎯 Project Overview

This project demonstrates **containerized multi-tier microservices infrastructure** using Docker and Docker Compose. It showcases my ability to orchestrate complex backend environments with **Infrastructure as Code (IaC)** and containerization best practices.

### 🎓 Learning Context
*This project was completed as part of my DevOps learning journey, inspired by Imran Teli's course, and serves as a hands-on artifact to demonstrate practical DevOps and containerization skills.*

## 🚀 Key Achievements

- ✅ **Multi-container orchestration** with Docker Compose
- ✅ **Service isolation and reproducibility** via Docker
- ✅ **Zero-manual configuration** deployment process
- ✅ **Production-like microservices stack** simulation
- ✅ **Cross-platform compatibility** (Mac, Linux, Windows)

## 🛠️ Technology Stack

| Category            | Technology         | Purpose                        |
|---------------------|-------------------|--------------------------------|
| **Containerization**| Docker            | Service packaging & isolation  |
| **Orchestration**   | Docker Compose    | Multi-service management       |
| **Database**        | MySQL             | Data persistence               |
| **Caching**         | Memcached         | Performance optimization       |
| **Message Queue**   | RabbitMQ          | Asynchronous communication     |
| **App Server**      | Tomcat (Java WAR) | Java application hosting       |
| **Web Server**      | Nginx             | Reverse proxy & load balancing |

## 🎯 Project Objectives

Simulate a complete backend infrastructure using Docker containers, with automated provisioning of each service using Dockerfiles and Compose.

This project demonstrates:
- 🔧 **Infrastructure automation** using Docker Compose
- 🐧 **Linux system administration** via containerization
- 🏗️ **Multi-tier backend service deployment**
- 🌐 **Network and service discovery configuration**
- ☕ **WAR build and deployment** of a Java Spring application

## 🏗️ Process Overview

![Infrastructure Diagram](./assets/process.png)

### Infrastructure Components
- **Frontend Layer**: Nginx (Load Balancer & Reverse Proxy)
- **Application Layer**: Tomcat (Java Application Server)
- **Caching Layer**: Memcached (Performance Optimization)
- **Message Queue**: RabbitMQ (Asynchronous Communication)
- **Database Layer**: MySQL (Data Persistence)

## ⚙️ Prerequisites

Make sure the following are installed on your system:
- **Docker**
- **Docker Compose**
- **Git**

## 🚀 Getting Started

1. **Clone this project:**

```bash
git clone https://github.com/egnicolas/docker-containerizing-microservice-project.git
cd docker-containerizing-microservice-project
```

2. **Build and start the environment:**

```bash
docker compose up --build
```

This command will build all images and launch all containers automatically.

## 🔧 Automated Service Provisioning

Each service is provisioned through Dockerfiles and orchestrated by Docker Compose.

**Provisioned components:**
1. **MySQL (vprodb)** – Automated MySQL install, schema import, persistent volume
2. **Memcached (vprocache01)** – Installed and configured on port 11211
3. **RabbitMQ (vpromq01)** – Auto-installed with default admin user
4. **Tomcat + Java WAR (vproapp)** – WAR deployed via Dockerfile
5. **Nginx (vproweb)** – Reverse proxy config applied automatically

## 🌍 Accessing the Application

Once all containers are up, access the deployed app via:

```
http://localhost
```

> **Default Credentials:**  
> Username: `admin_vp`  
> Password: `admin_vp`

## 📁 Project Structure

```
docker-containerizing-microservice-project/
├── Docker-files/                 # Dockerfiles for each service
│   ├── app/                      # App (Tomcat/Java) Dockerfile
│   ├── db/                       # MySQL Dockerfile & SQL
│   └── web/                      # Nginx Dockerfile & config
├── assets/
│   └── process.png               # Architecture diagram
├── Jenkinsfile                   # CI/CD pipeline definition
├── pom.xml                       # Maven project descriptor
├── docker-compose.yml            # Multi-container orchestration
├── README.md
└── src/
    ├── main/
    │   ├── java/                 # Java source code
    │   ├── resources/            # Application configs & SQL
    │   └── webapp/               # Web resources (static, JSP, etc.)
    └── test/                     # Unit & integration tests
```

## 🧠 Why This Project?

This project reflects my skills in:
- **Containerization and orchestration** with Docker & Compose
- **Linux provisioning and configuration**
- **Multi-service orchestration**
- **Basic networking and service discovery**
- **Java backend deployment practices**

It serves as a hands-on demonstration of core DevOps and containerization concepts.

## 🏁 Next Steps & Improvements

**Technical Enhancements:**
- Migrate to declarative IaC tools (Ansible, Terraform)
- Implement CI/CD pipelines with Jenkins/GitHub Actions
- Add comprehensive monitoring (Prometheus, Grafana, ELK Stack)
- Orchestrate with Kubernetes for production-grade deployments
- Implement security scanning and compliance checks

**Architecture Improvements:**
- Add high availability and load balancing
- Implement backup and disaster recovery strategies
- Add SSL/TLS encryption and security hardening
- Create infrastructure diagrams and network topology documentation

## 📝 Portfolio Note

This project serves as a learning demonstration and portfolio piece showcasing practical DevOps and containerization skills. The original architecture and methodology are based on Imran Teli's course content. This implementation demonstrates my ability to understand, adapt, and execute complex infrastructure automation tasks.

**Skills Demonstrated:**
- Infrastructure as Code (IaC) principles
- Multi-tier application deployment
- Linux system administration
- Service orchestration and automation
- Version control and documentation practices