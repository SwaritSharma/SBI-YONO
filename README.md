# 🏦 SBI YONO Banking Backend 🚀

A **secure, scalable banking backend system** inspired by SBI YONO, built using **Spring Boot + JWT Authentication**.
This project simulates real-world banking operations with strong security, validations, and transactional integrity.

---

## ✨ Features

🔐 **Authentication & Security**

* JWT-based authentication system
* Secure REST APIs using Spring Security
* Stateless session management

🏦 **Account Management**

* Open account with minimum ₹1000 validation
* Unique account number generation
* Update email & mobile number
* Close account functionality

💸 **Transactions**

* Deposit money
* Withdraw money
* Transfer funds between accounts (Transactional 💯)
* Insufficient balance handling

🧾 **Bank Services**

* Apply for Debit Card / Cheque Book / Passbook
* Restriction: Only one of each service per user

⚠️ **Exception Handling**

* Global exception handling
* Clean API error responses

---

## 🧠 Tech Stack

| Technology      | Usage                          |
| --------------- | ------------------------------ |
| Spring Boot     | Backend Framework              |
| Spring Security | Authentication & Authorization |
| JWT             | Secure Token-based Login       |
| MySQL           | Database                       |
| JPA/Hibernate   | ORM                            |
| Maven           | Build Tool                     |

---

## 🔐 API Security

* Public APIs:

    * `/auth/register`
    * `/auth/login`

* Secured APIs:

    * `/account/**` (Require JWT Token)

---

## 🚀 API Endpoints

### 🔓 Auth APIs

```http
POST /auth/register
POST /auth/login
```

### 🔒 Account APIs

```http
POST   /account/deposit
POST   /account/withdraw
POST   /account/transfer
POST   /account/service
PUT    /account/update-contact
GET    /account/balance
GET    /account/me
DELETE /account/close
```

---

## 🧪 Sample Request

### Register

```json
{
  "username": "user1",
  "password": "123456",
  "mobileNumber": "9999999999",
  "email": "user1@gmail.com",
  "initialDeposit": 1000
}
```

---

## 🔐 JWT Usage

Add token in headers:

```text
Authorization: Bearer YOUR_TOKEN
```

---

## ⚙️ Setup Instructions

1. Clone repo:

```bash
git clone https://github.com/your-username/sbi-yono-backend.git
```

2. Configure MySQL in `application.properties`

3. Run project:

```bash
mvn spring-boot:run
```

4. Use Postman to test APIs

---

## 💡 Key Highlights

✔️ Secure backend using JWT
✔️ Clean layered architecture
✔️ Transaction-safe money transfer
✔️ Industry-level validation & exception handling
✔️ Real-world banking simulation

---

## 🏆 Project Impact

This project demonstrates:

* Backend system design
* Secure API development
* Real-world problem solving
* Production-level coding practices

---

## 👨‍💻 Author

**Divyesh Thakur**
💼 Aspiring Full Stack Developer

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
# SBI-YONO
