# Products API

A Spring Boot REST API for managing products, built step by step during the **5COSC019W Object Oriented Programming** tutorials at the University of Westminster.

The project demonstrates core OOP ideas (inheritance, abstract classes, interfaces, polymorphism) and Spring concepts (Inversion of Control, dependency injection, and a layered controller → service → repository architecture).

## Features

- CRUD-style REST endpoints for products
- Product hierarchy: abstract `Product` with `DigitalProduct` and `PhysicalProduct` subclasses
- `Discountable` interface with different discount rules per product type
- Layered architecture with a `ProductRepository` interface and an in-memory implementation
- Constructor injection throughout (no field `@Autowired`)
- 404 JSON error responses via `ProductNotFoundException` and a global exception handler
- Swagger UI for trying out the API

## Tech Stack

| Tool | Version |
|---|---|
| Java | 25 |
| Spring Boot | 4.1.1 |
| Maven | via the included wrapper (`mvnw`) |
| springdoc-openapi | Swagger UI |

## Project Structure

```
src/main/java/uk/ac/westminster/products_api/
├── ProductsApiApplication.java      # Entry point (@SpringBootApplication)
├── ProductController.java           # REST endpoints for /products
├── ProductService.java              # Business logic
├── ProductNotFoundException.java    # Thrown when an id does not exist
├── GlobalExceptionHandler.java      # Turns exceptions into JSON 404 responses
├── Product.java                     # Abstract base class
├── DigitalProduct.java              # Product with download URL and file size
├── PhysicalProduct.java             # Product with weight and dimensions
├── Discountable.java                # Discount contract
├── Customer.java / Address.java / Person.java
├── CustomerController.java
├── HelloController.java
└── repository/
    ├── ProductRepository.java          # Storage contract (interface)
    └── InMemoryProductRepository.java  # HashMap-based implementation
docs/
├── uml/                     # UML class diagrams (PlantUML + PNG)
└── tutorial7-answers.md     # Written tutorial answers
DESIGN-NOTES.md              # Design justification (modularity, testability, swap test)
```

## Architecture

```
ProductController ──> ProductService ──> «interface» ProductRepository
                                                  ▲
                                                  ┆ implements
                                      InMemoryProductRepository
```

`ProductService` depends only on the `ProductRepository` interface, so the storage can be swapped (for example, to a database) without changing the service or controller. See [DESIGN-NOTES.md](DESIGN-NOTES.md) for the full reasoning.

## Getting Started

### Prerequisites

- JDK 25 or newer
- (Optional) IntelliJ IDEA

### Run the application

```bash
# Windows
mvnw.cmd spring-boot:run

# macOS / Linux
./mvnw spring-boot:run
```

Or open the project in IntelliJ and run `ProductsApiApplication`.

The server starts on **http://localhost:8080**.

### Swagger UI

Open **http://localhost:8080/swagger-ui.html** to explore and test every endpoint in the browser.

## API Endpoints

### Products

| Method | Endpoint | Description |
|---|---|---|
| GET | `/products` | List all products |
| GET | `/products/{id}` | Get one product (404 if not found) |
| POST | `/products` | Add a new digital product |
| DELETE | `/products/{id}` | Delete a product (404 if not found) |
| GET | `/products/search?name=...` | Search products by name |
| GET | `/products/summaries` | Get a one-line summary of each product |

### Other

| Method | Endpoint | Description |
|---|---|---|
| GET | `/customers/{id}` | Get a customer |
| GET | `/hello`, `/status`, `/goodbye` | Simple test endpoints |

### Example requests

**Add a product**

```bash
curl -X POST http://localhost:8080/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Effective Java (E-book)","price":34.99,"downloadUrl":"/downloads/effective-java.pdf","fileSizeMB":5.1}'
```

**Product not found**

```bash
curl http://localhost:8080/products/999
```

```json
{
  "timestamp": "2026-12-02T15:00:10.364",
  "status": 404,
  "error": "Not Found",
  "message": "Product with id 999 was not found"
}
```

## Tutorial Progress

| Tutorial | Topic |
|---|---|
| 1–3 | Spring Boot setup, REST controllers, Customer/Address association |
| 4 | Inheritance: `DigitalProduct` and `PhysicalProduct` extend `Product` |
| 5 | Abstract classes, polymorphism and the `Discountable` interface |
| 6 | Exception handling and 404 responses |
| 7 | Spring IoC, constructor injection and the `ProductRepository` interface |

## Author

**Danuja Dulanjaya** — [@danujadulanjaya005-dev](https://github.com/danujadulanjaya005-dev)
