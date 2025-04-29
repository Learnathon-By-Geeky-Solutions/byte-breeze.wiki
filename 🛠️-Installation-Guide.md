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
# 🧱 Step 2: Create .env File
Create a .env file in the project root to override application environment variables:

```env

# PostgreSQL DB
DB_URL=jdbc:postgresql://localhost:5432/quickdrop
DB_USERNAME=postgres
DB_PASSWORD=123456789

# File Upload Path
UPLOAD_PATH=uploads

# Remember Me Key (change in production)
REMEMBER_ME_KEY=your-strong-random-secret

# SSLCommerz (for sandbox/testing)
SSLCOM_BASE_URL=http://localhost:8080
SSLCOM_STORE_ID=storeid
SSLCOM_STORE_PASSWD=storepass
SSLCOM_VALIDATION_URL=https://sandbox.sslcommerz.com
SSLCOM_INIT_URL=https://sandbox.sslcommerz.com

# Observability (optional for advanced monitoring)
TRACING_URL=http://localhost:4318/v1/traces
LOKI_URL=http://localhost:3100/loki/api/v1/push
APPLICATION_BASE_URL=http://localhost:8080

```
# 🐳 Step 3: Run Docker Containers
Start PostgreSQL and Adminer using Docker Compose:

```bash

docker-compose up -d
```
📌 This will:

- Start PostgreSQL on localhost:5432

- Launch Adminer (DB UI) on http://localhost:9080/

# 🌐 Step 4: Setup Database (Optional)
Visit http://localhost:9080/ to access Adminer:

- System: PostgreSQL

- Server: postgres

- Username: postgres

- Password: 123456789

- Database: quickdrop

Make sure the database exists (quickdrop) or modify POSTGRES_DB in docker-compose.yml.

# ⚙️ Step 5: Build and Run the Application
Build and run your Spring Boot app:

```bash
./gradlew bootRun
```
OR

```bash

./gradlew build
java -jar build/libs/*.jar
```
# 📄 File Overview
✅ docker-compose.yml
- postgres: Sets up the main database container

- adminer: Simple browser UI for interacting with PostgreSQL

- network: Shared bridge network for service communication

✅ application.properties
- Uses ${VARIABLE} pattern to allow runtime injection via .env

- Cleanly separates secrets and host-dependent configurations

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
- Check .env variables are set correctly.

- If port 5432 is already in use, modify it in docker-compose.yml.

- Use docker logs postgres_db to view PostgreSQL errors.