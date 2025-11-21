# 🚀 Midas-Systems
A Modular, Scalable, and Efficient System for Solving Shamir’s Secret Sharing Challenges

Midas-Systems is a Node.js-based project designed to decode multi-base encoded values and reconstruct hidden secrets using Lagrange Interpolation from Shamir’s Secret Sharing Scheme (SSS).
It supports reading JSON-based input files and recovering the secret from any valid subset

---

#🧠 Project Overview

The goal of Midas System is to provide a complete backend workflow that includes:

Kafka-based asynchronous communication

Transaction evaluation and persistence via JPA

Interaction with an external incentive API

Real-time balance retrieval

Step-by-step implementation guided by test cases (Tasks 1–5)

It serves as a perfect learning project for anyone exploring Spring Boot, microservices, distributed event flow, and backend engineering concepts.


---

# 🚀 Key Capabilities

## 📩 Kafka Message Consumer

Consumes transaction events from Kafka topics, deserializes the payload, and hands it off to the business layer.

#🧾 Transaction Checks

Ensures a transaction is valid by confirming:

Sender and receiver exist

The sender has adequate balance

Values follow the required constraints

# 💽 H2 Database Persistence

Users, incentives, and processed transactions are stored using Spring Data JPA, enabling fast in-memory testing.

# 🔗 Incentive API Communication

Makes an HTTP POST call to an external incentive service and credits the incentive to the receiver.

#📡 Balance Lookup API

A REST endpoint:

GET /balance?userId=<id> .  returns the latest stored balance for any user.

#🧪 End-to-End Test Coverage

Each task in the workflow is validated using automated tests covering Kafka consumption, validation logic, database operations, incentive handling, and final balance retrieval.

---

# 🧰 Tech Stack

Java 17

Spring Boot 3

Spring Web

Spring Data JPA

Spring Kafka

H2 In-Memory Database

Testcontainers (Kafka)

Maven

---

# 📘 Task Breakdown (JPMC Forage Program)
Task 1:

Environment setup, dependencies added, and base tests executed.

Task 2:

Develop Kafka consumer to read, parse, and log incoming transaction messages.

Task 3:

Integrate H2 database, validate transactions, and store processed records using JPA.

Task 4:

Connect to an external Incentive API, retrieve the incentive value, and update the beneficiary’s balance.

Task 5:

Implement a REST endpoint to fetch user balances and pass the final test suite.


---


# 📁 Directory Structure

src/

│

├── controller/          # REST endpoint for balance lookup

├── consumer/            # Kafka event listener

├── entity/              # User and TransactionRecord models

├── service/             # Validation, business logic, incentive handling

├── repository/          # Spring Data JPA repositories

└── MidasApplication     # Main application entry point


---

# ⚙️ System Flow

Kafka Event Arrives
The transaction message is consumed by the Kafka listener.

Business Validation
The system verifies users, checks their balances, and determines if the transfer is allowed.

Incentive Fetching
An HTTP POST call is made to /incentive to fetch the bonus amount.

Database Write
Transaction details and updated balances are stored in H2.

Balance Update
Sender balance decreases and receiver balance increases (plus incentive).

REST API Output
Any user’s current balance can be retrieved via the balance endpoint.


---

# 🏁 Conclusion

Midas System demonstrates how a real-time money movement backend is structured, using asynchronous messaging, persistent storage, external API calls, and REST services.
It’s an excellent blueprint for learning:

Distributed backend design

Event-driven architecture

Spring Boot microservice patterns

Realistic financial transaction flow

Ideal for students, backend developers, and those preparing for microservice-based interviews.
