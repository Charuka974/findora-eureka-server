# Findora Eureka Server (Service Registry)

## Student Information
- **Student Name:** Charuka Hansaja[cite: 2]
- **Student ID:** c44073838[cite: 2]
- **Slack Handle:** Charuka (`U0BF12U29NF`)[cite: 2]
- **GCP Project ID:** findora-cloud-platform[cite: 2]

---

## Project Description
The Eureka Service Registry component provides service discovery and registration capabilities across the Findora cloud platform. It allows microservices (`user-service`, `item-service`, `media-service`) and the `api-gateway` to dynamically register and discover each other without hardcoded IP addresses.

## Technology Stack
- **Language:** Java 25[cite: 2]
- **Framework:** Spring Boot, Spring Cloud Netflix Eureka Server[cite: 2]
- **Process Manager:** PM2[cite: 2]
- **Port:** `8761`[cite: 2]

## Setup / Getting Started Instructions
```bash
# Build the project
mvn clean package -DskipTests

# Run locally on port 8761
java -jar target/eureka-server-0.0.1-SNAPSHOT.jar