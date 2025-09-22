# 🍕 Where's My Pizza? – Distributed Restaurant Order Management

Welcome to "Where's My Pizza?", a showcase of building a modern, distributed restaurant order management system using **microservices** and **message queues**. This project simulates a pizzeria workflow: from order placement, through kitchen processing, to real-time status tracking, illustrating how independent services can coordinate in a real-world scenario.

## Key Features

- **Microservices:** Each part of the system is an independent Go service with its own responsibility.
- **Message Brokering:** Services interact asynchronously via **RabbitMQ**, allowing for scalable, loosely-coupled communication.
- **Work Queues & Pub/Sub:** Implements both direct task distribution (Work Queue) and broadcast updates (Publish/Subscribe).
- **Reliable Persistence:** Uses **PostgreSQL** for durable storage of orders and status updates.
- **Robustness:** Graceful shutdowns and transactional database operations ensure system integrity.
- **Observability:** Structured, machine-readable logs for easy troubleshooting.

---

## System Layout

```
+------------------+       +-------------------+
|   HTTP Client    |-----> |   Order Service   |
+------------------+       +-------------------+
                                 |   |  (RabbitMQ: New Orders)
                                 v   |
                          +-------------------+
                          |   RabbitMQ        |
                          +-------------------+
                                 |   ^
                                 v   |  (Order Updates)
+------------------+       +-------------------+       +------------------+
| Kitchen Worker   |<----->|  PostgreSQL DB    |<----->| Tracking Service |
+------------------+       +-------------------+       +------------------+
       |                                         ^
       +-----------------------------------------+
                   |
         +----------------------+
         | Notification Service |
         +----------------------+
```

**Services:**
- **Order Service:** Receives incoming orders (HTTP), validates and saves them, then sends them to the queue.
- **Kitchen Worker:** Listens for new orders, updates their status as they're processed, and persists changes.
- **Tracking Service:** Exposes a read-only API to check order status/history and worker statuses.
- **Notification Subscriber:** Listens for all order status changes to demo real-time updates (could be extended for customer notifications).
- **RabbitMQ:** Message bus for decoupled service communication.
- **PostgreSQL:** Reliable data store for all order and worker data.

---

## Getting Started

### Prerequisites

- **Go** (latest recommended)
- **Docker** & **Docker Compose** (for infrastructure)
- **Make** (for automation)

### Setup Steps

1. **Clone the repository:**
    ```sh
    git clone https://alem-platform.git/ykozhan/wheres-my-pizza.git
    cd wheres-my-pizza
    ```

2. **Start the infrastructure:**
    ```sh
    docker-compose up -d
    ```

3. **Build the executable:**
    ```sh
    make build
    ```

4. **Configure the application:**
    - Copy `config_example.yaml` to `config.yaml`
    - Edit as needed for your environment.

---

## Running Services

Each service is run by setting the `--mode` flag on the binary.
Start each one in a separate terminal.

### Order Service

```sh
./restaurant-system --mode=order-service --port=3000 --max-concurrent=50
```

### Kitchen Worker

- **General Worker:**
    ```sh
    ./restaurant-system --mode=kitchen-worker --worker-name="chef_mario" --prefetch=1 --heartbeat-interval=30
    ```
- **Specific Order Type (e.g. dine_in):**
    ```sh
    ./restaurant-system --mode=kitchen-worker --worker-name="chef_anna" --order-types="dine_in"
    ```

### Tracking Service

```sh
./restaurant-system --mode=tracking-service --port=3002
```

### Notification Subscriber

Multiple instances can be run:
```sh
./restaurant-system --mode=notification-subscriber
```

---

## API Reference

### Order Service

- **Create Order**
    - `POST /orders`
    - Example body:
      ```json
      {
        "customer_name": "Jane Doe",
        "order_type": "takeout",
        "items": [
          { "name": "Margherita Pizza", "quantity": 1, "price": 15.99 },
          { "name": "Caesar Salad", "quantity": 1, "price": 8.99 }
        ]
      }
      ```
    - Example request:
      ```sh
      curl -X POST http://localhost:3000/orders \
        -H "Content-Type: application/json" \
        -d '{ "customer_name": "Jane Doe", "order_type": "takeout", "items": [ { "name": "Margherita Pizza", "quantity": 1, "price": 15.99 }, { "name": "Caesar Salad", "quantity": 1, "price": 8.99 } ] }'
      ```

### Tracking Service

- **Get order status:**  
  `GET /orders/{order_number}/status`
- **Order history:**  
  `GET /orders/{order_number}/history`
- **All kitchen worker statuses:**  
  `GET /workers/status`

---