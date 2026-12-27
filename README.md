# 🎓 OERMS - Online Exam & Result Management System

**OERMS** is a full-featured, microservices-based platform designed to manage the complete lifecycle of online examinations—from user registration and exam creation to attempt submission, grading, and analytics. It includes both backend services and a modern frontend for students and admins.

---

## 🏗️ System Architecture

OERMS follows a **microservices architecture** with event-driven communication and centralized authentication. Each service handles a specific domain.

### Key Components:

- **Service Registry (Eureka)**: Dynamic service discovery.
- **API Gateway (Spring Cloud Gateway)**: Single entry point for all requests, routing, and security.
- **Auth Server (OAuth2 + JWT)**: Centralized authentication and authorization.
- **Event Bus (Kafka)**: Asynchronous messaging between services.
- **Centralized Configuration (Future)**: Spring Cloud Config for environment-specific configs.

```
+----------------+      +-----------------+      +-----------------+
|   Web Client   |----->|   API Gateway   |----->| Service Registry|
+----------------+      +-------+---------+      +-----------------+
                                |
                                | Routes to...
                                |
          +---------------------+---------------------+
          |                     |                     |
+---------v-------+   +---------v-------+   +---------v-------+
|   Auth Server   |   |   User Service  |   |   Exam Service  |
+-----------------+   +-----------------+   +-----------------+
          |                     |                     |
          | (UserRegistered)    | (ExamPublished)     | (AttemptStarted)
          |                     |                     |
          +---------------------v---------------------+
                              |
                      +-------v--------+
                      |  Apache Kafka  |
                      +-------^--------+
                              |
          +---------------------+---------------------+---------------------+
          |                     |                     |                     |
+---------v---------+ +---------v---------+ +---------v---------+ +---------v-------------+
| Question Service  | | Attempt Service   | | Result Service    | | Notification Service |
+-------------------+ +-------------------+ +-------------------+ +---------------------+
```

---

## 🛠️ Microservices & Modules

| Service | Port | Description |
| :--- | :--- | :--- |
| `system-registry` | 8761 | Eureka server for service discovery |
| `api-gateway` | 8080 | Routes client requests to backend services |
| `auth-server` | 9000 | OAuth2 authentication, user & role management |
| `user-service` | 9001 | Handles user profiles and related data |
| `exam-service` | 9002 | Manages exam creation, scheduling, publishing |
| `question-service` | 9003 | Question bank management |
| `attempt-service` | 9004 | Records student exam attempts |
| `result-service` | 9005 | Grading and analytics |
| `notification-service` | 9006 | Sends email, WebSocket notifications |
| `common` | - | Shared DTOs, enums, events, and exceptions |

---

## ⚙️ Core Technologies

- **Backend**: Java 17, Spring Boot 3, Spring Cloud  
- **Frontend**: Next.js, React, Tailwind CSS  
- **Database**: PostgreSQL  
- **Caching**: Redis  
- **Messaging**: Apache Kafka  
- **Security**: Spring Security, OAuth2, JWT  
- **Service Discovery**: Netflix Eureka  
- **API Gateway**: Spring Cloud Gateway  
- **Build Tool**: Maven  
- **Containerization**: Docker & Docker Compose  

---

## 🚀 Getting Started

### 1. Infrastructure Setup

Use Docker Compose to run PostgreSQL, Redis, Kafka, and Zookeeper:

```bash
docker-compose up -d
```

---

### 2. Build Common Module

```bash
cd common
./mvnw clean install
cd ..
```

---

### 3. Run Backend Services

Start services in order:

1. **System Registry**  
```bash
cd system-registry
./mvnw spring-boot:run
```

2. **Auth Server**  
```bash
cd auth-server
./mvnw spring-boot:run
```

3. **API Gateway**  
```bash
cd api-gateway
./mvnw spring-boot:run
```

4. **Other Services** (User, Exam, Question, Attempt, Result, Notification)  
```bash
cd user-service
./mvnw spring-boot:run
# Repeat for other services
```

---

### 4. Frontend Setup

```bash
cd oerms-frontend
npm install
npm run dev
```

- Visit [http://localhost:3000](http://localhost:3000) for the frontend.

---

## 📄 API Documentation

All backend APIs are aggregated and documented via Swagger:

- **Swagger UI**: [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)

---

## 🎯 Features

- User registration, login, and role-based access  
- Exam creation, publishing, and scheduling  
- Question bank management  
- Student exam attempts with proctoring support  
- Automated grading and result analytics  
- Notifications (Email, WebSocket, etc.)  
- Event-driven architecture using Kafka

---

## 👨‍💻 Author

**Mohan Lal**  
Backend & Full-Stack Developer | Lifelong Learner  

- GitHub: [mhnuk2007](https://github.com/mhnuk2007)  
- LinkedIn: [linkedin.com/in/mhnuk2007](https://www.linkedin.com/in/mhnuk2007/)

---

## 📜 License

This project is licensed under the **MIT License**.


---

**Mohan Lal** · [Portfolio](https://mhnuk2007.tech/)
