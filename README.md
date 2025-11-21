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

##🧾 Transaction Checks

Ensures a transaction is valid by confirming:

Sender and receiver exist

The sender has adequate balance

Values follow the required constraints

## 💽 H2 Database Persistence

Users, incentives, and processed transactions are stored using Spring Data JPA, enabling fast in-memory testing.

## 🔗 Incentive API Communication

Makes an HTTP POST call to an external incentive service and credits the incentive to the receiver.

