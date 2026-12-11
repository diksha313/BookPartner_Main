# Book Partner Portal — Backend

## Project Overview

Book Partner Portal is a full-stack publishing management application developed as a five-member team project during Capgemini internship training.

The application provides a centralized platform for managing authors, publishers, books, stores, jobs and associated publishing information.

## Technology Stack

- Java
- Spring Boot
- Spring Data JPA
- Spring Data REST
- Hibernate
- MySQL
- Aiven Cloud Database
- Maven
- Git and GitHub

## Application Modules

| Module | Functionality |
|---|---|
| Authors | Manage author records and view associated books |
| Publishers | Manage publishing houses and related information |
| Stores | Manage stores and associated discounts |
| Jobs | Manage job designations and associated employee information |
| Titles | Manage book titles and royalty information |

## Key Features

- RESTful API development
- GET, POST and PUT operations
- Centralized cloud database
- Entity relationships and database joins
- Derived query methods
- Projections for customized API responses
- Input validation and exception handling
- Pagination and search functionality
- Modular backend architecture

## Project Architecture

```text
Frontend Application
        |
     REST API
        |
Spring Boot Backend
        |
Spring Data JPA / REST
        |
 Aiven Cloud MySQL
```

## My Individual Contribution — Authors Module

Developed the Authors module using Spring Boot and Spring Data REST.

Responsibilities included:

- Author entity and repository development
- Retrieving, creating and updating author records
- Implementing projections and derived query methods
- Input validation and exception handling
- Establishing relationships between authors, titleauthor and titles tables
- Retrieving associated book information
- Integrating backend APIs with the frontend
- Contributing to centralized database configuration and project integration

## Running the Application

1. Clone the repository.
2. Open the BookStore Maven project in IntelliJ IDEA.
3. Configure the MySQL database connection using environment variables.
4. Build and run the Spring Boot application.

```bash
mvn clean package -DskipTests
mvn spring-boot:run
```

Backend API base URL:

```text
http://localhost:8085/api
```

Database credentials are not included in this README.

## Frontend Repository

[Book Partner Portal — Frontend](https://github.com/diksha313/Book-Partner-Frontend)

## Project Team

- Diksha Prabhu — Authors
- Afzal — Publishers
- Aniket — Stores
- Pooja — Jobs
- Pranali — Titles

## Project Status

Completed — December 2026.

Developed as part of Capgemini internship training.
