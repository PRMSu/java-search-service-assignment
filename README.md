
# Java Search Service Assignment

Two Spring Boot microservices:
1. Inventory Service – provides product data
2. Search Service – filters products priced under $50 using Java Stream API

## How to Run
Inventory Service:
cd inventory-service
mvn spring-boot:run

Search Service:
cd search-service
mvn spring-boot:run

API:
GET http://localhost:8082/api/search
