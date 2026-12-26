# donut-app-backend

REST API for a donut shop catalog. Built with Spring Boot 3.5, Spring Data JPA and PostgreSQL.

## Features

- CRUD for products (name, brand, price, color, image path, category)
- Filter by category
- Bean Validation on input (`400` on invalid data, `404` on unknown id)
- Integration tests with MockMvc and an in-memory H2 database
- GitHub Actions CI

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/api/products` | List products. Optional `?category=donuts` |
| GET | `/api/products/{id}` | Get one product |
| POST | `/api/products` | Create a product (`201`) |
| PUT | `/api/products/{id}` | Replace a product |
| DELETE | `/api/products/{id}` | Delete a product (`204`) |

Example:

```bash
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Glazed","brand":"Demo","price":25,"color":"beige","category":"donuts"}'
```

## Run locally

Requirements: JDK 17 and a PostgreSQL database named `donut-app-3b`.

```bash
export DB_URL=jdbc:postgresql://localhost:5432/donut-app-3b
export DB_USER=postgres
export DB_PASSWORD=your-password
./gradlew bootRun
```

## Test

```bash
./gradlew test
```

Tests use H2, so no database is needed.

## Structure

```
src/main/java/com/tecdesoftware/demo
├── controller/   REST endpoints
├── model/        JPA entity
└── repository/   Spring Data repository
```

## Notes

Coursework project. Authentication is not implemented, so do not expose it publicly as is.