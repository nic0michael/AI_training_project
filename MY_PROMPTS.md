# Training AI Project
I need to create a AI Training Project
let me first create two files before we start

## We have the following files
1. AGENTS.md this have our policies for building and testing code frontend and backend code
2. INITIAL_SPECS.md this file contain the initial spec for the student to begin brainstorming with the AI
3. SPECS.md an empty file the student will ultimately populate this file to create the final spec after brainstorming with the AI
FINAL_SPECS.md an empty file the student will ultimately populate this file to create the final spec after brainstorming with the AI as a backup of the SPECS.md file
4. MY_PROMPTS.md I the trainer will save all my prompts in this file as I attempt t build this project to give the students a history of how I built this project in brainstorm conversaition wir the AI
5. README.md This file will be populated by the AI when building the project

## INITIAL_SPECS.md Contains the following content:
# USING AI BRAINSTORMING INSTEAD OF VIBE CODING
We want to build a eBusiness website to sell Damascus Steel Daggers

## Teck Stack
Java 21
Spring Boot micro services
Postgress database running inside a Docker container
Provide a SWAGGER for testing the backend

Discuss this initial spec with me now and rate my answers out of 10
do not write anything till instructed to do so

---

# MY_PROMPTS.md
# AI Training Project – Brainstorming History

This document records the brainstorming process used to develop `SPECS.md` for the AI Training Project.

It captures the original project prompt, the questions asked by the AI, the answers and decisions provided by the developer, and the instructions used to move from brainstorming to implementation planning.

The conversation is presented chronologically. Where the original wording is available, it is preserved. Where only the recorded decision is available, the exchange is summarised rather than presented as a verbatim transcript.

---

# Chapter 1 – Initial Project Specification

## Developer's initial prompt

```text
# USING AI BRAINSTORMING INSTEAD OF VIBE CODING
We want to build a eBusiness website to sell Damascus Steel Daggers

## Teck Stack
Java 21
Spring Boot micro services
Postgress database running inside a Docker container
Provide a SWAGGER for testing the backend
```

## Developer's instruction

```text
Now discuss this spec with me do not write anything till instructed to do so.
```

## AI's response

The AI started a brainstorming session, asking questions one at a time to discover the requirements before writing any project files.

The intention was to clarify the project scope, technology choices, architecture, functionality, security, database, testing and implementation approach.

---

# Chapter 2 – Project Scope

## AI's question

What is the intended customer base and geographical market for the eBusiness website?

---

## Developer's answer

The project is intended as a local educational exercise running on the developer's laptop.

There is no requirement for production hosting or cloud deployment.

PostgreSQL will run inside a Docker container.

---

## AI's interpretation

The project is a locally running training application. The objective is to demonstrate how to use AI brainstorming to establish requirements before asking AI to implement the application.

---

# Chapter 3 – Product Information

## AI's question

Which product information should be stored for each dagger?

---

## Developer's answer

Only the following product fields are required:

1. Product name
2. Product description
3. Price
4. Stock quantity
5. Blade length
6. Overall length

Ignore other product attributes.

---

## AI's assessment

<text>10/10</text>

The product information requirements were clearly defined, with an explicit instruction not to introduce additional product fields.

---

# Chapter 4 – Customer Functionality

## AI's question

Which customer-facing functions should the application provide?

---

## Developer's answer

The application must allow customers to:

- Browse the product catalogue.
- Search for products.
- View individual product details.
- Add products to a shopping cart.
- Place an order.
- Register and log in.

---

## AI's question

Should customers and administrators have different responsibilities and permissions?

---

## Developer's answer

Yes. The application will have two roles:

**CUSTOMER**

- Browse products.
- Search products.
- View product details.
- Manage a shopping cart.
- Place an order.
- Register and log in.

**ADMIN**

- Add products.
- Edit products.
- Delete products.
- Manage stock.
- View and manage customer orders.

---

# Chapter 5 – Frontend and Backend Architecture

## AI's question

Which frontend technology should be used?

---

## Developer's answer

Angular.

---

## AI's question

Should the backend consist of independently deployed microservices, as suggested in the original specification?

---

## Developer's answer

Use a modular monolithic Spring Boot application instead of independently deployed microservices.

---

## AI's question

How should the backend be structured?

---

## Developer's answer

Use the following architecture:

```text
REST Controller
      |
    Service
      |
  Repository
      |
Hibernate / HQL
      |
  PostgreSQL
```

---

## Additional backend requirements

- Use Hibernate and HQL.
- Use parameterized HQL queries.
- Do not concatenate user input into queries.
- Keep the backend structured in logical layers.

---

# Chapter 6 – Database and Persistence

## AI's question

How many databases should the application use, and where should PostgreSQL run?

---

## Developer's answer

Use one PostgreSQL database running inside a Docker container.

---

## Additional decisions

- Use Spring Data JPA and Hibernate.
- Use PostgreSQL as the database.
- Use Docker Compose to manage PostgreSQL.
- Use a `compose.yaml` file.
- Use database constraints where appropriate.
- Use transactions for operations that must succeed or fail together.

---

# Chapter 7 – Authentication and Security

## AI's question

Should the application require authentication?

---

## Developer's answer

Yes. Use JWT authentication.

---

## AI's question

Which roles should be supported?

---

## Developer's answer

Two roles:

- CUSTOMER
- ADMIN

---

## AI's question

How should passwords be protected?

---

## Developer's answer

Use BCrypt password hashing.

---

## Additional security decisions

- Issue a JWT when a user logs in.
- JWT tokens expire after 30 minutes.
- The backend must validate JWTs when protected endpoints are accessed.
- Enforce CUSTOMER and ADMIN permissions on the backend.
- Administrators must not be able to register through public administrator registration.
- Configure CORS to allow Angular to communicate with the Spring Boot backend.

---

# Chapter 8 – Shopping Cart

## AI's question

What shopping cart functionality should be provided?

---

## Developer's answer

The shopping cart must support multiple products.

Customers must be able to:

- Add products to the cart.
- Change product quantities.
- Remove products.
- View cart contents.
- View calculated totals.

Stock availability must be validated.

---

## Additional checkout decision

Stock must be checked again when the customer checks out. The application must not rely only on the stock validation performed when adding products to the cart.

---

# Chapter 9 – Checkout and Orders

## AI's question

Should the application integrate with a payment gateway?

---

## Developer's answer

No payment processing is required.

There must be no payment gateway or payment simulation. The customer journey ends at checkout.

---

## AI's question

What should happen when an order is placed?

---

## Developer's answer

At checkout:

1. Validate available stock.
2. Create the order.
3. Reduce the available stock.

These operations must be handled in a database transaction so that they succeed or fail together.

---

## AI's question

Which order statuses should be supported?

---

## Developer's answer

Use these statuses:

- NEW
- PROCESSING
- COMPLETED
- CANCELLED

Administrators must be able to manage order statuses.

---

## AI's question

Should customers be able to view their previous orders?

---

## Developer's answer

No customer-facing order history is required.

Orders must still be stored in PostgreSQL so administrators can view and manage them.

---

## AI's question

How many orders may a customer place?

---

## Developer's answer

One order per customer for the lifetime of the customer account.

Even if the order is cancelled, the customer cannot place another order.

---

## Additional order requirements

- Enforce the one-order-per-customer rule in the backend.
- Enforce the rule at database level as well.
- Store the product price at the time of ordering.
- Store the order items and quantities.
- Store the order total.
- Keep order information available to administrators.

---

# Chapter 10 – Customer Information

## AI's question

Which customer details should be stored?

---

## Developer's answer

Use typical customer information fields.

The proposed customer information includes:

- Customer ID.
- First name.
- Last name.
- Email address.
- Password.
- Contact telephone number.
- Address information.

---

## Additional decisions

- Email addresses must be unique.
- Passwords must be hashed using BCrypt.
- Customer information must be protected by the application's security rules.

---

# Chapter 11 – Product Deletion

## AI's question

How should product deletion work, particularly when a product has already been ordered?

---

## Developer's answer

Use soft deletion, but products must not be deleted when they are in an order.

---

## Resulting requirements

- Use soft deletion for products.
- Products referenced by orders must be protected from deletion.
- Soft-deleted products must not appear in the customer catalogue.
- Preserve historical product information associated with orders.

---

# Chapter 12 – Angular Application Structure

## AI's question

How should the Angular frontend be organised?

---

## Developer's answer

Organise the frontend by functional features.

---

## Agreed feature areas

- Authentication.
- Products.
- Shopping Cart.
- Checkout.
- Customer.
- Administration.

---

## Additional frontend requirements

- Use Angular API services to communicate with the backend.
- Use a JWT HTTP interceptor.
- Use route guards for authentication and role-based access.
- Use reactive forms where appropriate.
- Enforce permissions on the backend as well; frontend route guards are not a replacement for backend security.

---

# Chapter 13 – Testing and Development Standards

## AI's question

Which testing tools and development practices should be used?

---

## Developer's answer

Follow the development and testing standards defined in `AGENTS.md`.

Do not invent a separate testing approach or introduce an unapproved testing stack.

---

## Existing development standards

The project must follow `AGENTS.md`, including:

- Test-Driven Development (TDD).
- JUnit 5.
- AssertJ.
- Mockito.
- JaCoCo.
- Arrange, Act, Assert testing structure.
- Positive and negative test cases.
- Exception-path testing.
- Angular testing using the configured framework.
- Running the relevant tests after changes.
- Reporting actual test results rather than claiming tests passed without running them.

---

## Swagger requirement

Swagger/OpenAPI must be available for testing backend REST endpoints.

The backend must be testable independently of the Angular frontend.

---

# Chapter 14 – Application Configuration

## AI's question

Where should application configuration and database configuration be maintained?

---

## Developer's answer

Use Spring Boot configuration files and a `.env` file for Docker configuration.

Use `compose.yaml` for Docker Compose.

---

## Additional requirements

- Do not hardcode secrets.
- Keep configuration separate from application code.
- Use the agreed application ports.

---

# Chapter 15 – Application Ports

## AI's question

Which ports should the application use?

---

## Developer's answer

The agreed ports are:

| Component | Port |
|---|---:|
| Angular frontend | 8095 |
| Spring Boot backend | 8090 |
| PostgreSQL | 5432 |
| Swagger | Served by the backend on port 8090 |

Do not use ports 80 or 8080.

---

# Chapter 16 – Startup and Shutdown

## AI's question

How should the application be started and stopped?

---

## Developer's answer

Provide startup and shutdown scripts for both Windows and Linux.

---

## Agreed requirements

- Windows batch files (`.bat`).
- Linux shell scripts (`.sh`).
- Scripts to start and stop PostgreSQL, Spring Boot and Angular as applicable.
- Docker Compose manages PostgreSQL.
- Provide useful error messages when startup fails.

---

# Chapter 17 – README Documentation

## AI's question

What documentation should the project provide?

---

## Developer's answer

The project must have a `README.md` file.

The Quick Start chapter must appear near the beginning of the README.

---

## Quick Start requirements

Document:

1. Prerequisites.
2. Installation and setup.
3. Configuration.
4. Starting PostgreSQL.
5. Starting the Spring Boot backend.
6. Starting the Angular frontend.
7. Accessing the application.
8. Accessing Swagger.
9. Testing REST endpoints.
10. Stopping the application.

Provide separate Windows and Linux instructions.

---

# Chapter 18 – Administrator Account

## AI's question

Should administrators be allowed to register through the public registration functionality?

---

## Developer's answer

No.

Administrator accounts must not be publicly self-registered.

---

# Chapter 19 – Gradle Build Configuration

## Developer's instruction

Use Gradle, but do not use Kotlin.

---

## Agreed decision

Use Gradle with the Groovy DSL.

The backend build file must be:

```text
build.gradle
```

Do not use:

```text
build.gradle.kts
```

---

# Chapter 20 – Outstanding Decisions

During the brainstorming process, some details were identified but not fully decided.

These must not be guessed by the AI during implementation.

The following items were left for final review:

- Whether cancelling an order restores stock.
- How the first administrator account is created.
- Where the JWT is stored by the Angular application.
- Whether customer addresses are represented by one address or separate billing and delivery addresses.
- Which currency is used for product prices.
- Any additional lawful-use, age or access restrictions that would be required before adapting the training project for real-world dagger sales.

The AI must ask before making decisions about unspecified requirements.

---

# Chapter 21 – Moving from Brainstorming to SPECS.md

## Developer's instruction

The brainstorming decisions must be captured in a formal `SPECS.md` file.

The purpose of the file is to become the canonical requirements document used by AI when implementing the application.

The developer also established the following project files:

| File | Purpose |
|---|---|
| `AGENTS.md` | Development, coding and testing instructions |
| `INITIAL_SPECS.md` | Initial project specification supplied to the AI |
| `SPECS.md` | Requirements agreed during brainstorming |
| `FINAL_SPECS.md` | Backup copy of the final specification |
| `MY_PROMPTS.md` | Record of the prompts and brainstorming process |
| `README.md` | Project documentation, populated during implementation |

---

## Developer's instruction about implementation

The implementation must follow the requirements in `SPECS.md` and the development standards in `AGENTS.md`.

The AI must not introduce unapproved requirements, technologies or architectural decisions.

---

# Chapter 22 – Implementation in Phases

## Developer's instruction

The implementation must be divided into phases so that the student can use a short prompt to instruct the AI to implement each phase.

The phases must be completed and tested before moving to the next phase.

---

## Phase 1 – Backend

**Developer's requirement:**

Implement the backend only.

The backend must be independently runnable and testable through Swagger.

Requirements:

- Implement the Spring Boot backend.
- Implement the REST endpoints.
- Implement database persistence.
- Configure PostgreSQL using Docker Compose.
- Implement authentication and authorisation.
- Configure JWT and CORS.
- Provide Swagger/OpenAPI.
- Implement backend validation and error handling.
- Follow the testing requirements in `AGENTS.md`.
- Use Gradle Groovy DSL.
- Provide the appropriate Windows and Linux scripts for starting and stopping the backend and PostgreSQL.
- Update the README with backend setup, startup and Swagger instructions.

**Important restriction:**

Do not implement Angular during Phase 1.

**Completion condition:**

The backend must build successfully, relevant tests must be executed, and the REST endpoints must be independently testable through Swagger.

---

## Phase 2 – Frontend

**Developer's requirement:**

Only begin Phase 2 after Phase 1 has been completed and the backend has been tested through Swagger.

Requirements:

- Implement the Angular frontend.
- Implement the agreed feature areas.
- Integrate Angular with the existing backend REST APIs.
- Implement authentication and JWT handling.
- Implement route guards and role-based frontend navigation.
- Implement the customer and administrator interfaces.
- Follow the frontend testing requirements in `AGENTS.md`.
- Update the README with complete application startup and usage instructions.

**Important restriction:**

Do not unnecessarily rewrite or replace the completed backend.

---

## Phase 3 – Integration and Verification

**Developer's requirement:**

Verify that the completed Angular frontend and Spring Boot backend work together.

Verify:

- Angular-to-backend communication.
- CORS configuration.
- JWT authentication.
- Customer and administrator permissions.
- Product functionality.
- Shopping cart functionality.
- Checkout and order creation.
- Stock management.
- Database persistence.
- Application startup and shutdown scripts.
- README instructions.
- Relevant backend and frontend tests.

Do not claim that tests have passed unless they have actually been executed.

---

# Chapter 23 – Final Implementation Prompt

The brainstorming process resulted in a structured specification and a phased implementation plan.

The student can use the following short prompts to instruct the AI to work on each phase.

## Phase 1 prompt

```text
Build Phase 1 based on AGENTS.md and SPECS.md.
```

---

## Phase 2 prompt

```text
Build Phase 2 based on AGENTS.md and SPECS.md.
Only start after Phase 1 has been completed and tested through Swagger.
```

---

## Phase 3 prompt

```text
Build Phase 3 based on AGENTS.md and SPECS.md.
Verify the integration and functionality of the completed application.
```

---

# Chapter 24 – Outcome of the Brainstorming Exercise

The original request was a short description of an eBusiness website with a proposed technology stack.

Through structured brainstorming, the developer and AI progressively established:

- The project scope and operating environment.
- The product data requirements.
- Customer and administrator functionality.
- The frontend and backend technologies.
- The application architecture.
- Database and persistence requirements.
- Authentication and security.
- Shopping cart and checkout behaviour.
- Order rules and statuses.
- Testing and development standards.
- Configuration and application ports.
- Startup and shutdown scripts.
- Documentation requirements.
- A phased implementation strategy.

The resulting `SPECS.md` provides the agreed requirements for implementation, while `AGENTS.md` provides the rules the AI must follow when writing and testing code.

The key objective of this exercise is to demonstrate that **AI-assisted software development should begin with structured brainstorming and agreed requirements, rather than immediately asking AI to generate code.**

---


