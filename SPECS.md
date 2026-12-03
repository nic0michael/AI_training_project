# Training AI Project – Final Specification

## 1. Project Purpose

Build an eBusiness website for selling Damascus Steel Daggers.

This is an AI-assisted software development training project designed to demonstrate **structured AI brainstorming instead of vibe coding**.

The application will run locally on Windows and Linux laptops. It is not intended for production deployment.

The AI must use this specification and `AGENTS.md` when implementing the project.

## 2. Technology Stack

### Frontend
- Angular
- TypeScript
- HTML and CSS

### Backend
- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA
- Hibernate
- Hibernate HQL
- REST API

### Database
- PostgreSQL
- PostgreSQL runs inside a Docker container.
- Docker Compose using `compose.yaml`.

### API Documentation
- Swagger UI / OpenAPI for testing backend REST endpoints.

### Build Tools
- Gradle using Groovy DSL (`build.gradle`).
- Do not use Gradle Kotlin DSL (`build.gradle.kts`).
- Angular CLI for frontend.

## 3. Application Architecture

Use a simplified modular monolithic architecture.

Do not implement independently deployed microservices.

The backend must follow this request flow:

```text
Angular Frontend
       |
       | REST API
       |
       v
REST Controller
       |
       v
Service
       |
       v
Repository
       |
       v
Hibernate / HQL
       |
       v
PostgreSQL
```

### Backend Layers

**REST Controller**
- Handle HTTP requests and responses.
- Validate incoming requests.
- Return appropriate HTTP status codes.

**Service**
- Implement business logic.
- Handle business validation.
- Manage transactional operations.

**Repository**
- Handle database persistence.
- Use Spring Data JPA and Hibernate.
- Use parameterized HQL queries where appropriate.
- Never concatenate user input into query strings.

Keep the architecture simple and maintainable.

## 4. Product Catalogue

The product catalogue must contain exactly these product attributes:

1. Product name.
2. Product description.
3. Price.
4. Stock quantity.
5. Blade length.
6. Overall length.

Do not introduce additional product attributes without approval.

### Customer Product Functionality
- Browse products.
- Search products.
- View individual product details.
- View product prices and availability.

### Administrator Product Functionality
- Add products.
- Edit products.
- Update stock quantities.
- Soft-delete products.

### Product Deletion Rules

- Implement soft deletion.
- Soft-deleted products must not appear in the customer catalogue.
- Products referenced by orders must not be deleted.
- Preserve historical order information.

## 5. User Management

The application must support two user roles:

- CUSTOMER
- ADMIN

### Customer Functionality

- Register an account.
- Log in.
- Browse products.
- Search products.
- View product details.
- Manage shopping cart.
- Proceed to checkout.
- Place one order.

Customers must not have access to administrative functionality.

Customers must not be able to view order history.

### Administrator Functionality

- Log in.
- Add products.
- Edit products.
- Manage stock.
- Soft-delete eligible products.
- View customer orders.
- Manage customer orders.
- Change order statuses.

Administrator accounts must not be publicly self-registered.

## 6. Customer Information

Use typical e-commerce customer information fields.

Include appropriate fields for:

- Customer identification.
- First name.
- Last name.
- Email address.
- Password.
- Contact telephone number.
- Address information.

Email addresses must be unique.

Passwords must be securely hashed.

## 7. Authentication and Security

Use Spring Security and JWT authentication.

### JWT Requirements

- Issue a JWT after successful login.
- JWT expiration must be 30 minutes.
- Backend must validate JWT tokens on protected endpoints.
- Support CUSTOMER and ADMIN roles.
- Enforce authorization in the backend.

### Password Security

- Use BCrypt password hashing.
- Never store plain-text passwords.
- Never expose passwords through API responses.

### CORS

Configure CORS to allow communication between Angular and Spring Boot.

Do not rely on frontend security controls alone.

## 8. Shopping Cart

Customers must be able to:

- Add products to their shopping cart.
- Add multiple products.
- Change product quantities.
- Remove products.
- View cart contents.
- View calculated totals.

Validate product availability and stock quantities.

The shopping cart must not allow customers to purchase more stock than is available.

## 9. Checkout and Orders

The customer purchasing process ends at checkout.

**No payment processing will be implemented.**

Do not implement:
- Payment gateways.
- Payment simulations.
- Payment transactions.
- Payment-related integrations.

### Checkout Process

1. Customer reviews the shopping cart.
2. Customer proceeds to checkout.
3. System validates product availability.
4. System validates stock quantities.
5. System creates the order.
6. System saves order information in PostgreSQL.
7. System reduces stock quantities.
8. Customer receives order confirmation.

Stock validation, order creation and stock reduction must be handled transactionally.

### One Order Per Customer

A customer may create only ONE order during their lifetime in the system.

This rule applies even if the order is subsequently cancelled.

Enforce this business rule in the backend and database.

### Order Information

Use typical e-commerce order fields, including:

- Order ID.
- Customer reference.
- Order date.
- Order status.
- Order items.
- Product references.
- Product quantities.
- Product prices at the time of ordering.
- Order total.

Preserve historical product information required for existing orders.

### Order Statuses

Use these statuses:

- `NEW`
- `PROCESSING`
- `COMPLETED`
- `CANCELLED`

Administrators can manage order statuses.

Customers cannot view previous orders.

## 10. Database

Use one PostgreSQL database.

PostgreSQL must run inside a Docker container.

Use Hibernate/JPA for persistence.

Use HQL with parameterized queries where appropriate.

Database relationships and constraints must enforce important business rules.

Use transactions for operations involving multiple database changes.

## 11. Frontend Architecture

Organise Angular functionality into logical feature areas:

- Authentication.
- Products.
- Shopping Cart.
- Checkout.
- Customer.
- Administration.

### Angular Services

Use Angular services for REST API communication.

### JWT Interceptor

Implement an HTTP interceptor to attach JWT tokens to authenticated API requests.

### Route Guards

Implement route guards for:
- Authentication.
- Administrator access.
- Customer access.

Backend authorization remains mandatory.

Use reactive forms where appropriate.

Follow the Angular coding standards in `AGENTS.md`.

## 12. Application Configuration

Use Spring Boot configuration files for backend configuration.

Use `.env` files for Docker environment configuration.

Use `compose.yaml` for Docker Compose.

Never hardcode credentials, passwords or secrets.

Do not commit sensitive configuration.

## 13. Application Ports

Use the following ports:

| Application | Port |
|---|---:|
| Angular frontend | 8095 |
| Spring Boot backend | 8090 |
| PostgreSQL | 5432 |
| Swagger UI | Spring Boot port 8090 |

Do not use ports 80 or 8080.

## 14. Application Startup

The application must be launchable on both Windows and Linux laptops.

Provide the necessary startup and shutdown scripts.

### Windows

Provide Windows batch files (`.bat`) to:
- Start PostgreSQL.
- Start Spring Boot.
- Start Angular.
- Stop the application.

### Linux

Provide shell scripts (`.sh`) to:
- Start PostgreSQL.
- Start Spring Boot.
- Start Angular.
- Stop the application.

Use Docker Compose to manage PostgreSQL.

The scripts must provide useful error messages when prerequisites or services are unavailable.

## 15. Swagger and API Testing

Provide Swagger UI using Spring Boot OpenAPI integration.

Swagger must allow developers to:

- Inspect available REST endpoints.
- View request and response structures.
- Test REST endpoints.
- Test authenticated endpoints using JWT.
- Test administrator and customer functionality.

Swagger UI must be documented in the README.

## 16. Development and Testing Standards

`AGENTS.md` is the authoritative source for coding, architecture, testing and repository policies.

All generated code must follow its requirements.

### Backend Testing

- JUnit 5.
- AssertJ.
- Mockito.
- JaCoCo.
- Arrange / Act / Assert.
- Red–Green–Refactor TDD.

Aim for 100% applicable line and branch coverage where practical.

### Frontend Testing

- Use the testing framework configured by the Angular project.
- Test components, services, pipes and validators.
- Test successful and unsuccessful API responses.
- Test error handling and invalid inputs.

### TDD

Follow the prescribed TDD cycle:

1. Red: Write one failing test.
2. Green: Implement the minimum code to pass.
3. Refactor: Improve the implementation while keeping tests green.

Run tests after every change.

Never claim that tests or builds passed unless they were actually executed.

## 17. README.md

The AI must create and maintain `README.md`.

The README must contain a **Quick Start** chapter near the top.

### Quick Start

Include:

1. Project prerequisites.
2. Required software installations.
3. Environment configuration.
4. Starting PostgreSQL.
5. Starting Spring Boot.
6. Starting Angular.
7. Accessing the website.
8. Accessing Swagger UI.
9. Testing backend REST endpoints.
10. Stopping the application.

Provide separate instructions for Windows and Linux.

Document the required startup and shutdown scripts.

## 18. Implementation Rules

- Follow `AGENTS.md`.
- Follow this `SPECS.md`.
- Use Gradle with Groovy DSL (`build.gradle`).
- Do not use Gradle Kotlin DSL (`build.gradle.kts`).
- Do not introduce unapproved technologies.
- Do not invent additional business requirements.
- Do not introduce unnecessary complexity.
- Prefer simple, maintainable solutions.
- Ask for clarification when requirements are unclear.
- Implement only explicitly approved functionality.
- Do not perform unrelated refactoring.
- Do not run Git commands or commit changes.
- A human reviewer must review changes before committing.

## 19. Outstanding Decisions for Final Review

The following details should be clarified before implementation:

1. **Order cancellation and stock:** Define whether cancelling an order restores the stock quantities.
2. **Administrator creation:** Define how the first administrator account is created.
3. **JWT storage:** Decide whether Angular stores the token in memory or browser storage.
4. **Customer addresses:** Confirm whether one address or separate billing and delivery addresses are required.
5. **Product prices:** Confirm the currency, for example ZAR.
6. **Product sales restrictions:** Establish appropriate lawful-use, age and access restrictions before adapting the training project for real customers.

These outstanding decisions must not be guessed during implementation. Ask the user for clarification where they affect the implementation.

## 20. Implementation Phases

The project must be developed in phases.

Each phase must be implemented and tested before proceeding to the next phase.

### Phase 1 – Backend Development

Build the complete Spring Boot backend only.

Requirements:

- Implement all backend functionality defined in this specification that belongs to the backend.
- Implement REST APIs.
- Implement PostgreSQL database persistence.
- Configure PostgreSQL using Docker Compose.
- Implement JWT authentication and role-based authorization.
- Implement CORS configuration.
- Implement Swagger/OpenAPI for testing backend REST endpoints.
- Implement backend validation and error handling.
- Implement the backend tests required by `AGENTS.md`.
- Follow all development and testing policies in `AGENTS.md`.
- Use Gradle with Groovy DSL.

The backend must be independently runnable and testable through Swagger UI.

Provide the required Windows batch files and Linux shell scripts to start and stop the backend and PostgreSQL.

Create the `README.md` with a Quick Start chapter near the top, documenting how to start the backend, PostgreSQL and access Swagger UI.

**Do not implement the Angular frontend during this phase.**

Phase 1 is complete only when the backend has been built, relevant tests have been executed, and the REST endpoints can be tested through Swagger UI.

### Phase 2 – Frontend Development

Only begin frontend development after Phase 1 has been completed and the backend has been tested through Swagger UI.

Implement the Angular frontend according to this specification.

Requirements:

- Implement the Angular feature areas defined in this specification.
- Integrate Angular with the existing Spring Boot REST APIs.
- Implement JWT authentication and route guards.
- Implement the customer and administrator interfaces.
- Implement frontend testing according to `AGENTS.md`.
- Follow the project's existing conventions and approved technology stack.

Do not unnecessarily modify or rewrite the completed backend.

Update `README.md` to document the complete application, including frontend startup and usage on Windows and Linux.

### Phase 3 – Integration and Verification

Verify the complete application.

Requirements:

- Verify Angular-to-Spring Boot communication.
- Verify CORS configuration.
- Verify JWT authentication and authorization.
- Verify customer and administrator access restrictions.
- Verify product catalogue functionality.
- Verify shopping cart and checkout.
- Verify order creation and stock management.
- Verify database persistence.
- Run relevant frontend and backend tests.
- Verify Windows and Linux startup and shutdown scripts.
- Update README documentation where necessary.

Do not claim successful integration or testing unless the relevant checks have actually been executed.
