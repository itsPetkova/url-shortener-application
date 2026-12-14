# 🔗 URL Shortener

A full-stack URL shortening service built with **Java, Spring Boot, Vue 3, and PostgreSQL**. The project explores the development of a scalable and maintainable web application, covering everything from REST API design and database management to caching, automated testing, containerization, and CI/CD.

The goal is to build more than a basic URL shortener: to understand the engineering principles behind a complete software system, make informed architectural decisions, and gain practical experience with technologies commonly used in professional software development.

## 🛠️ Tech Stack

**Backend**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white)

**Frontend**

![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

**Database & Infrastructure**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**Testing & CI/CD**

![JUnit 5](https://img.shields.io/badge/JUnit_5-25A162?style=for-the-badge&logo=junit5&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

*The badges represent the planned technology stack; individual technologies will be introduced as development progresses.*

---

## 📌 About the Project

The application allows users to transform long URLs into shorter, shareable links. When someone accesses a shortened URL, the backend resolves the corresponding short code and redirects them to the original destination.

Beyond this core functionality, the project aims to implement URL management, user authentication, analytics, and performance optimizations.

The backend follows a **modular monolithic architecture**, keeping business logic, API endpoints, security, and persistence logically separated without introducing unnecessary distributed-system complexity.

### Core Features

- **URL Shortening:** Generate unique short codes for submitted URLs.
- **Redirection:** Resolve short codes and redirect users to their original destinations.
- **URL Management:** Create, view, edit, and delete shortened URLs.
- **Custom Aliases:** Allow users to define personalized short codes.
- **User Authentication:** Secure registration, login, and URL ownership.
- **Analytics:** Track visits and provide basic usage statistics.
- **Expiration:** Support configurable URL expiration.
- **Rate Limiting:** Protect the service against excessive requests and abuse.

---

## 🏗️ Architecture

The application consists of a Vue.js frontend communicating with a Spring Boot REST API. PostgreSQL handles persistent data storage, while Redis is planned for caching frequently accessed URL mappings.

```text
              ┌─────────────────────┐
              │     Vue Frontend    │
              │   Vue 3 / TypeScript│
              └──────────┬──────────┘
                         │
                      REST API
                         │
              ┌──────────▼──────────┐
              │   Spring Boot API   │
              │                     │
              │    Controllers      │
              │    Services         │
              │    Repositories     │
              │    Security         │
              └──────┬───────┬──────┘
                     │       │
              ┌──────▼───┐ ┌─▼──────┐
              │PostgreSQL│ │ Redis  │
              │          │ │ Cache  │
              └──────────┘ └────────┘
```

The architecture will evolve as new requirements are introduced, with particular attention to separation of concerns, maintainability, and performance.

---

## ⚙️ Engineering & Development

An important part of this project is exploring the complete software development lifecycle rather than focusing exclusively on feature implementation.

The following practices will be incorporated:

| Area | Approach |
|---|---|
| Architecture | Modular monolithic architecture and separation of concerns |
| API Design | RESTful endpoints and OpenAPI documentation |
| Database | Relational data modeling and Flyway migrations |
| Caching | Redis and cache invalidation strategies |
| Testing | JUnit 5, Mockito, MockMvc and Testcontainers |
| Containerization | Docker and Docker Compose |
| CI/CD | Automated builds, tests and deployment with GitHub Actions |
| Security | Authentication, authorization, input validation and rate limiting |
| Performance | Database indexing, query optimization and load testing |
| Monitoring | Spring Boot Actuator, Prometheus and Grafana |

---

## 🗺️ Development Roadmap

Development is organized into incremental phases, ensuring that each major component is understood, implemented, and tested before introducing additional complexity.

- [ ] **Phase 1:** Requirements, architecture and project setup
- [ ] **Phase 2:** Database design and backend foundation
- [ ] **Phase 3:** Core URL shortening and redirection functionality
- [ ] **Phase 4:** Vue frontend development
- [ ] **Phase 5:** Authentication and URL management
- [ ] **Phase 6:** Analytics and additional functionality
- [ ] **Phase 7:** Redis caching and performance optimization
- [ ] **Phase 8:** Security and rate limiting
- [ ] **Phase 9:** Automated testing and code coverage
- [ ] **Phase 10:** Docker and CI/CD implementation
- [ ] **Phase 11:** Deployment, monitoring and load testing

---

## 🧠 Development Philosophy

This is an independent learning project, developed with the intention of gaining practical software engineering experience.

A fundamental principle is that **AI will not be used for programming or generating application code**. All implementation work, debugging, and technical decisions will be carried out independently.

The development process emphasizes:

- **Learning by doing:** Understanding technologies through practical implementation.
- **Independent problem-solving:** Researching documentation and resolving technical challenges without AI-generated solutions.
- **Informed decisions:** Understanding the reasoning, alternatives, and trade-offs behind architectural choices.
- **Code quality:** Prioritizing maintainability, readability, testing, and reliability.
- **Incremental development:** Introducing complexity only when justified by actual requirements.

The objective is to develop a working application while building a deeper understanding of the engineering principles involved in designing, implementing, testing, and maintaining software systems.

---

## 📚 Documentation

Official documentation will be the primary learning resource throughout development:

- [Java](https://docs.oracle.com/en/java/)
- [Spring Boot](https://docs.spring.io/spring-boot/index.html)
- [Vue.js](https://vuejs.org/guide/introduction.html)
- [TypeScript](https://www.typescriptlang.org/docs/)
- [PostgreSQL](https://www.postgresql.org/docs/)
- [Redis](https://redis.io/docs/latest/)
- [Docker](https://docs.docker.com/)
- [GitHub Actions](https://docs.github.com/en/actions)
- [Testcontainers](https://testcontainers.com/)

---

**Project Type:** Independent Learning Project  
**Backend:** Java / Spring Boot  
**Frontend:** Vue 3 / TypeScript  
**Database:** PostgreSQL  
**Caching:** Redis  
**Infrastructure:** Docker / GitHub Actions  
**AI-Assisted Programming:** Not used
