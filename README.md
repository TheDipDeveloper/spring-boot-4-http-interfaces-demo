# Spring Boot 4 — HTTP Interfaces Tutorial (Video 4)

This repository accompanies **Video #4** of the Spring 7 & Spring Boot 4 YouTube series on the **Dip Developer** channel.

In this tutorial, we explore how **Spring Framework 7** and **Spring Boot 4** simplify **service-to-service communication** using the new **HTTP Interfaces** feature.  
We build a small **Todo API** that communicates with an external service and compare the **traditional approach** with the **modern, declarative approach**.

---

## 🚀 What This Project Demonstrates

This project clearly shows how **HTTP Interfaces remove boilerplate** and improve readability, maintainability, and scalability in real-world applications.

### You will learn:
- How to migrate from **RestTemplate** to **RestClient** (future-proof approach)
- How to create **declarative HTTP interfaces** without writing implementation code
- How `@ImportHttpServices` replaces manual `HttpServiceProxyFactory` configuration
- How to build a complete **CRUD Todo API** using Spring Boot 4
- How to configure **multiple HTTP service groups**
- Why RestTemplate is deprecated and how Spring Boot 4 modularization affects imports

---

## 🧠 Old vs New Approach (Quick Comparison)

### ❌ Old Way (Spring Boot 3 style)
- Manual `RestClient` or `RestTemplate` creation
- Explicit `HttpServiceProxyFactory` setup
- Multiple configuration beans
- More boilerplate, harder to maintain

### ✅ New Way (Spring Boot 4 style)
- Define an interface using `@HttpExchange`
- Import clients using `@ImportHttpServices`
- Zero implementation classes
- Cleaner, testable, and scalable design

---

## 🗂 Repository Structure (Important Files)

```
src/main/java/com/dipdeveloper/sb4_rest_client
│
├── Sb4RestClientApplication.java
│
├── Config.java
│   └── Uses @ImportHttpServices and HTTP service groups
│
├── Sb3Config.java
│   └── Legacy configuration using RestClient + HttpServiceProxyFactory
│
└── todo
    ├── TodoService.java
    │   └── HTTP Interface using @HttpExchange (Spring Boot 4)
    │
    ├── Sb3TodoService.java
    │   └── Manual RestClient wrapper (old style)
    │
    ├── TodoController.java
    │   └── REST controller exposing CRUD APIs
    │
    └── Todo.java
        └── DTO record
```

---

## ▶️ Running the Application

### Prerequisites
- Java 17+
- Maven 3.9+
- Spring Boot 4.x

### Run locally
```bash
mvn spring-boot:run
```

---

## 🌐 Available Endpoints

After startup, the API is available at:

- `GET    http://localhost:8080/api/v1/todos`
- `GET    http://localhost:8080/api/v1/todos/{id}`
- `POST   http://localhost:8080/api/v1/todos`
- `PUT    http://localhost:8080/api/v1/todos/{id}`
- `DELETE http://localhost:8080/api/v1/todos/{id}`

> By default, this project calls the public **JSONPlaceholder API**  
> `https://jsonplaceholder.typicode.com/`

You can change the base URL in `Config.java` or configure environment-specific groups.

---

## 🎥 Video Walkthrough (What We Cover)

1. Introduction & HTTP Interfaces overview
2. Spring Boot 4 project setup
3. Traditional RestClient + ProxyFactory approach
4. Problems with boilerplate
5. Declarative HTTP Interfaces with `@HttpExchange`
6. `@ImportHttpServices` magic explained
7. Request flow from Controller → Client
8. Testing with Postman
9. Advanced configuration & best practices

---

## 🔄 Migration Tips

- Replace `RestTemplate` with `RestClient` or HTTP Interfaces
- Remove manual `HttpServiceProxyFactory` beans
- Use **HTTP service groups** for multiple external APIs
- Combine with resilience patterns for production systems

---

## 📚 Useful Resources

- Spring Blog: HTTP Service Client Enhancements  
  https://spring.io/blog/2025/09/23/http-service-client-enhancements

---

## 📌 License

This project is created for **learning and demo purposes**.  
Feel free to fork, modify, and use it in your own projects.

---

⭐ If this repository helps you, consider starring it and subscribing to the **Dip Developer** YouTube channel!
