.This guide walks you through setting up the Smart Delivery System using Docker and PostgreSQL with environment-based configuration.

# 📦 Prerequisites
Make sure you have the following installed:

- Docker & Docker Compose

- Java 17+

- Gradle (or use ./gradlew if wrapper included)

# 🧪 Step 1: Clone the Repository
```bash
git clone https://github.com/your-org/smart-delivery-system.git
cd smart-delivery-system
```

# 🐳 Step 2: Run Docker Containers
Start PostgreSQL and Adminer using Docker Compose:

```bash

docker-compose up -d
```
📌 This will:

- Start PostgreSQL on localhost:5432

- Launch Adminer (DB UI) on http://localhost:9080/


# ⚙️ Step 3: Build and Run the Application
Build and run your Spring Boot app:

```bash
./gradlew bootRun
```
OR

```bash

./gradlew build
java -jar build/libs/<jar file name>.jar
```
The app will start on the default port: http://localhost:8080


# 📄 File Overview
✅ docker-compose.yml
- postgres: Sets up the main database container

- adminer: Simple browser UI for interacting with PostgreSQL

- network: Shared bridge network for service communication

# 📊 Optional: Monitoring Integration
You can plug into these if running:

- Prometheus: localhost:8080/actuator/prometheus

- Loki / Grafana: See logs at ${LOKI_URL} if enabled

- OpenTelemetry: Set TRACING_URL for distributed tracing

🛑 To Stop Docker Containers
```bash

docker-compose down
```
# ❓ Troubleshooting
- Check environment variables in your local machine are set correctly.

- If port 5432 is already in use, modify it in docker-compose.yml.

- Use docker logs postgres_db to view PostgreSQL errors.