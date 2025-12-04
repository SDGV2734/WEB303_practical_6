# Student Café Microservices Platform

A microservices reference application for a student café, implemented in Go with gRPC and PostgreSQL. An HTTP API Gateway translates REST requests to gRPC calls and routes them to separate backend services for user, menu, and order management.

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    API Gateway (HTTP)                        │
│                      :8080                                   │
└────────┬─────────────┬─────────────┬──────────────────────┘
         │             │             │
    ┌────▼────┐   ┌────▼─────┐  ┌───▼──────┐
    │  User   │   │   Menu   │  │  Order   │
    │ Service │   │ Service  │  │ Service  │
    │ (gRPC)  │   │  (gRPC)  │  │  (gRPC)  │
    │ :9091   │   │  :9092   │  │  :9093   │
    └────┬────┘   └────┬─────┘  └───┬──────┘
         │             │             │
    ┌────▼────┐   ┌────▼─────┐  ┌───▼──────┐
    │ User DB │   │  Menu DB │  │ Order DB │
    │ (PG)    │   │   (PG)   │  │  (PG)    │
    └─────────┘   └──────────┘  └──────────┘
```

### Services

- **API Gateway** — HTTP → gRPC translation and routing

  - Port: `8080` (HTTP)

- **User Service** — user management (gRPC)

  - Port: `9091`
  - DB: `user_db` (port `5434`)

- **Menu Service** — menu item management (gRPC)

  - Port: `9092`
  - DB: `menu_db` (port `5433`)

- **Order Service** — order processing (gRPC)
  - Port: `9093`
  - DB: `order_db` (port `5435`)
  - Calls User and Menu services as needed

## 📋 API Endpoints

### User Endpoints

```
POST   /api/users              - Create a new user
GET    /api/users/{id}         - Get user by ID
GET    /api/users              - Get all users
```

### Menu Endpoints

```
POST   /api/menu               - Create a new menu item
GET    /api/menu/{id}          - Get menu item by ID
GET    /api/menu               - Get all menu items
```

### Order Endpoints

```
POST   /api/orders             - Create a new order
GET    /api/orders/{id}        - Get order by ID
GET    /api/orders             - Get all orders
```

## 🚀 Getting Started

### Prerequisites

- Docker & Docker Compose
- Go 1.18+ (development)
- PostgreSQL 13+ (only if not using Docker)
- Protocol Buffers compiler (when editing .proto files)

### Quick Start (Docker Compose)

Start all services and databases:

```bash
docker-compose up -d
```

Service endpoints:

- API Gateway: http://localhost:8080
- User service (gRPC): localhost:9091
- Menu service (gRPC): localhost:9092
- Order service (gRPC): localhost:9093

Databases (local ports): `user_db`=5434, `menu_db`=5433, `order_db`=5435

### Local development

Start only databases:

```bash
docker-compose up -d user-db menu-db order-db
```

Generate protobuf code (if .proto changed) and download Go modules:

```bash
cd student-cafe-protos && make generate

cd ../api-gateway && go mod download
cd ../user-service && go mod download
cd ../menu-service && go mod download
cd ../order-service && go mod download
```

Run services in separate terminals:

```bash
# User
cd user-service && go run main.go

# Menu
cd menu-service && go run main.go

# Order
cd order-service && go run main.go

# API Gateway
cd api-gateway && go run main.go
```

## 🧪 Testing

Integration tests:

```bash
cd tests/integration && go test -v
```

E2E:

```bash
cd tests/e2e && go test -v
```

Run all tests for a service:

```bash
cd user-service && go test -v ./...
cd menu-service && go test -v ./...
cd order-service && go test -v ./...
```

Open pre-generated coverage reports:

```bash
open user-service/coverage.html
open menu-service/coverage.html
open order-service/coverage.html
```

## 🔧 Project Structure

Key directories:

- `api-gateway/` — HTTP to gRPC gateway
- `user-service/`, `menu-service/`, `order-service/` — backend services
- `student-cafe-protos/` — .proto files and generated Go code
- `tests/` — integration and E2E tests

Top-level files: `docker-compose.yml`, `Makefile`, `README.md`

## 🐳 Docker Compose

`docker-compose.yml` starts:

- three PostgreSQL containers (`user_db`, `menu_db`, `order_db`)
- four Go services (API gateway and three backend services)
- a shared Docker network for service communication

Environment variables for each service are defined in the compose file and default to sensible local values (DB host, credentials, gRPC ports, and peer addresses).

## 📝 Example Requests

Create a user:

```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com","is_cafe_owner":false}'
```

Get all users:

```bash
curl http://localhost:8080/api/users
```

Create a menu item:

```bash
curl -X POST http://localhost:8080/api/menu \
  -H "Content-Type: application/json" \
  -d '{"name":"Espresso","description":"Strong Italian coffee","price":3.50}'
```

Create an order:

```bash
curl -X POST http://localhost:8080/api/orders \
  -H "Content-Type: application/json" \
  -d '{"user_id":1,"items":[{"menu_item_id":1,"quantity":2}]}'
```

## 🔌 Protocol Buffers

Protobuf definitions live under `student-cafe-protos/proto/` (menu, order, user). If you change `.proto` files, regenerate Go stubs:

```bash
cd student-cafe-protos && make generate
```

Generated code is placed in `student-cafe-protos/gen/go/`.

## 🛠️ Build & Deployment

Build all images:

```bash
make build
```

Or build images individually with `docker build -f <service>/Dockerfile -t <tag> .`.

Bring up the full stack with Docker Compose:

```bash
docker-compose up -d
docker-compose logs -f
docker-compose down
docker-compose down -v  # remove volumes
```

## 📚 Technology

- Language: Go 1.18+
- HTTP router: Chi
- RPC: gRPC + Protocol Buffers
- DB: PostgreSQL 13
- Containerization: Docker & Docker Compose
- Testing: Go testing package

Dependencies are declared in each service's `go.mod` file.

## 🤝 Contributing

1. Create a new branch for your feature
2. Make your changes
3. Run tests: `make test`
4. Commit and push
5. Create a pull request

## 📝 License

This project is part of the coursework for Web303 (Practical 5 & 6).

## 🆘 Troubleshooting

### Services can't connect to each other

- Ensure all services are running
- Check the `cafe-network` is created: `docker network ls`
- Verify service addresses in Docker Compose

### Database connection errors

- Ensure database containers are running: `docker-compose ps`
- Check database credentials in environment variables
- Verify database ports are not in use

### gRPC connection refused

- Ensure services are listening on correct ports
- Check firewall rules
- Verify service startup logs: `docker-compose logs <service-name>`

### Port conflicts

- Change ports in `docker-compose.yml` and service `.env` files
- Or stop other services using those ports

## 📞 Support

For issues or questions, check the logs:

```bash
docker-compose logs -f <service-name>
```

---

**Last Updated**: November 2025
