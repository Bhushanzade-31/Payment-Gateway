# Payment Gateway

A backend application for handling and managing online payment transactions using REST APIs.

## Features

* Create and process payments
* Track payment status
* Manage transactions
* RESTful APIs
* Database integration
* Error handling and validation

## Tech Stack

* **Java**
* **Spring Boot**
* **MySQL**
* **REST API**
* **Maven**

## Setup

```bash
git clone https://github.com/Bhushanzade-31/Payment-Gateway.git
cd Payment-Gateway
mvn spring-boot:run
```

Configure your database credentials in `application.properties` before running.

## API

| Method | Endpoint             | Description      |
| ------ | -------------------- | ---------------- |
| POST   | `/api/payments`      | Create payment   |
| GET    | `/api/payments/{id}` | Get payment      |
| GET    | `/api/payments`      | Get transactions |

## Author

**Bhushan Zade**
