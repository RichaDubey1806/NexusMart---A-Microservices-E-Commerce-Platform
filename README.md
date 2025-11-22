# NexusMart---A-Microservices-E-Commerce-Platform
NexusMart is a high-performance, scalable e-commerce platform built using a microservices architecture. It leverages Spring Boot and Spring Cloud to create a robust, distributed system that is deployed on AWS using Docker. The project demonstrates clean code practices, API design, and the use of both relational (MySQL) and NoSQL (MongoDB) .
# NexusMart 🛒

A cloud-native, microservices-based e-commerce platform demonstrating enterprise-grade architecture patterns, built with Java Spring Boot and deployed on AWS.

## 🚀 Features

- **Microservices Architecture** - Decoupled services for better scalability and maintainability
- **Multi-Database Support** - MySQL for transactions, MongoDB for flexible data
- **JWT Security** - Spring Security with token-based authentication
- **API Gateway** - Unified entry point with Spring Cloud Gateway
- **Service Discovery** - Dynamic service registration with Eureka
- **Containerized** - Docker containerization for easy deployment
- **CI/CD Pipeline** - Automated testing and deployment
- **Cloud Ready** - AWS deployment with load balancing

## 🛠 Tech Stack

**Backend:** Java, Spring Boot, Spring Cloud, Spring Security, Hibernate/JPA
**Databases:** MySQL, MongoDB
**Infrastructure:** Docker, AWS (EC2, ELB, RDS), Maven
**Frontend:** JavaScript, HTML5, CSS3
**DevOps:** GitHub Actions, JUnit, Mockito

## 📋 Services Architecture

- **User Service** - Authentication & user management
- **Product Service** - Catalog & inventory management  
- **Order Service** - Order processing & tracking
- **Payment Service** - Payment gateway integration
- **API Gateway** - Request routing & composition
- **Service Discovery** - Service registry & discovery

## 🏗 System Architecture

[Client] → [API Gateway] → [Microservices]
                    |
                    → User Service (MySQL)
                    → Product Service (MongoDB) 
                    → Order Service (MySQL)
                    → Payment Service
