# StatefulScanner Learning Plan

> Educational roadmap for mastering modern Java development through building a high-performance web directory enumeration tool

---

## Table of Contents

- [Learning Objectives](#learning-objectives)
  - [Primary Goals](#primary-goals)
  - [Secondary Goals](#secondary-goals)
  - [Skill Progression Matrix](#skill-progression-matrix)
- [Prerequisites](#prerequisites)
  - [Required Knowledge](#required-knowledge)
  - [Nice-to-Have Knowledge](#nice-to-have-knowledge)
- [Learning Path](#learning-path)
  - [Phase 1: Java 21 Fundamentals](#phase-1-java-21-fundamentals)
  - [Phase 2: Spring Boot Basics](#phase-2-spring-boot-basics)
  - [Phase 3: Virtual Threads & Concurrency](#phase-3-virtual-threads--concurrency)
  - [Phase 4: Database & JPA](#phase-4-database--jpa)
  - [Phase 5: Web APIs & WebSockets](#phase-5-web-apis--websockets)
  - [Phase 6: Frontend Integration](#phase-6-frontend-integration)
  - [Phase 7: Production Deployment](#phase-7-production-deployment)
- [Hands-On Exercises](#hands-on-exercises)
- [Common Pitfalls and Solutions](#common-pitfalls-and-solutions)
- [Assessment Criteria](#assessment-criteria)
- [Additional Resources](#additional-resources)

---

## Learning Objectives

### Primary Goals

By the end of this learning journey, you will be able to:

| Objective | Description | Validation Method |
|-----------|-------------|-------------------|
| **Build production-ready Spring Boot applications** | Create RESTful web services with proper layering, error handling, and validation | Deploy StatefulScanner backend successfully |
| **Master Java 21 virtual threads** | Understand and implement high-concurrency applications using Project Loom | Achieve 10,000+ req/sec in scan engine |
| **Design scalable database schemas** | Create normalized schemas with proper indexing for PostgreSQL | Query 100K+ results in <1 second |
| **Integrate React frontends with Spring backends** | Build full-stack applications with REST APIs and WebSocket communication | Real-time scan progress updates |
| **Deploy containerized applications** | Use Docker and Kubernetes for production deployment | Single-command deployment with docker-compose |

### Secondary Goals

Additional skills you'll develop:

- **Test-Driven Development (TDD)**: Write tests before implementation
- **Database Migrations**: Use Flyway for schema version control
- **API Design**: Create RESTful APIs following best practices
- **Performance Tuning**: Optimize JVM, database queries, and application code
- **Observability**: Implement monitoring with Spring Actuator and Prometheus
- **Security Best Practices**: Input validation, SSRF prevention, secure configuration

### Skill Progression Matrix

| Skill Area | Beginner | Intermediate | Advanced | Expert |
|------------|----------|--------------|----------|--------|
| **Java Language** | Basic syntax, OOP | Generics, Collections | Lambdas, Streams | Virtual Threads, Pattern Matching |
| **Spring Framework** | Dependency Injection | REST Controllers | Data JPA, Transactions | WebSockets, Actuator, Custom Starters |
| **Database Design** | Basic SQL, CRUD | Joins, Indexes | Query optimization, JSONB | Partitioning, Replication, Performance tuning |
| **Concurrency** | Threads, Runnable | ExecutorService, Future | CompletableFuture, Parallel Streams | Virtual Threads, Structured Concurrency |
| **Web Development** | HTML, CSS | React basics, Components | State management, Hooks | Real-time updates, Optimistic UI |
| **DevOps** | Git basics | Docker basics | CI/CD pipelines | Kubernetes, Infrastructure as Code |

**Current Project Level:** Intermediate to Advanced across all areas.

---

## Prerequisites

### Required Knowledge

Before starting, you should have:

| Knowledge Area | Proficiency Level | Example Skills |
|----------------|------------------|----------------|
| **Java Basics** | ⭐⭐⭐ (Intermediate) | Classes, interfaces, inheritance, exceptions, collections |
| **Object-Oriented Programming** | ⭐⭐ (Solid understanding) | Encapsulation, polymorphism, abstraction, SOLID principles |
| **Basic SQL** | ⭐⭐ (Intermediate) | SELECT, INSERT, UPDATE, DELETE, JOIN, WHERE |
| **HTTP Protocol** | ⭐⭐ (Working knowledge) | GET/POST methods, status codes, headers, cookies |
| **Git Version Control** | ⭐⭐ (Comfortable with basics) | clone, commit, push, pull, branch, merge |
| **Command Line** | ⭐⭐ (Comfortable navigating) | Bash/Zsh basics, file operations, environment variables |

**Self-Assessment Test:**
```java
// Can you understand this code?
public class ScanService {
    private final ScanRepository repository;

    public ScanService(ScanRepository repository) {
        this.repository = repository;
    }

    public List<Scan> findActiveScans() {
        return repository.findAll().stream()
            .filter(scan -> scan.getStatus() == ScanStatus.RUNNING)
            .collect(Collectors.toList());
    }
}
```

If you understand dependency injection, lambda expressions, and stream operations above, you're ready.

### Nice-to-Have Knowledge

The following knowledge will accelerate your learning but is not required:

- **Spring Framework Basics**: Understanding of IoC and dependency injection
- **React.js**: Component-based UI development
- **Docker**: Containerization concepts
- **Design Patterns**: Singleton, Factory, Observer, Repository
- **Functional Programming**: Immutability, pure functions, higher-order functions
- **RESTful API Design**: Resource-based URLs, HTTP verbs, status codes

**Learning Resources for Prerequisites:**
- [Java Tutorial (Oracle)](https://docs.oracle.com/javase/tutorial/)
- [SQL Tutorial (W3Schools)](https://www.w3schools.com/sql/)
- [Git Handbook (GitHub)](https://guides.github.com/introduction/git-handbook/)

---

## Learning Path

### Phase 1: Java 21 Fundamentals

**Duration:** 1-2 weeks
**Goal:** Master Java 21 features essential for the project

#### Topics

| Topic | Hours | Key Concepts |
|-------|-------|------------|
| **Virtual Threads (Project Loom)** | 8 | Creating virtual threads, blocking vs parking, carrier threads |
| **SequencedCollection API** | 2 | First/last element access, reversed views |
| **Pattern Matching for switch** | 3 | Guard clauses, type patterns, enum patterns |
| **Record Classes** | 2 | Immutable data carriers, compact constructors |
| **Sealed Classes** | 2 | Restricted class hierarchies, exhaustive switch |

#### Hands-On Exercise 1: Virtual Thread Basics

```java
// Create your first virtual thread application
import java.util.concurrent.Executors;

public class VirtualThreadDemo {
    public static void main(String[] args) {
        // Task: Create 10,000 virtual threads that sleep for 1 second
        // Observe memory usage vs platform threads

        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < 10000; i++) {
                int taskId = i;
                executor.submit(() -> {
                    System.out.println("Task " + taskId + " starting");
                    Thread.sleep(1000);
                    System.out.println("Task " + taskId + " completed");
                    return null;
                });
            }
        }
    }
}
```

**Exercise Goals:**
- Understand virtual thread creation
- Observe low memory overhead compared to platform threads
- Learn about structured concurrency with try-with-resources

#### Resources

- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
- [Inside Java Podcast: Virtual Threads](https://inside.java/tag/virtual-threads)
- [Baeldung: Java 21 Features](https://www.baeldung.com/java-21-new-features)

### Phase 2: Spring Boot Basics

**Duration:** 2-3 weeks
**Goal:** Build RESTful web services with Spring Boot

#### Topics

| Topic | Hours | Key Concepts |
|-------|-------|------------|
| **Dependency Injection & IoC** | 4 | `@Component`, `@Service`, `@Repository`, `@Autowired` |
| **Spring Boot Auto-Configuration** | 3 | Starter dependencies, `@SpringBootApplication`, `application.yml` |
| **REST Controllers** | 6 | `@RestController`, `@GetMapping`, `@PostMapping`, request/response DTOs |
| **Exception Handling** | 4 | `@ControllerAdvice`, `@ExceptionHandler`, RFC 7807 Problem Details |
| **Bean Validation** | 3 | `@Valid`, `@NotNull`, `@Size`, custom validators |

#### Hands-On Exercise 2: Simple Scan API

```java
// Create a basic scan management API
@RestController
@RequestMapping("/api/v1/scans")
public class ScanController {
    private final ScanService scanService;

    public ScanController(ScanService scanService) {
        this.scanService = scanService;
    }

    @PostMapping
    public ResponseEntity<ScanResponse> createScan(@Valid @RequestBody CreateScanRequest request) {
        ScanResponse scan = scanService.createScan(request);
        return ResponseEntity.status(201).body(scan);
    }

    @GetMapping("/{id}")
    public ResponseEntity<ScanResponse> getScan(@PathVariable Long id) {
        return scanService.findById(id)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }
}
```

**Exercise Goals:**
- Create CRUD endpoints for scans
- Implement proper HTTP status codes
- Add request validation
- Handle exceptions with `@ControllerAdvice`

#### Resources

- [Spring Boot Reference Documentation](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/)
- [Building REST Services with Spring](https://spring.io/guides/tutorials/rest/)
- [Baeldung: Spring Boot](https://www.baeldung.com/spring-boot)

### Phase 3: Virtual Threads & Concurrency

**Duration:** 2-3 weeks
**Goal:** Build high-concurrency scan engine with virtual threads

#### Topics

| Topic | Hours | Key Concepts |
|-------|-------|------------|
| **ExecutorService with Virtual Threads** | 4 | `newVirtualThreadPerTaskExecutor()`, task submission |
| **BlockingQueue** | 4 | Producer-consumer pattern, bounded queues, backpressure |
| **Semaphore & Rate Limiting** | 4 | Permit acquisition, adaptive rate limiting |
| **AtomicInteger & ConcurrentHashMap** | 3 | Thread-safe counters, concurrent collections |
| **Structured Concurrency** | 4 | `StructuredTaskScope`, error handling, cancellation |

#### Hands-On Exercise 3: Concurrent URL Scanner

```java
// Build a simple concurrent scanner
public class SimpleScanEngine {
    private final ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
    private final Semaphore rateLimiter = new Semaphore(100); // 100 req/sec
    private final AtomicInteger completedCount = new AtomicInteger(0);

    public void scan(List<String> urls) {
        List<Future<?>> futures = new ArrayList<>();

        for (String url : urls) {
            futures.add(executor.submit(() -> {
                rateLimiter.acquire();
                try {
                    HttpResponse<String> response = sendRequest(url);
                    System.out.println(url + " -> " + response.statusCode());
                    completedCount.incrementAndGet();
                } finally {
                    rateLimiter.release();
                }
            }));
        }

        // Wait for all tasks to complete
        futures.forEach(future -> {
            try {
                future.get();
            } catch (Exception e) {
                e.printStackTrace();
            }
        });
    }
}
```

**Exercise Goals:**
- Implement rate limiting with Semaphore
- Use virtual threads for high concurrency
- Handle errors gracefully
- Track progress with atomic counters

#### Common Pitfalls

| Pitfall | Problem | Solution |
|---------|---------|----------|
| **Using `synchronized` blocks** | Pins carrier thread, negates virtual thread benefits | Use `ReentrantLock` or `Semaphore` |
| **Not limiting concurrency** | Memory exhaustion from millions of virtual threads | Use Semaphore to cap active threads |
| **Blocking carrier threads with native code** | JNI calls pin threads | Minimize native calls in hot paths |

#### Resources

- [Virtual Threads Official Guide](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)
- [JEP 453: Structured Concurrency (Preview)](https://openjdk.org/jeps/453)
- [Java Concurrency in Practice](https://jcip.net/) (Book - classic reference)

### Phase 4: Database & JPA

**Duration:** 2-3 weeks
**Goal:** Design efficient database schemas and implement JPA repositories

#### Topics

| Topic | Hours | Key Concepts |
|-------|-------|------------|
| **Database Design & Normalization** | 4 | Primary keys, foreign keys, indexes, normalization forms |
| **PostgreSQL JSONB** | 3 | JSONB data type, GIN indexes, containment queries |
| **Spring Data JPA** | 6 | `JpaRepository`, `@Entity`, `@OneToMany`, `@ManyToOne` |
| **JPQL & Native Queries** | 4 | `@Query`, named queries, pagination, projections |
| **Flyway Migrations** | 3 | Versioned migrations, repeatable migrations, callbacks |
| **Transactions** | 4 | `@Transactional`, isolation levels, rollback rules |

#### Hands-On Exercise 4: Scan Entity and Repository

```java
// Create JPA entity for scans
@Entity
@Table(name = "scans")
public class Scan {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "target_url", nullable = false)
    private String targetUrl;

    @Enumerated(EnumType.STRING)
    private ScanStatus status;

    @JdbcTypeCode(SqlTypes.JSON)
    @Column(columnDefinition = "jsonb")
    private ScanConfig config;

    @OneToMany(mappedBy = "scan", cascade = CascadeType.ALL)
    private List<Result> results = new ArrayList<>();

    // Getters, setters, constructors
}

// Create repository with custom queries
public interface ScanRepository extends JpaRepository<Scan, Long> {
    List<Scan> findByStatus(ScanStatus status);

    @Query("SELECT s FROM Scan s WHERE s.targetUrl LIKE %:domain% ORDER BY s.createdAt DESC")
    Page<Scan> findByDomain(@Param("domain") String domain, Pageable pageable);
}
```

**Exercise Goals:**
- Map entities to database tables
- Define relationships (one-to-many, many-to-one)
- Create custom queries with JPQL
- Use JSONB for flexible configuration storage

#### Database Design Exercise

Design the complete schema for StatefulScanner:

1. **scans** table (scan metadata)
2. **results** table (discovered endpoints)
3. **proxies** table (proxy pool)
4. **templates** table (reusable configs)
5. Create appropriate indexes for common queries
6. Write Flyway migration scripts

#### Resources

- [Spring Data JPA Documentation](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
- [PostgreSQL JSONB Documentation](https://www.postgresql.org/docs/16/datatype-json.html)
- [Flyway Documentation](https://flywaydb.org/documentation/)

### Phase 5: Web APIs & WebSockets

**Duration:** 2 weeks
**Goal:** Build RESTful APIs and real-time WebSocket communication

#### Topics

| Topic | Hours | Key Concepts |
|-------|-------|------------|
| **REST API Design** | 4 | Resource-based URLs, HTTP methods, status codes, pagination |
| **DTO Pattern** | 3 | Separation of API contracts from entities, MapStruct |
| **WebSocket with STOMP** | 6 | SockJS, STOMP protocol, message broker, subscriptions |
| **Spring Security** | 4 | Authentication, authorization, CORS configuration |
| **API Documentation** | 2 | Swagger/OpenAPI, Springdoc |

#### Hands-On Exercise 5: Real-Time Progress Updates

```java
// WebSocket configuration
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {
    @Override
    public void configureMessageBroker(MessageBrokerRegistry config) {
        config.enableSimpleBroker("/topic");
        config.setApplicationDestinationPrefixes("/app");
    }

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws").withSockJS();
    }
}

// Send progress updates
@Service
public class NotificationService {
    private final SimpMessagingTemplate messagingTemplate;

    public void sendProgress(Long scanId, ScanProgressEvent event) {
        messagingTemplate.convertAndSend("/topic/scans/" + scanId + "/progress", event);
    }
}
```

**Exercise Goals:**
- Configure WebSocket server with STOMP
- Send real-time scan progress updates
- Implement client-side subscription in React

#### Resources

- [Spring WebSocket Documentation](https://docs.spring.io/spring-framework/reference/web/websocket.html)
- [REST API Best Practices](https://restfulapi.net/)
- [RFC 7807: Problem Details for HTTP APIs](https://tools.ietf.org/html/rfc7807)

### Phase 6: Frontend Integration

**Duration:** 2-3 weeks
**Goal:** Build React frontend with real-time updates

#### Topics

| Topic | Hours | Key Concepts |
|-------|-------|------------|
| **React Basics** | 6 | Components, Props, State, Hooks (useState, useEffect) |
| **TypeScript with React** | 4 | Type-safe components, interfaces, generics |
| **State Management (Zustand)** | 4 | Global state, actions, selectors |
| **React Query (TanStack Query)** | 4 | Server state, caching, automatic refetching |
| **WebSocket Client (STOMP.js)** | 4 | Connection, subscription, message handling |
| **Tailwind CSS & Shadcn UI** | 4 | Utility classes, component library |

#### Hands-On Exercise 6: Scan Dashboard

```tsx
// React component with real-time updates
import { useEffect, useState } from 'react';
import { Client } from '@stomp/stompjs';

interface ScanProgress {
  scanId: number;
  progressPercent: number;
  requestsPerSecond: number;
}

export function ScanDashboard({ scanId }: { scanId: number }) {
  const [progress, setProgress] = useState<ScanProgress | null>(null);

  useEffect(() => {
    const client = new Client({
      brokerURL: 'ws://localhost:8080/ws',
      onConnect: () => {
        client.subscribe(`/topic/scans/${scanId}/progress`, (message) => {
          const update = JSON.parse(message.body);
          setProgress(update);
        });
      },
    });

    client.activate();
    return () => client.deactivate();
  }, [scanId]);

  return (
    <div>
      <h2>Scan Progress</h2>
      <progress value={progress?.progressPercent} max={100} />
      <p>{progress?.requestsPerSecond} req/sec</p>
    </div>
  );
}
```

**Exercise Goals:**
- Connect to WebSocket server
- Subscribe to scan progress updates
- Display real-time progress bar
- Handle connection errors

#### Resources

- [React Official Tutorial](https://react.dev/learn)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [TanStack Query Documentation](https://tanstack.com/query/latest/docs/react/overview)
- [STOMP.js Documentation](https://stomp-js.github.io/stomp-websocket/)

### Phase 7: Production Deployment

**Duration:** 1-2 weeks
**Goal:** Deploy application with Docker and Kubernetes

#### Topics

| Topic | Hours | Key Concepts |
|-------|-------|------------|
| **Docker Basics** | 4 | Images, containers, Dockerfile, multi-stage builds |
| **Docker Compose** | 3 | Multi-container orchestration, volumes, networks |
| **Kubernetes Basics** | 6 | Pods, Services, Deployments, ConfigMaps, Secrets |
| **Health Checks** | 2 | Liveness probes, readiness probes, Spring Actuator |
| **Monitoring** | 4 | Prometheus metrics, Grafana dashboards |

#### Hands-On Exercise 7: Dockerize the Application

```dockerfile
# Multi-stage Dockerfile for backend
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN ./mvnw clean package -DskipTests

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-XX:+UseZGC", "-Xmx2g", "-jar", "app.jar"]
```

**Exercise Goals:**
- Create multi-stage Dockerfile for backend
- Create Docker Compose configuration
- Deploy to local Kubernetes cluster (Minikube/Kind)
- Configure health checks and readiness probes

#### Resources

- [Docker Documentation](https://docs.docker.com/)
- [Kubernetes Basics Tutorial](https://kubernetes.io/docs/tutorials/kubernetes-basics/)
- [Spring Boot Docker Guide](https://spring.io/guides/topicals/spring-boot-docker/)

---

## Hands-On Exercises

### Exercise 1: Build the CLI Scanner (Milestone 1)

**Objective:** Create a command-line scanner that enumerates directories

**Requirements:**
- Accept target URL and wordlist file as arguments
- Send HTTP GET requests to target + each wordlist entry
- Filter results by status code (200, 301, 403, etc.)
- Output results to console and JSON file
- Implement basic rate limiting (10 req/sec)

**Expected Outcome:** Functional CLI scanner matching GoBuster performance.

**Time Estimate:** 10-15 hours

### Exercise 2: Add Database Persistence (Milestone 2)

**Objective:** Store scan results in PostgreSQL with state management

**Requirements:**
- Design database schema (scans, results, scan_queue tables)
- Create JPA entities and repositories
- Implement scan lifecycle (PENDING → RUNNING → COMPLETED)
- Add pause/resume functionality
- Query historical scan results

**Expected Outcome:** Stateful scanner that persists data and resumes interrupted scans.

**Time Estimate:** 15-20 hours

### Exercise 3: Build the Web UI (Milestone 3)

**Objective:** Create React dashboard for scan management

**Requirements:**
- Scan list view with filtering
- Scan creation form
- Real-time progress updates via WebSocket
- Results table with pagination
- Scan comparison view (diff two scans)

**Expected Outcome:** Full-stack application with real-time updates.

**Time Estimate:** 20-25 hours

### Exercise 4: Add Advanced Features (Milestone 4)

**Objective:** Implement proxy rotation and scan templates

**Requirements:**
- Proxy pool management
- Automatic proxy rotation on errors
- Save/load scan templates
- Advanced result filtering (regex, content type)
- Wordlist upload via UI

**Expected Outcome:** Production-ready scanner with advanced features.

**Time Estimate:** 15-20 hours

### Exercise 5: Deploy to Production (Milestone 5)

**Objective:** Containerize and deploy the application

**Requirements:**
- Create Dockerfiles for backend and frontend
- Write docker-compose.yml
- Deploy to Kubernetes cluster
- Configure monitoring and health checks
- Set up CI/CD pipeline

**Expected Outcome:** Application running in containerized environment.

**Time Estimate:** 10-15 hours

---

## Common Pitfalls and Solutions

### Virtual Threads

| Pitfall | Symptom | Solution |
|---------|---------|----------|
| **Using `synchronized`** | Poor scalability, carrier thread pinning | Use `ReentrantLock`, `Semaphore`, or `StampedLock` |
| **Not limiting concurrency** | OutOfMemoryError | Use `Semaphore` to cap active virtual threads |
| **Mixing platform and virtual threads** | Confusing debugging | Stick to virtual threads consistently |

### Database

| Pitfall | Symptom | Solution |
|---------|---------|----------|
| **N+1 query problem** | Slow performance, many queries | Use `@EntityGraph` or `JOIN FETCH` |
| **Missing indexes** | Slow queries on large tables | Add indexes on foreign keys and filter columns |
| **Large transactions** | Deadlocks, lock contention | Keep transactions small and focused |

### Spring Boot

| Pitfall | Symptom | Solution |
|---------|---------|----------|
| **Lazy loading in controllers** | `LazyInitializationException` | Fetch entities in service layer with `@Transactional` |
| **Missing `@Transactional`** | Data not persisted | Add `@Transactional` to service methods |
| **Circular dependencies** | Application won't start | Refactor to remove circular references |

### React

| Pitfall | Symptom | Solution |
|---------|---------|----------|
| **Missing dependency array** | Infinite re-renders | Specify dependencies in `useEffect([deps])` |
| **Direct state mutation** | UI not updating | Use `setState` or immutable updates |
| **Not cleaning up effects** | Memory leaks | Return cleanup function from `useEffect` |

---

## Assessment Criteria

### Knowledge Assessment

After each phase, evaluate your understanding:

| Level | Criteria |
|-------|----------|
| **Beginner** | Can explain basic concepts, follow tutorials |
| **Intermediate** | Can implement features with documentation reference |
| **Advanced** | Can design solutions independently, debug complex issues |
| **Expert** | Can optimize performance, teach others, contribute to community |

### Project Milestones

| Milestone | Assessment |
|-----------|------------|
| **Milestone 1** | CLI scanner achieves 100 req/sec on local target |
| **Milestone 2** | Scan can be paused and resumed without data loss |
| **Milestone 3** | Real-time progress updates display correctly in UI |
| **Milestone 4** | Proxy rotation successfully bypasses rate limits |
| **Milestone 5** | Application deploys with `docker-compose up` |

### Code Quality Checklist

Before considering a feature complete:

- [ ] Code follows Google Java Style Guide
- [ ] All public methods have Javadoc comments
- [ ] Unit tests cover core business logic (>80% coverage)
- [ ] Integration tests verify database interactions
- [ ] No compiler warnings or errors
- [ ] Error messages are clear and actionable
- [ ] Performance meets requirements (see milestones)
- [ ] Security best practices followed (input validation, SSRF prevention)

---

## Additional Resources

### Official Documentation

- [Java SE 21 Documentation](https://docs.oracle.com/en/java/javase/21/)
- [Spring Boot Reference](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/)
- [PostgreSQL 16 Documentation](https://www.postgresql.org/docs/16/)
- [React Documentation](https://react.dev/)

### Books

- **Java:**
  - *Effective Java* (3rd Edition) by Joshua Bloch
  - *Java Concurrency in Practice* by Brian Goetz
- **Spring:**
  - *Spring in Action* (6th Edition) by Craig Walls
  - *Spring Boot: Up and Running* by Mark Heckler
- **Design:**
  - *Designing Data-Intensive Applications* by Martin Kleppmann
  - *Clean Architecture* by Robert C. Martin

### Online Courses

- [Spring Framework 6 & Spring Boot 3](https://www.udemy.com/course/spring-hibernate-tutorial/)
- [Complete Java Masterclass](https://www.udemy.com/course/java-the-complete-java-developer-course/)
- [React - The Complete Guide](https://www.udemy.com/course/react-the-complete-guide-incl-redux/)

### Communities

- [Stack Overflow - Java](https://stackoverflow.com/questions/tagged/java)
- [Stack Overflow - Spring Boot](https://stackoverflow.com/questions/tagged/spring-boot)
- [r/java (Reddit)](https://www.reddit.com/r/java/)
- [Spring Community Forums](https://forum.spring.io/)

### Practice Platforms

- [LeetCode](https://leetcode.com/) - Algorithm practice
- [HackerRank](https://www.hackerrank.com/domains/java) - Java challenges
- [Exercism](https://exercism.org/tracks/java) - Mentored practice

---

## Next Steps

After completing this learning plan:

1. **Contribute to Open Source:** Find Spring Boot or Java projects on GitHub
2. **Build Portfolio Projects:** Create variations (API scanner, vulnerability checker)
3. **Earn Certifications:** Oracle Certified Professional Java Programmer, Spring Professional
4. **Stay Current:** Follow [Inside Java](https://inside.java/), [Spring Blog](https://spring.io/blog)
5. **Teach Others:** Write blog posts, create tutorials, answer Stack Overflow questions

---

## Related Pages

- [Requirements](Requirements.md) - System and software requirements
- [Architecture](Architecture.md) - System design and technical decisions
- [Backend Guide](Backend-Guide.md) - Backend development patterns
- [Getting Started](Getting-Started.md) - Installation and setup

---

**Last Updated:** 2026-02-22
**Maintained By:** StatefulScanner Education Team
