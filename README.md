# Spring-Jms-Queue-Processor-Selector

## Overview

This project is a **multi-microservice demonstration** of **JMS (Java Message Service)** with **Apache ActiveMQ**, showcasing advanced features like **message selectors**, **priority levels**, **header-based filtering**, and **selective consumption**. It highlights how JMS can efficiently route and process messages based on custom criteria in a distributed system.

The core focus is on **decoupling producers from consumers** while enabling intelligent, selective processing without modifying message payloads.

## Real-World Scenario

In a logistics and tracking platform like **UPS** or **FedEx**:
- IoT sensors on packages continuously send status updates (temperature, location, shocks).
- Critical alerts (e.g., high temperature for perishables, tampering) must be processed immediately.
- Normal updates can be handled with lower priority.
- Processing resources should focus on urgent messages first.

Using JMS message selectors, high-priority consumers process only critical messages, while standard consumers handle the rest — improving throughput and responsiveness.

## Microservices Involved

| Service                        | Responsibility                                                                 | Port  |
|--------------------------------|--------------------------------------------------------------------------------|-------|
| **activemq**                   | Embedded/Dockerized ActiveMQ Artemis or Classic broker                         | 61616 / 8161 (web) |
| **eureka-server**              | Service discovery (optional, for scalability demo)                             | 8761  |
| **sensor-producer-service**    | Simulates IoT devices producing package status messages with custom headers    | 8081  |
| **high-priority-processor**    | Consumes only high-priority or specific type messages using selectors         | 8082  |
| **standard-processor**         | Consumes remaining messages (non-critical)                                     | 8083  |
| **alert-aggregator-service**   | Collects processed alerts for reporting and persistence                        | 8084  |

## Tech Stack

- Spring Boot 3.x
- Spring JMS
- Apache ActiveMQ (Artemis or Classic – Dockerized)
- Spring Cache Abstraction (optional for deduplication)
- PostgreSQL (for persisting processed alerts)
- Spring Cloud Netflix Eureka (service discovery)
- Micrometer + Actuator (metrics)
- Lombok
- Maven (multi-module)
- Docker & Docker Compose

## Docker Containers

```yaml
services:
  activemq:
    image: apache/activemq-classic:latest
    ports:
      - "61616:61616"   # JMS port
      - "8161:8161"     # Web console (http://localhost:8161/admin)
    environment:
      - ACTIVEMQ_CONFIG_MINMEMORY=512
      - ACTIVEMQ_CONFIG_MAXMEMORY=2048

  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: logistics
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"

  eureka-server:
    build: ./eureka-server
    ports:
      - "8761:8761"

  sensor-producer-service:
    build: ./sensor-producer-service
    depends_on:
      - activemq
      - eureka-server
    ports:
      - "8081:8081"

  high-priority-processor:
    build: ./high-priority-processor
    depends_on:
      - activemq
      - postgres
      - eureka-server
    ports:
      - "8082:8082"

  standard-processor:
    build: ./standard-processor
    depends_on:
      - activemq
      - postgres
      - eureka-server
    ports:
      - "8083:8083"

  alert-aggregator-service:
    build: ./alert-aggregator-service
    depends_on:
      - postgres
      - eureka-server
    ports:
      - "8084:8084"
```

Run with: `docker-compose up --build`

## JMS Selector & Priority Strategies

| Feature                  | Implementation Details                                                  |
|--------------------------|-------------------------------------------------------------------------|
| **Message Selectors**    | SQL92-style expressions: `priority = 'HIGH'` or `packageType = 'PERISHABLE'` |
| **JMS Priority**         | 0–9 levels (9 = highest), set via `setJMSPriority()`                    |
| **Custom Headers**       | `packageType`, `sensorId`, `alertLevel`, `region`                       |
| **Selective Consumption**| Separate listeners with different selector strings                     |
| **Transactions**         | Session transacted for atomic processing + DB persistence               |

## Key Features

- Dynamic message production with configurable headers and priority
- Multiple consumers with fine-grained message selectors
- Prioritized queue processing
- Idempotency via message ID tracking
- Persistence of critical alerts in PostgreSQL
- Metrics: messages processed per priority/selector
- ActiveMQ web console for queue monitoring
- Graceful handling of broker downtime (connection retry)

## Expected Endpoints

### Sensor Producer Service (`http://localhost:8081`)

| Method | Endpoint                        | Description                                      |
|--------|---------------------------------|--------------------------------------------------|
| POST   | `/api/sensors/send`             | Send a sensor message (body + headers: priority, packageType) |
| POST   | `/api/sensors/batch`            | Simulate burst of 100 messages                   |
| GET    | `/api/sensors/queues/status`    | Proxy to ActiveMQ queue stats                    |

### High-Priority Processor (`http://localhost:8082`)

| Method | Endpoint                        | Description                                      |
|--------|---------------------------------|--------------------------------------------------|
| GET    | `/api/alerts/high`              | List recently processed high-priority alerts     |
| GET    | `/actuator/metrics`             | View selector-specific processing counters       |

### Standard Processor (`http://localhost:8083`)

| Method | Endpoint                        | Description                                      |
|--------|---------------------------------|--------------------------------------------------|
| GET    | `/api/alerts/standard`          | List processed standard messages                 |

### Alert Aggregator Service (`http://localhost:8084`)

| Method | Endpoint                        | Description                                      |
|--------|---------------------------------|--------------------------------------------------|
| GET    | `/api/alerts`                   | All persisted alerts (searchable)                |
| GET    | `/api/alerts/stats`             | Stats by priority/type                           |

### ActiveMQ Web Console
- URL: `http://localhost:8161/admin`
- Username/Password: `admin/admin`

## Architecture Overview

```
IoT Devices / Clients
       ↓
Sensor Producer Service → JMS Messages (with headers/priority)
       ↓
            ActiveMQ Broker (Queues)
       ↓                       ↓
High-Priority Processor   Standard Processor
       (selector: priority='HIGH')   (no selector or low priority)
       ↓                       ↓
   Alert Aggregator ←────── PostgreSQL
```

**Message Flow Example**:
1. Producer sends message with `priority='HIGH'`, `packageType='PERISHABLE'`
2. High-Priority Processor consumes immediately (selector matches)
3. Standard Processor never sees it
4. Alert persisted and acknowledged

## How to Run

1. Clone the repository
2. Start Docker
3. `docker-compose up --build`
4. Access ActiveMQ console: `http://localhost:8161/admin`
5. Send test messages via POST to `/api/sensors/send`
6. Observe selective processing in logs and queues

## Testing Selectors

1. Send normal message → processed by standard-processor
2. Send high-priority → instantly picked by high-priority-processor
3. Check ActiveMQ console → queue depth drops only for matching consumers
4. Query aggregator → alerts segregated correctly

## Skills Demonstrated

- Deep understanding of JMS API and message headers
- Advanced message selectors (SQL92 syntax)
- Priority-based routing and processing
- Transactional and idempotent message handling
- Integration of JMS with Spring Boot (@JmsListener)
- Queue monitoring and operational visibility
- Scalable design for high-volume sensor data

## Future Extensions

- Durable subscriptions and topics
- Message grouping for ordered processing
- Dead Letter Queue for failed messages
- Integration with Kafka for hybrid messaging
- Distributed tracing across JMS

