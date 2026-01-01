# Microservice Observable & Resilient

A microservices architecture demonstration project showcasing observability and resilience patterns using Spring Boot, Docker, and Resilience4j.

## Features

- **Book Service**: Manages book inventory with stock management
- **Pricing Service**: Provides dynamic pricing for books
- **Resilience Patterns**: Circuit Breaker and Retry mechanisms via Resilience4j
- **Observability**: Spring Boot Actuator for health checks and metrics
- **Database**: MySQL with persistent volumes
- **Multi-instance**: Multiple book-service instances for load testing

## Technologies

- **Java 17**
- **Spring Boot 3.3.0**
- **Spring Data JPA**
- **Resilience4j 2.2.0**
- **MySQL 8.4**
- **Docker & Docker Compose**

## Project Structure

```
.
├── book-service/          # Book management microservice
│   ├── src/
│   └── Dockerfile
├── pricing-service/       # Pricing microservice
│   ├── src/
│   └── Dockerfile
└── docker-compose.yml     # Multi-service orchestration
```

## Installation

### Prerequisites

- Docker and Docker Compose
- Java 17+ (for local development)
- Maven (for local development)

### Running with Docker Compose

1. Clone the repository:
```bash
git clone https://github.com/OsamaMansouri/Microservice-Observable-Resilient.git
cd Microservice-Observable-Resilient
```

2. Start all services:
```bash
docker compose up --build
```

3. Services will be available at:
   - Book Service: http://localhost:8081
   - Book Service (instance 2): http://localhost:8083
   - Book Service (instance 3): http://localhost:8084
   - Pricing Service: http://localhost:8082
   - MySQL: localhost:3306

### Stopping Services

```bash
# Stop services (keeps volumes)
docker compose down

# Stop and remove volumes
docker compose down -v
```

## API Endpoints

### Book Service

- `GET /api/books` - List all books
- `POST /api/books` - Create a new book
- `POST /api/books/{id}/borrow` - Borrow a book (decrements stock)

### Pricing Service

- `GET /api/prices/{bookId}` - Get price for a book
- `GET /api/prices/{bookId}?fail=true` - Force failure (for testing)

### Actuator Endpoints

- `GET /actuator/health` - Health check
- `GET /actuator/health/liveness` - Liveness probe
- `GET /actuator/health/readiness` - Readiness probe
- `GET /actuator/metrics` - Application metrics

## Resilience Features

- **Circuit Breaker**: Prevents cascading failures when pricing-service is down
- **Retry**: Automatic retry with configurable attempts and wait duration
- **Fallback**: Returns default price (0.0) when pricing-service is unavailable
- **Database Locking**: Pessimistic locking prevents race conditions in stock management

## Configuration

Resilience4j configuration is defined in `application.yml`:
- Retry: 3 attempts with 300ms wait duration
- Circuit Breaker: Opens after 50% failure rate with 10 call sliding window
