# 🚀 AI-powered health recommendation system – Microservices Project

---

## 📌 Overview
This project is an AI-powered health recommendation system built using microservices. It collects user details, symptoms, lifestyle data, and health activities, then uses AI to analyze the information and provide personalized health suggestions. With Spring Boot microservices, Kafka event processing, and Google Gemini AI, the system ensures accurate, real-time, and intelligent health insights for users.

Each service is modular, scalable, and follows clean microservice architecture principles.

---

## 📦 Services

---

### 🏠 API Gateway  
**🔹 Central entry point for all client requests**

- Acts as a **reverse proxy** routing requests to internal microservices.  
- Performs **JWT token validation** using Keycloak.  
- Secures the system through:
  - 🔐 Authentication & authorization
  - ⚡ Rate limiting (optional)
  - 🛡️ Centralized request filtering  
- Ensures consistent API structure for frontend & Postman clients.

---

### 🔐 Keycloak Identity Provider  
**🔹 Authentication & Authorization server**

- Manages **user login, signup, and tokens**.  
- Issues **JWT Bearer tokens** for secured APIs.  
- Supports:
  - 🔑 OAuth2 / OIDC  
  - 🔄 PKCE authentication for frontend  
  - 👥 User roles & permission mapping  
- Syncs user identity with internal **User Service**.

---

### 👤 User Service  
**🔹 Handles user-related data (Domain service)**

- 📝 Create & update user details  
- 🔗 Link Keycloak user ID with internal user profile  
- 🗄️ Uses **PostgreSQL** + Spring Data JPA  
- 🛡️ Accessible only through Gateway  
- 📂 Maintains clean separation between auth and domain data

---

### 📝 Activity Service  
**🔹 Stores user activities and triggers AI workflows**

- 🗄️ Uses **MongoDB** for flexible document storage  
- 📤 Publishes activity events to Kafka  
- 🔁 Interacts with User Service for user-related data  
- 🔍 Tracks actions such as:
  - Activity creation  
  - Email logs  
  - AI generation requests  

---

### 🤖 AI Service  
**🔹 Generates intelligent email replies using Google Gemini**

- 📥 Kafka Consumer (listens to activity events)  
- 🧠 Uses **Spring AI** to communicate with Google Gemini  
- 🧩 Processes prompts & user context for smart reply generation  
- 📄 Stores generated responses  
- 🔌 Serves APIs to fetch recommended email replies  

---

### 🔍 Eureka Service Discovery  
**🔹 Helps microservices find each other**

- Automatically registers all services  
- Removes need for hard-coded URLs  
- Enables load balancing  

---

### ⚙️ Config Server  
**🔹 Centralized configuration management**

- Stores all config files (Git-backed)  
- Simplifies environment-based configs  
- Updates service properties without redeployment  

---

## ⚙️ Tech Stack

- ☕ **Spring Boot (Microservices Architecture)**
- 🧩 Spring Cloud:
  - Eureka
  - Config Server
  - Gateway  
- 🔐 **Keycloak Authentication (OAuth2 + PKCE)**  
- 📩 **Apache Kafka**  
- 🗄️ Databases:
  - PostgreSQL (User)
  - MongoDB (Activity)  
- 🤖 **Google Gemini AI (via Spring AI)**  
- 🎨 Frontend (React)  
- 🐳 Docker 

---

## 📚 Dependencies

### 🛠 Backend – Spring Boot
- 🌱 `spring-boot-starter-web`
- 🗄️ `spring-boot-starter-data-jpa`
- 📦 `spring-boot-starter-data-mongodb`
- 💬 `spring-kafka`
- 🧭 `spring-cloud-starter-netflix-eureka-client`
- 🚪 `spring-cloud-starter-gateway`
- ⚙️ `spring-cloud-config-client`
- 🔐 `spring-boot-starter-oauth2-resource-server`
- 🤖 `spring-ai-google`

---

### 🔐 Keycloak & Security
- `keycloak-spring-boot-starter`
- `spring-security-oauth2-jose`
- JWT Decoders / Token Validators

---

### 📩 Messaging
- `spring-kafka`
- `kafka-clients`

---

### 🧠 AI Integration
- `spring-ai-core`
- `spring-ai-google-gemini`

---
