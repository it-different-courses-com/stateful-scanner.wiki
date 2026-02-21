# StatefulScanner

> A high-performance web directory enumeration tool built with Java 21 virtual threads

**Achieve 10,000+ requests/second** with efficient concurrency, intelligent rate limiting, and comprehensive result analysis for professional security testing and web reconnaissance.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Wiki Navigation](#wiki-navigation)
- [Course Statistics](#course-statistics)
- [Getting Started](#getting-started)
- [Learning Outcomes](#learning-outcomes)
- [Who This Is For](#who-this-is-for)

---

## Project Overview

StatefulScanner is a professional-grade web directory and file enumeration tool designed for security testing, penetration testing, and web reconnaissance. Unlike traditional scanners, it leverages Java 21's revolutionary virtual threads to achieve massive concurrency (10,000+ simultaneous connections) with minimal resource overhead.

The application starts as a high-performance CLI tool achieving competitive parity with industry standards like GoBuster and ffuf, then evolves into a full-stack application with a React-based web UI for managing scans, viewing results in real-time, and generating comprehensive reports.

The project follows a progressive milestone-based structure, starting with CLI foundation and building through stateful architecture, web UI, advanced features (proxy support, templates, filtering), and production deployment.

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Virtual Thread Concurrency** | Leverage Java 21 virtual threads for 10,000+ concurrent requests with minimal memory footprint |
| **Intelligent Rate Limiting** | Configurable rate limiting (1-10,000 req/sec) with Guava RateLimiter or Bucket4j integration |
| **Wordlist Streaming** | Memory-efficient streaming parser handles 1M+ wordlist entries with constant memory usage |
| **Multi-Format Export** | Export scan results to JSON, CSV, or TXT with comprehensive metadata and statistics |
| **PostgreSQL State Persistence** | Store scan sessions, results, and queue state for pause/resume functionality |
| **Real-time Web UI** | React-based dashboard with WebSocket updates showing live scan progress and results |
| **Proxy Support** | Rotate through HTTP/SOCKS proxies with health checking and automatic fallback |
| **Template System** | Pre-built scan templates (CMS detection, API enumeration, backup files) and custom template import/export |
| **Advanced Filtering** | Regex-based filtering on status codes, response size, content patterns, and custom retry logic |
| **Production Ready** | Docker deployment, Prometheus metrics, Grafana dashboards, health checks, and CI/CD integration |

---

## Technology Stack

### Backend

| Technology | Version | Purpose |
|-----------|---------|---------|
| Java | 21 (Eclipse Temurin) | Primary language with virtual threads and modern language features |
| Spring Boot | 3.2+ | Application framework (Web, Security, Data JPA, Cache, Actuator) |
| Spring Data JPA | 3.2+ | Database access with repository pattern and query methods |
| PostgreSQL | 16+ | Primary relational database for scan state and results persistence |
| Flyway | Latest | Database migration management with version control |
| Maven | 3.9+ | Build tool and dependency management |
| Guava | 33+ | Utilities including RateLimiter for request throttling |
| Jackson | Latest | JSON serialization/deserialization for export formats |
| HttpClient | Java 21 | Modern asynchronous HTTP client with HTTP/2 support |
| JUnit 5 | Latest | Unit and integration testing framework |
| Testcontainers | Latest | Integration testing with real PostgreSQL containers |

### Frontend

| Technology | Version | Purpose |
|-----------|---------|---------|
| React | 18+ | UI library for building the web interface |
| TypeScript | 5.x | Type-safe JavaScript development |
| React Router | 6+ | Client-side routing for single-page application |
| TanStack Query | Latest | Server state management and caching |
| Zustand | Latest | Lightweight global state management |
| Axios | Latest | HTTP client with request/response interceptors |
| WebSocket API | Native | Real-time scan progress updates from backend |
| Recharts | Latest | Data visualization for scan statistics and trends |
| Tailwind CSS | Latest | Utility-first CSS framework for rapid UI development |

### Infrastructure

| Technology | Purpose |
|-----------|---------|
| Docker + Docker Compose | Local development environment and production containers |
| GitHub Actions | CI/CD pipeline (lint, test, build, deploy) |
| Prometheus | Application metrics collection and monitoring |
| Grafana | Metrics visualization and alerting dashboards |
| Kubernetes (Optional) | Container orchestration for scaled deployments |

---

## Wiki Navigation

| Page | Description |
|------|-------------|
| **[[Home]]** | Project overview, features, and technology stack (you are here) |
| **[[Getting Started]]** | Installation guide, environment setup, and first scan |
| **[[Requirements]]** | Prerequisites, dependencies, and system requirements |
| **[[Learning Plan]]** | Educational objectives, skill progression, and learning path |
| **[[Architecture]]** | System design, technical decisions, and architecture patterns |
| **[[Backend Guide]]** | Backend development guide, Spring Boot patterns, and virtual threads |
| **[[Frontend Guide]]** | Web UI development guide, React patterns, and real-time updates |
| **[[API Reference]]** | Complete REST API documentation with request/response examples |
| **[[Milestone 1: CLI Foundation]]** | Weeks 1-3: Build high-performance CLI scanner with virtual threads |
| **[[Milestone 2: Stateful Architecture]]** | Weeks 4-6: Add PostgreSQL persistence and pause/resume functionality |
| **[[Milestone 3: Web UI]]** | Weeks 7-9: Build React-based web interface with real-time updates |
| **[[Milestone 4: Advanced Features]]** | Weeks 10-12: Proxy rotation, templates, advanced filtering |
| **[[Milestone 5: Deployment]]** | Weeks 13-15: Production deployment, monitoring, documentation |

---

## Course Statistics

### Project Scope

| Metric | Value |
|--------|-------|
| **Total Tasks** | 119 tasks across 5 milestones |
| **Estimated Duration** | 15 weeks (360 hours) |
| **Difficulty Progression** | Good First Issue → Intermediate → Advanced |
| **Lines of Code (Estimated)** | ~15,000 backend + ~8,000 frontend |
| **Test Coverage Target** | 80%+ for critical paths |

### Technology Coverage

| Category | Technologies Covered |
|----------|---------------------|
| **Backend** | Spring Boot, Java 21 Virtual Threads, JPA, PostgreSQL, Flyway |
| **Concurrency** | Virtual Thread Executors, Rate Limiting, Async HTTP |
| **Frontend** | React, TypeScript, WebSockets, Real-time UI updates |
| **DevOps** | Docker, CI/CD, Prometheus, Grafana, Kubernetes |
| **Testing** | JUnit 5, Testcontainers, Integration Tests, E2E Tests |

### Learning Outcomes

By completing this project you will master:
- ✅ **Java 21 Virtual Threads**: High-performance concurrency with lightweight threads
- ✅ **Spring Boot Architecture**: RESTful APIs, JPA repositories, service layers
- ✅ **Database Design**: PostgreSQL schema design, migrations, query optimization
- ✅ **Real-time Communication**: WebSocket implementation for live updates
- ✅ **Frontend Development**: React, TypeScript, state management, API integration
- ✅ **Performance Optimization**: Rate limiting, connection pooling, batch operations
- ✅ **Production Deployment**: Docker, CI/CD, monitoring, health checks

---

## Getting Started

### Quick Start (5 minutes)

```bash
# Clone the repository
git clone https://github.com/your-username/stateful-scanner.git
cd stateful-scanner

# Start PostgreSQL with Docker Compose
docker-compose up -d postgres

# Build and run the CLI scanner
./mvnw clean package
java -jar target/stateful-scanner.jar --url https://example.com --wordlist common.txt

# View results
cat scan-results.json
```

### Full Setup

For detailed installation instructions, environment configuration, and troubleshooting:

👉 **[[Getting Started]]**

---

## Learning Outcomes

### Beginner Level (Milestone 1-2)

After completing the foundation milestones, you will be able to:

- Set up a modern Spring Boot 3.2+ project with Java 21
- Configure and utilize virtual threads for high-performance concurrency
- Implement HTTP clients with proper error handling and retry logic
- Build streaming parsers for processing large files efficiently
- Design database schemas with Flyway migrations
- Write unit and integration tests with JUnit 5 and Testcontainers

### Intermediate Level (Milestone 3-4)

After completing the web UI and advanced features, you will be able to:

- Build React-based web applications with TypeScript
- Implement real-time updates using WebSockets
- Design RESTful APIs with proper HTTP semantics
- Integrate proxy rotation with health checking
- Create template systems for scan configuration
- Implement advanced filtering and result analysis

### Advanced Level (Milestone 5)

After completing production deployment, you will be able to:

- Containerize applications with multi-stage Docker builds
- Set up CI/CD pipelines with GitHub Actions
- Implement application monitoring with Prometheus and Grafana
- Deploy to Kubernetes with proper resource limits and health checks
- Generate comprehensive API documentation
- Configure production-ready Spring Boot applications

---

## Who This Is For

### Target Audience

This project is designed for:

- **Java Developers** transitioning to modern Java 21 and Spring Boot 3.x
- **Backend Engineers** learning high-performance concurrency patterns
- **Full-Stack Developers** building web applications with real-time features
- **Security Enthusiasts** interested in web reconnaissance tools
- **Students** completing Java fundamentals courses and seeking practical projects

### Prerequisites

**Required:**
- Basic Java programming knowledge (classes, methods, collections)
- Understanding of HTTP protocol and status codes
- Familiarity with command-line tools
- Git version control basics

**Helpful but not required:**
- Spring Boot experience (will be taught progressively)
- Database basics (SQL, relational design)
- React/JavaScript knowledge (for frontend milestones)
- Docker familiarity (for local development)

### Not Suitable For

- Complete programming beginners (start with Java fundamentals first)
- Those looking for quick tutorials (this is a comprehensive 15-week project)
- Production security testing without proper authorization (educational purposes only)

---

## Project Philosophy

### Progressive Complexity

The project follows a carefully designed progression:
1. **Start Simple**: Begin with CLI-only functionality
2. **Add Persistence**: Introduce database state management
3. **Build UI**: Add web interface for better UX
4. **Optimize**: Implement advanced features and performance tuning
5. **Deploy**: Prepare for production with monitoring and CI/CD

### Learn by Building

Every task includes:
- **Learning Objectives**: What you will learn and why it matters
- **Implementation Guidance**: Step-by-step instructions with patterns
- **Code Examples**: Real-world patterns and anti-patterns
- **Acceptance Criteria**: Clear definition of "done"
- **Testing Checklist**: How to verify your implementation
- **Common Pitfalls**: What to avoid and why

### Industry Standards

The project emphasizes:
- Modern Java best practices (Java 21, virtual threads, records)
- Clean architecture with separation of concerns
- Comprehensive testing (unit, integration, E2E)
- Production-ready code with monitoring and observability
- Security considerations and ethical scanning practices

---

## Support and Contributions

### Getting Help

- **GitHub Issues**: Report bugs or request features
- **GitHub Discussions**: Ask questions and share ideas
- **Wiki**: Comprehensive guides for every milestone
- **Code Examples**: Reference implementations in task files

### Contributing

Contributions are welcome! See [[CONTRIBUTING.md]] for guidelines on:
- Reporting bugs
- Suggesting features
- Submitting pull requests
- Code style and testing requirements

---

## License

This project is licensed under the MIT License - see [[LICENSE]] for details.

---

## Acknowledgments

- **Spring Boot Team**: For the excellent framework and documentation
- **Project Loom Team**: For revolutionizing Java concurrency with virtual threads
- **Security Community**: For inspiring the need for better reconnaissance tools

---

**Ready to start building?** 👉 [[Getting Started]]
