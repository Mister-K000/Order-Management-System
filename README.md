# Order Management System

An academic web application for managing customer orders and order items, built with Java, Spring Boot, Bootstrap 5, and H2 Database.

This repository is a reconstructed implementation based on a February 2026 academic project. It is not a verbatim recovery of the original source code. The exact field names, package layout, and dependency versions were selected for this reconstruction.

## Features

- Create, view, update, and delete orders (CRUD).
- Add multiple products to an order, with quantities and unit prices.
- Preview totals in the browser and calculate authoritative totals on the backend.
- Store orders and their items in a local H2 database using Spring Data JPA.
- Validate incoming JSON and return appropriate HTTP status codes.
- Responsive Bootstrap-based web interface.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Backend | Java 17, Spring Boot 3.4.2 |
| API | Spring Web, REST, JSON |
| Data | Spring Data JPA, Hibernate, H2 |
| Frontend | HTML5, Bootstrap 5, JavaScript Fetch API |
| Build | Maven |
| API testing | Thunder Client or curl |

## Architecture

```mermaid
flowchart LR
    A[Browser / Bootstrap UI] -->|Fetch API / JSON| B[OrderController]
    B --> C[OrderRepository]
    C --> D[(H2 Database)]
```

An `Order` has many `OrderItem` records. JPA cascade and orphan removal keep items consistent when an order changes or is deleted. Jackson reference annotations illustrate the entity relationship; the API returns DTOs to avoid recursive serialization and expose only the intended fields.

## Project Structure

```text
Order-Management-System/
├── pom.xml
├── README.md
├── .gitignore
└── src/main/
    ├── java/com/example/ordermanagement/
    │   ├── OrdermanagementApplication.java
    │   ├── Order.java
    │   ├── OrderItem.java
    │   ├── OrderRepository.java
    │   └── OrderController.java
    └── resources/
        ├── application.properties
        └── static/
            ├── index.html
            └── script.js
```

## Getting Started

Requirements: JDK 17 or newer, Maven 3.6.3 or newer, and a web browser. Internet access is needed for the first Maven dependency download and for Bootstrap's CDN stylesheet.

Open a terminal in the directory containing `pom.xml`:

```bash
java -version
mvn -version
mvn spring-boot:run
```

Open <http://localhost:8080>. Spring Boot serves the frontend and API on the same origin, so no separate frontend server or CORS configuration is needed. Do not open `index.html` directly using `file://`.

On Windows, if `mvn` is not recognized, install Maven and add its `bin` directory to PATH, then reopen the terminal. A Maven Wrapper is not included in this reconstruction.

To build a JAR:

```bash
mvn clean package
java -jar target/ordermanagement-0.0.1-SNAPSHOT.jar
```

H2 saves local data under `data/` relative to the working directory. To change the port, edit `server.port` in `application.properties` and use the new port in the browser/API client.

## REST API

Base URL: `http://localhost:8080/api/orders`

| Method | Endpoint | Expected status |
| --- | --- | --- |
| GET | `/api/orders` | 200 OK |
| GET | `/api/orders/{id}` | 200 OK |
| POST | `/api/orders` | 201 Created |
| PUT | `/api/orders/{id}` | 200 OK |
| DELETE | `/api/orders/{id}` | 204 No Content |

Invalid input is rejected with HTTP 400. Unknown IDs return HTTP 404.

### Create an order

In Thunder Client, choose POST, enter the base URL, select JSON body, and send:

```json
{
  "customerName": "Demo Customer",
  "items": [
    {"productName": "Notebook", "quantity": 2, "price": 35.50},
    {"productName": "Pen", "quantity": 3, "price": 10.00}
  ]
}
```

Expected total: `101.00` (2 × 35.50 + 3 × 10.00). The response contains generated order and item IDs, customer name, items, and total. The client does not supply a total.

### Update an order

Use PUT `/api/orders/{id}` with a real ID returned by POST or GET and the same JSON structure. PUT replaces the full item list. To delete, use DELETE with that ID.

### Suggested manual test sequence

1. POST a new order and record its ID and total.
2. GET the order and check its saved items.
3. PUT new quantities and verify the recalculated total.
4. Refresh the page and confirm the change is persisted.
5. DELETE the order; GET the same ID and expect 404.
6. POST a negative price or zero quantity and expect 400.

These are expected behaviors and suggested test cases, not recorded results from the original coursework.

## Future Improvements

- Product inventory and order status tracking.
- Search, filters, pagination, and sales reports.
- Authentication and role-based authorization.
- Automated integration tests and production database configuration.

## Project Status

Academic prototype reconstructed from the documented coursework. The frontend JavaScript syntax and project XML were checked locally. The Spring Boot application has not been compiled or tested end-to-end in the reconstruction environment because Maven and its dependencies were unavailable. Verify the API and browser UI on your machine before presenting the repository as a working portfolio project.
