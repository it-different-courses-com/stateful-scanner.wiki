# StatefulScanner Architecture

> Complete system design documentation covering architectural patterns, technical decisions, and design rationale

---

## Table of Contents

- [Architectural Overview](#architectural-overview)
  - [System Context](#system-context)
  - [High-Level Architecture](#high-level-architecture)
  - [Design Philosophy](#design-philosophy)
- [Architectural Patterns](#architectural-patterns)
  - [Layered Monolith Pattern](#layered-monolith-pattern)
  - [Repository Pattern](#repository-pattern)
  - [DTO Pattern](#dto-pattern)
  - [Service Layer Pattern](#service-layer-pattern)
- [Component Architecture](#component-architecture)
  - [Backend Components](#backend-components)
  - [Frontend Components](#frontend-components)
  - [Database Components](#database-components)
- [Virtual Threads Architecture](#virtual-threads-architecture)
  - [Concurrency Model](#concurrency-model)
  - [Execution Model](#execution-model)
  - [Backpressure Handling](#backpressure-handling)
- [Database Architecture](#database-architecture)
  - [Schema Design](#schema-design)
  - [Indexing Strategy](#indexing-strategy)
  - [JSONB Usage](#jsonb-usage)
- [API Architecture](#api-architecture)
  - [REST API Design](#rest-api-design)
  - [WebSocket Architecture](#websocket-architecture)
  - [Error Handling](#error-handling)
- [Security Architecture](#security-architecture)
- [Deployment Architecture](#deployment-architecture)
- [Architecture Decision Records](#architecture-decision-records)
- [Quality Attributes](#quality-attributes)

---

## Architectural Overview

### System Context

StatefulScanner operates in the following context:

```
                          External Systems
                          ┌─────────────────────────────────┐
                          │                                 │
                          │  Target Web Servers             │
                          │  (Being Enumerated)             │
                          │                                 │
                          └────────┬────────────────────────┘
                                   │ HTTP/HTTPS
                                   │ Requests
                          ┌────────▼────────────────────────┐
                          │                                 │
                          │  Proxy Servers (Optional)       │
                          │  HTTP/SOCKS5                    │
                          │                                 │
                          └────────┬────────────────────────┘
                                   │
      ┌────────────────────────────┼────────────────────────────┐
      │          StatefulScanner System                         │
      │                            │                            │
      │  ┌─────────────────────────▼─────────────────────────┐ │
      │  │         Backend (Spring Boot)                     │ │
      │  │  ┌────────────────────────────────────────────┐   │ │
      │  │  │  Scan Engine (Virtual Threads)             │   │ │
      │  │  │  - HTTP Client                             │   │ │
      │  │  │  - Proxy Rotation                          │   │ │
      │  │  │  - Rate Limiting                           │   │ │
      │  │  └────────────────────────────────────────────┘   │ │
      │  │                                                    │ │
      │  │  ┌────────────────────────────────────────────┐   │ │
      │  │  │  REST API & WebSocket Server               │   │ │
      │  │  └────────────────────────────────────────────┘   │ │
      │  └─────────────────┬──────────────────────────────┬──┘ │
      │                    │                              │    │
      │                    │ JDBC                         │ WS │
      │                    │                              │    │
      │  ┌─────────────────▼──────────┐   ┌──────────────▼──┐ │
      │  │  PostgreSQL Database       │   │  React Frontend │ │
      │  │  - Scan metadata           │   │  - Dashboard    │ │
      │  │  - Results storage         │   │  - Real-time UI │ │
      │  └────────────────────────────┘   └─────────────────┘ │
      │                                                        │
      └────────────────────────────────────────────────────────┘
                          │
                          │ Browser
                          │
                  ┌───────▼──────────┐
                  │  Security Tester │
                  │  (User)          │
                  └──────────────────┘
```

**Key External Interactions:**
- **Target Web Servers**: Systems being scanned for directory enumeration
- **Proxy Servers**: Optional intermediaries for WAF bypass and anonymity
- **Security Tester**: Human user conducting authorized penetration tests
- **Wordlist Sources**: External repositories (SecLists, custom wordlists)

### High-Level Architecture

StatefulScanner follows a **three-tier web application** architecture:

```
┌─────────────────────────────────────────────────────────────┐
│                    PRESENTATION TIER                         │
│                                                             │
│  React Single Page Application (SPA)                        │
│  - TypeScript + Vite                                        │
│  - TailwindCSS + Shadcn UI                                  │
│  - Zustand (state management)                               │
│  - TanStack Query (server state)                            │
│  - STOMP.js (WebSocket client)                              │
└─────────────────────┬───────────────────────────────────────┘
                      │
                 HTTP/REST + WebSocket
                      │
┌─────────────────────▼───────────────────────────────────────┐
│                   APPLICATION TIER                           │
│                                                             │
│  Spring Boot 3.2+ Application (Java 21)                     │
│  ┌───────────────────────────────────────────────────────┐  │
│  │            Presentation Layer                         │  │
│  │  - REST Controllers (@RestController)                │  │
│  │  - WebSocket Controllers (@MessageMapping)           │  │
│  │  - Exception Handlers (@ControllerAdvice)            │  │
│  └───────────────────────┬───────────────────────────────┘  │
│  ┌───────────────────────▼───────────────────────────────┐  │
│  │              Service Layer                            │  │
│  │  - ScanService (lifecycle management)                │  │
│  │  - ScanExecutionService (scan engine)                │  │
│  │  - RequestDispatcherService (HTTP execution)         │  │
│  │  - ProxyService, RateLimitService, etc.              │  │
│  └───────────────────────┬───────────────────────────────┘  │
│  ┌───────────────────────▼───────────────────────────────┐  │
│  │           Data Access Layer                           │  │
│  │  - JPA Repositories (Spring Data)                    │  │
│  │  - Entity Managers (Hibernate)                       │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────┬───────────────────────────────────────┘
                      │
                    JDBC
                      │
┌─────────────────────▼───────────────────────────────────────┐
│                     DATA TIER                                │
│                                                             │
│  PostgreSQL 16+                                             │
│  - JSONB columns for flexible configuration                │
│  - B-tree indexes for fast lookups                         │
│  - GIN indexes for JSONB queries                           │
│  - Foreign keys for referential integrity                  │
└─────────────────────────────────────────────────────────────┘
```

### Design Philosophy

StatefulScanner's architecture is guided by the following principles:

| Principle | Implementation | Rationale |
|-----------|----------------|-----------|
| **Simplicity First** | Layered monolith over microservices | Single deployment unit, single database, bounded domain |
| **Performance by Default** | Virtual threads for I/O concurrency | 10,000+ concurrent HTTP requests with simple blocking code |
| **Stateful Design** | PostgreSQL persistence for all state | Resume scans, compare results, track history |
| **Real-time Updates** | WebSocket for progress streaming | Better UX than polling, minimal latency |
| **Schema Flexibility** | JSONB for scan configurations | Avoid schema migrations for config changes |
| **API-First** | RESTful design with clear contracts | Enable CLI clients, automation, integrations |
| **Separation of Concerns** | Strict layer boundaries | Testability, maintainability, future modularity |
| **Fail-Fast Validation** | Input validation at API boundary | Prevent invalid data from entering system |

---

## Architectural Patterns

### Layered Monolith Pattern

**Pattern:** Application organized into horizontal layers with strict dependency rules.

```
┌─────────────────────────────────────────────────┐
│          Presentation Layer                      │
│  - HTTP protocol handling                        │
│  - Request validation                            │
│  - Response formatting                           │
│  - DTO ↔ Entity mapping                         │
│  Depends on: Service Layer                       │
└────────────────┬────────────────────────────────┘
                 ↓ (can call)
┌────────────────┴────────────────────────────────┐
│          Service Layer                           │
│  - Business logic                                │
│  - Transaction boundaries                        │
│  - Orchestration                                 │
│  Depends on: Data Access Layer                   │
└────────────────┬────────────────────────────────┘
                 ↓ (can call)
┌────────────────┴────────────────────────────────┐
│          Data Access Layer                       │
│  - Database queries                              │
│  - Entity mapping                                │
│  - Repository abstraction                        │
│  Depends on: Database                            │
└─────────────────────────────────────────────────┘
```

**Rules:**
- ❌ Lower layers cannot depend on higher layers
- ❌ Layers cannot be skipped (controller can't call repository directly)
- ✅ Each layer has a single, well-defined responsibility
- ✅ Layers communicate through interfaces

**Benefits:**
- **Testability**: Each layer can be tested in isolation
- **Maintainability**: Changes confined to specific layers
- **Flexibility**: Layers can be replaced (e.g., swap database)
- **Clarity**: Clear separation of concerns

**Trade-offs:**
- More verbose than a "Big Ball of Mud"
- Potential performance overhead (extra method calls)
- Can be over-engineered for simple CRUD operations

### Repository Pattern

**Pattern:** Abstraction over data access logic using Spring Data JPA repositories.

```java
// Repository interface (contract)
public interface ScanRepository extends JpaRepository<Scan, Long> {
    List<Scan> findByStatus(ScanStatus status);
    Page<Scan> findByTargetUrlContaining(String domain, Pageable pageable);

    @Query("SELECT s FROM Scan s WHERE s.status = :status ORDER BY s.createdAt DESC")
    List<Scan> findRecentByStatus(@Param("status") ScanStatus status, Pageable pageable);
}

// Service layer (consumer)
@Service
public class ScanService {
    private final ScanRepository scanRepository;

    public List<Scan> getActiveScans() {
        return scanRepository.findByStatus(ScanStatus.RUNNING);
    }
}
```

**Benefits:**
- **Abstraction**: Service layer doesn't know about SQL or JPA
- **Testability**: Can mock repositories in unit tests
- **Consistency**: Centralized data access logic
- **Spring Data Magic**: Query methods generated from method names

**When to Use Custom Queries:**
- Complex joins across multiple tables
- Performance-critical queries requiring native SQL
- Pagination with custom sorting
- Bulk operations (batch INSERT, UPDATE)

### DTO Pattern

**Pattern:** Separate API contracts (DTOs) from domain entities.

```java
// Domain Entity (database representation)
@Entity
@Table(name = "scans")
public class Scan {
    @Id
    private Long id;
    private String targetUrl;
    private ScanStatus status;
    @OneToMany(mappedBy = "scan")
    private List<Result> results; // Lazy-loaded collection

    // ... business logic methods
}

// DTO (API contract)
public record ScanResponse(
    Long id,
    String targetUrl,
    ScanStatus status,
    int totalResults,
    Instant createdAt
) {}

// Mapper (conversion)
@Component
public class ScanMapper {
    public ScanResponse toResponse(Scan scan) {
        return new ScanResponse(
            scan.getId(),
            scan.getTargetUrl(),
            scan.getStatus(),
            scan.getResults().size(),
            scan.getCreatedAt()
        );
    }
}
```

**Why Separate DTOs from Entities?**

| Aspect | Entity | DTO |
|--------|--------|-----|
| **Purpose** | Database mapping, business logic | API contract, data transfer |
| **Lifecycle** | Managed by JPA (persistence context) | Created per request |
| **Relationships** | Lazy loading, bidirectional associations | Flat structure, no lazy loading |
| **Validation** | Database constraints | API validation rules |
| **Evolution** | Coupled to database schema | Versioned API contract |

**Benefits:**
- **Prevent over-fetching**: Don't expose entire entity graph
- **API stability**: Change entity without breaking API
- **Security**: Hide sensitive fields (e.g., proxy passwords)
- **Performance**: Avoid N+1 queries from lazy loading

### Service Layer Pattern

**Pattern:** Business logic encapsulated in service classes with transactional boundaries.

```java
@Service
@Transactional
public class ScanService {

    private final ScanRepository scanRepository;
    private final ScanExecutionService executionService;

    // Transaction starts here
    public ScanResponse createScan(CreateScanRequest request) {
        // 1. Validate input
        validateScanRequest(request);

        // 2. Create entity
        Scan scan = new Scan();
        scan.setTargetUrl(request.getTargetUrl());
        scan.setStatus(ScanStatus.PENDING);
        scan.setConfig(request.getConfig());

        // 3. Persist to database
        scan = scanRepository.save(scan);

        // 4. Start scan execution (in separate thread)
        executionService.startScan(scan.getId());

        // 5. Return DTO
        return scanMapper.toResponse(scan);
    }
    // Transaction commits here (or rolls back on exception)
}
```

**Service Layer Responsibilities:**
- ✅ Business logic and validation
- ✅ Transaction management
- ✅ Orchestration across repositories
- ✅ Event publishing (for WebSocket notifications)
- ❌ HTTP concerns (status codes, headers)
- ❌ SQL queries (delegated to repositories)

---

## Component Architecture

### Backend Components

#### 1. Scan Engine

**Purpose:** Core scanning logic with virtual threads for high concurrency.

**Key Classes:**

| Class | Responsibility |
|-------|---------------|
| `ScanEngine` | Orchestrates scan execution, manages worker pool |
| `ScanTask` | Unit of work (single URL probe) |
| `ScanWorker` | Virtual thread worker that executes HTTP requests |
| `RequestDispatcherService` | HTTP execution with proxy rotation and rate limiting |

**Component Diagram:**

```
┌─────────────────────────────────────────────────────────┐
│                      ScanEngine                          │
│                                                         │
│  ┌──────────────────────────────────────────────────┐  │
│  │  BlockingQueue<ScanTask>                         │  │
│  │  - Wordlist items queued                         │  │
│  └──────────────┬───────────────────────────────────┘  │
│                 │                                       │
│                 │ poll()                                │
│                 ↓                                       │
│  ┌──────────────────────────────────────────────────┐  │
│  │  VirtualThreadPerTaskExecutor                    │  │
│  │  - Submits ScanWorker tasks                      │  │
│  └──────────────┬───────────────────────────────────┘  │
│                 │                                       │
│                 │ submit()                              │
│                 ↓                                       │
│  ┌──────────────────────────────────────────────────┐  │
│  │  ScanWorker (Virtual Thread)                     │  │
│  │  1. Acquire rate limit permit                    │  │
│  │  2. Select proxy (if enabled)                    │  │
│  │  3. Execute HTTP request                         │  │
│  │  4. Store result in buffer                       │  │
│  └──────────────┬───────────────────────────────────┘  │
│                 │                                       │
│                 │ offer()                               │
│                 ↓                                       │
│  ┌──────────────────────────────────────────────────┐  │
│  │  BlockingQueue<Result>                           │  │
│  │  - Batched results for DB persistence           │  │
│  └──────────────┬───────────────────────────────────┘  │
│                 │                                       │
│                 │ batch flush (every 100 items/500ms)   │
│                 ↓                                       │
│  ┌──────────────────────────────────────────────────┐  │
│  │  ResultRepository.saveAll(batch)                 │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

#### 2. Rate Limiting Component

**Purpose:** Adaptive rate limiting to avoid WAF detection and respect target servers.

**Implementation:**

```java
@Service
public class RateLimitService {
    // Per-domain rate limiters
    private final ConcurrentHashMap<String, RateLimiter> limiters = new ConcurrentHashMap<>();
    private final ConcurrentHashMap<String, AtomicInteger> consecutiveSuccesses = new ConcurrentHashMap<>();

    public void acquire(String domain, int permitsPerSecond) {
        RateLimiter limiter = limiters.computeIfAbsent(domain, k ->
            RateLimiter.create(permitsPerSecond)
        );
        limiter.acquire(); // Blocks until permit available
    }

    public void reportResponse(String domain, int statusCode) {
        RateLimiter limiter = limiters.get(domain);
        if (limiter == null) return;

        if (statusCode == 429 || statusCode == 503) {
            // Reduce rate by 50%
            double currentRate = limiter.getRate();
            limiter.setRate(Math.max(1.0, currentRate * 0.5));
            consecutiveSuccesses.put(domain, new AtomicInteger(0));
        } else if (statusCode >= 200 && statusCode < 400) {
            // Increase rate by 10% after 5 successes
            AtomicInteger successes = consecutiveSuccesses.computeIfAbsent(domain, k -> new AtomicInteger(0));
            if (successes.incrementAndGet() >= 5) {
                double currentRate = limiter.getRate();
                limiter.setRate(Math.min(1000.0, currentRate * 1.1));
                successes.set(0);
            }
        }
    }
}
```

**Adaptive Behavior:**
- **Backoff on errors**: 429/503 responses reduce rate by 50%
- **Gradual increase**: 5 consecutive successes increase rate by 10%
- **Bounded limits**: Never below 1 req/sec or above 1000 req/sec

#### 3. Proxy Rotation Component

**Purpose:** Distribute requests across multiple proxies for WAF bypass.

**Rotation Strategies:**

| Strategy | Description | Use Case |
|----------|-------------|----------|
| **PER_REQUEST** | Round-robin through proxies on every request | Distribute load evenly |
| **ON_ERROR** | Stick with proxy until error, then rotate | Minimize proxy switching overhead |
| **TIME_BASED** | Rotate every N seconds | Predictable rotation pattern |

**Health Checking:**

```java
@Scheduled(fixedDelay = 300000) // Every 5 minutes
public void healthCheckProxies() {
    List<Proxy> proxies = proxyRepository.findAll();
    for (Proxy proxy : proxies) {
        try {
            HttpResponse<Void> response = httpClient.send(
                buildTestRequest(proxy),
                HttpResponse.BodyHandlers.discarding()
            );
            proxy.setIsHealthy(response.statusCode() == 200);
            proxy.setLastChecked(Instant.now());
        } catch (IOException e) {
            proxy.setIsHealthy(false);
            proxy.setLastChecked(Instant.now());
        }
        proxyRepository.save(proxy);
    }
}
```

### Frontend Components

#### Component Hierarchy

```
App
├── Layout
│   ├── Header (navigation, user menu)
│   ├── Sidebar (quick actions)
│   └── Footer
├── Routes
│   ├── DashboardPage
│   │   ├── ScanList (scan cards with status)
│   │   ├── ActiveScanMonitor (real-time progress)
│   │   └── QuickActions (create scan, templates)
│   ├── ScanDetailPage
│   │   ├── ScanHeader (target, status, metadata)
│   │   ├── ProgressChart (WebSocket-driven)
│   │   ├── ResultsTable (paginated, filterable)
│   │   └── ScanActions (pause, resume, stop)
│   ├── ComparisonPage
│   │   ├── ScanSelector (choose two scans)
│   │   ├── DiffView (new, removed, modified)
│   │   └── ExportButton
│   ├── SettingsPage
│   │   ├── ProxyManagement
│   │   ├── TemplateManagement
│   │   └── WordlistManagement
└── Shared Components
    ├── DataTable (reusable table with filters)
    ├── StatusBadge (color-coded status)
    ├── ConfirmDialog (destructive actions)
    └── WebSocketProvider (STOMP connection)
```

#### State Management with Zustand

```typescript
// stores/scanStore.ts
interface ScanStore {
  scans: Scan[];
  activeProgress: Map<number, ScanProgress>;
  setScans: (scans: Scan[]) => void;
  updateProgress: (scanId: number, progress: ScanProgress) => void;
}

export const useScanStore = create<ScanStore>((set) => ({
  scans: [],
  activeProgress: new Map(),
  setScans: (scans) => set({ scans }),
  updateProgress: (scanId, progress) =>
    set((state) => ({
      activeProgress: new Map(state.activeProgress).set(scanId, progress),
    })),
}));
```

### Database Components

See [Database Architecture](#database-architecture) section below.

---

## Virtual Threads Architecture

### Concurrency Model

StatefulScanner leverages **Java 21 virtual threads** for massive I/O concurrency without complex async code.

**Traditional Platform Threads vs Virtual Threads:**

| Aspect | Platform Threads | Virtual Threads |
|--------|-----------------|-----------------|
| **Stack Size** | ~1 MB | ~1 KB (grows on demand) |
| **Creation Cost** | High (kernel-level) | Low (user-level) |
| **Max Concurrent** | ~10,000 (limited by RAM) | Millions (limited by heap) |
| **Blocking Behavior** | Blocks OS thread | Parks virtual thread, frees carrier |
| **Context Switching** | Expensive (kernel) | Cheap (JVM) |

**StatefulScanner Usage:**

```
Platform Threads (Carriers):     [T1] [T2] [T3] [T4] ... (CPU cores × 2)
                                   ↑    ↑    ↑    ↑
                          Multiplexed by JVM Scheduler
                                   ↓    ↓    ↓    ↓
Virtual Threads (Workers):  [V1] [V2] [V3] ... [V10000]
Each executing:              HTTP Request (blocking I/O)
```

When a virtual thread blocks on I/O (HTTP request), the JVM **parks** it and **unmounts** it from the carrier thread. The carrier thread is then free to run another virtual thread. This enables 10,000+ concurrent HTTP requests with only ~8 platform threads.

### Execution Model

**Scan Execution Flow:**

```java
// ScanEngine.execute()
public void execute(Scan scan, List<String> wordlist) {
    // 1. Create virtual thread executor
    try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {

        // 2. Populate task queue
        BlockingQueue<ScanTask> taskQueue = new LinkedBlockingQueue<>(10000);
        for (String word : wordlist) {
            taskQueue.offer(new ScanTask(scan.getId(), scan.getTargetUrl() + "/" + word));
        }

        // 3. Start result flusher (separate virtual thread)
        BlockingQueue<Result> resultBuffer = new LinkedBlockingQueue<>(1000);
        executor.submit(() -> resultFlusher(scan.getId(), resultBuffer));

        // 4. Semaphore for concurrency control
        Semaphore concurrencyLimiter = new Semaphore(scan.getConfig().getConcurrency().getWorkers());

        // 5. Submit worker tasks
        List<Future<?>> futures = new ArrayList<>();
        while (!taskQueue.isEmpty()) {
            ScanTask task = taskQueue.poll();
            concurrencyLimiter.acquire(); // Blocks if limit reached

            futures.add(executor.submit(() -> {
                try {
                    executeTask(task, resultBuffer);
                } finally {
                    concurrencyLimiter.release();
                }
            }));
        }

        // 6. Wait for completion
        for (Future<?> future : futures) {
            future.get(); // Blocks until task completes
        }
    }
}
```

**Key Mechanisms:**

1. **Virtual Thread Executor**: `newVirtualThreadPerTaskExecutor()` creates a new virtual thread for each task
2. **Task Queue**: Bounded queue prevents memory exhaustion
3. **Concurrency Limiter**: Semaphore caps active workers (e.g., 1000 concurrent requests)
4. **Result Buffer**: Decouples HTTP workers from database writes
5. **Structured Concurrency**: `try-with-resources` ensures cleanup

### Backpressure Handling

**Backpressure Flow:**

```
[Wordlist Loader] → [Task Queue (10K capacity)]
                           ↓
                    [Semaphore (1K permits)]
                           ↓
              [Virtual Thread Workers (1K active)]
                           ↓
               [Result Buffer (1K capacity)]
                           ↓
              [DB Connection Pool (20 connections)]
                           ↓
                     [PostgreSQL]
```

**What Happens When Downstream is Slow?**

| Bottleneck | Symptom | Backpressure Mechanism |
|------------|---------|------------------------|
| **Database slow** | Result buffer fills up | Workers block on `resultBuffer.offer()` (virtual thread parks) |
| **Workers at limit** | Semaphore saturated | Loader blocks on `semaphore.acquire()` (virtual thread parks) |
| **Task queue full** | Queue at capacity | Loader blocks on `taskQueue.offer()` (virtual thread parks) |

**Natural Flow Control:**
- No explicit reactive programming (no `Flux`, `Mono`, `Publisher`)
- Blocking operations park virtual threads (don't consume platform threads)
- System self-regulates to avoid memory exhaustion

---

## Database Architecture

### Schema Design

**Entity-Relationship Diagram:**

```
┌─────────────┐                ┌─────────────┐
│   scans     │1              N│  results    │
│─────────────│────────────────│─────────────│
│ PK id       │                │ PK id       │
│    target   │                │ FK scan_id  │
│    status   │                │    url      │
│    config   │                │    status   │
│    progress │                │    size     │
└─────────────┘                └─────────────┘
      │
      │1
      │
      │N
┌─────────────┐
│ scan_queue  │
│─────────────│
│ PK id       │
│ FK scan_id  │
│    url      │
│    status   │
└─────────────┘


┌─────────────┐                ┌─────────────┐
│  proxies    │                │ templates   │
│─────────────│                │─────────────│
│ PK id       │                │ PK id       │
│    host     │                │    name     │
│    port     │                │    config   │
│    healthy  │                │             │
└─────────────┘                └─────────────┘
```

**Core Tables:**

1. **scans**: Scan metadata and lifecycle state
2. **results**: Discovered endpoints (1:N with scans)
3. **scan_queue**: Pending work items for pause/resume (1:N with scans)
4. **proxies**: Proxy pool with health tracking
5. **templates**: Reusable scan configurations

### Indexing Strategy

**Index Selection Rationale:**

| Query Pattern | Index Type | Rationale |
|---------------|-----------|-----------|
| `SELECT * FROM scans WHERE status = 'RUNNING'` | B-tree on `status` | Equality filter, small cardinality |
| `SELECT * FROM results WHERE scan_id = 42 AND status_code = 200` | Composite B-tree on `(scan_id, status_code)` | Composite filter, covers query |
| `SELECT * FROM results WHERE url LIKE '%admin%'` | B-tree with `varchar_pattern_ops` | Pattern matching with wildcard |
| `SELECT * FROM scans WHERE config @> '{"proxy": {"enabled": true}}'::jsonb` | GIN on `config` | JSONB containment queries |
| `SELECT * FROM scan_queue WHERE scan_id = 42 AND status = 'PENDING'` | Partial index `WHERE status = 'PENDING'` | Filter on subset (pending items only) |

**Partial Index Example:**

```sql
-- Only index pending queue items (active work)
-- Completed items don't need indexing
CREATE INDEX idx_queue_scan_pending
ON scan_queue (scan_id, status)
WHERE status = 'PENDING';
```

**Benefits:**
- **Smaller index**: Only indexes subset of rows
- **Faster writes**: Less index maintenance
- **Faster queries**: Smaller index to scan

### JSONB Usage

**Why JSONB for Scan Configurations?**

Scan configurations are **semi-structured** with many optional fields:

```json
{
  "concurrency": {
    "workers": 50,
    "requestsPerSecond": 100
  },
  "proxy": {
    "enabled": true,
    "rotationStrategy": "PER_REQUEST"
  },
  "filters": {
    "statusCodes": [200, 301, 403],
    "excludeRegex": "^.*\\.css$"
  },
  "headers": {
    "User-Agent": "Mozilla/5.0...",
    "Custom-Header": "value"
  }
}
```

**Alternatives Considered:**

| Approach | Pros | Cons |
|----------|------|------|
| **Normalized tables** | Strong typing, foreign keys | Schema migrations for new fields, complex JOINs |
| **JSON text** | Schema flexibility | No indexing, no query support |
| **JSONB** | Schema flexibility + GIN indexing | Slightly larger storage |

**Decision:** JSONB for optimal flexibility + performance.

**JSONB Query Examples:**

```sql
-- Find scans with proxy enabled
SELECT * FROM scans
WHERE config @> '{"proxy": {"enabled": true}}';

-- Find scans with specific rate limit
SELECT * FROM scans
WHERE config -> 'concurrency' ->> 'requestsPerSecond' = '100';

-- Update nested JSONB field
UPDATE scans
SET config = jsonb_set(config, '{proxy,rotationStrategy}', '"TIME_BASED"')
WHERE id = 42;
```

---

## API Architecture

### REST API Design

**Resource-Based URLs:**

| Resource | Endpoints | CRUD Operations |
|----------|-----------|-----------------|
| **Scans** | `/api/v1/scans` | Create, Read, Update, Delete |
| **Results** | `/api/v1/scans/{id}/results` | Read (nested resource) |
| **Proxies** | `/api/v1/proxies` | Create, Read, Delete |
| **Templates** | `/api/v1/templates` | Create, Read, Update, Delete |
| **Comparisons** | `/api/v1/comparisons` | Create, Read |

**HTTP Method Semantics:**

| Method | Idempotent? | Safe? | Use Case |
|--------|------------|-------|----------|
| **GET** | ✅ Yes | ✅ Yes | Retrieve resources |
| **POST** | ❌ No | ❌ No | Create new resource |
| **PUT** | ✅ Yes | ❌ No | Update entire resource |
| **PATCH** | ❌ No | ❌ No | Update partial resource |
| **DELETE** | ✅ Yes | ❌ No | Delete resource |

**Status Code Usage:**

| Code | Meaning | Use Case |
|------|---------|----------|
| **200 OK** | Success | GET, PUT, PATCH successful |
| **201 Created** | Resource created | POST successful |
| **204 No Content** | Success, no body | DELETE successful |
| **400 Bad Request** | Client error | Validation failure |
| **404 Not Found** | Resource missing | Scan ID doesn't exist |
| **409 Conflict** | State conflict | Scan already running |
| **500 Internal Server Error** | Server error | Unhandled exception |

### WebSocket Architecture

**STOMP Protocol Over SockJS:**

```
Client                          Spring Boot
  │                                  │
  ├──────── HTTP Upgrade ────────────>│ (Upgrade to WebSocket)
  │<─────── 101 Switching ────────────│
  │                                  │
  ├──────── CONNECT ─────────────────>│ (STOMP handshake)
  │<─────── CONNECTED ─────────────────│
  │                                  │
  ├──────── SUBSCRIBE ───────────────>│ (Subscribe to /topic/scans/42/progress)
  │<─────── MESSAGE ───────────────────│ (Progress event)
  │<─────── MESSAGE ───────────────────│ (Progress event)
  │<─────── MESSAGE ───────────────────│ (Progress event)
  │                                  │
  ├──────── DISCONNECT ──────────────>│
  │<─────── RECEIPT ───────────────────│
  │                                  │
```

**Topic Destinations:**

| Destination | Purpose | Frequency |
|-------------|---------|-----------|
| `/topic/scans/{id}/progress` | Progress updates (%, req/sec) | Every 500ms |
| `/topic/scans/{id}/events` | Lifecycle events (started, completed) | On state change |
| `/topic/scans/{id}/results` | Live result stream | Per discovered endpoint |
| `/topic/system/notifications` | System alerts | On error/warning |

**Sending Progress Updates (Backend):**

```java
@Service
public class NotificationService {
    private final SimpMessagingTemplate messagingTemplate;

    public void sendProgress(Long scanId, ScanProgressEvent event) {
        messagingTemplate.convertAndSend(
            "/topic/scans/" + scanId + "/progress",
            event
        );
    }
}
```

**Receiving Updates (Frontend):**

```typescript
const client = new Client({
  brokerURL: 'ws://localhost:8080/ws',
  onConnect: () => {
    client.subscribe(`/topic/scans/${scanId}/progress`, (message) => {
      const progress = JSON.parse(message.body);
      updateUI(progress);
    });
  },
});
client.activate();
```

### Error Handling

**RFC 7807 Problem Details:**

```json
{
  "type": "https://statefulscanner.io/errors/scan-not-found",
  "title": "Scan Not Found",
  "status": 404,
  "detail": "Scan with ID 999 does not exist in the database.",
  "instance": "/api/v1/scans/999",
  "timestamp": "2026-02-22T10:30:00Z"
}
```

**Global Exception Handler:**

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ScanNotFoundException.class)
    public ResponseEntity<ProblemDetail> handleScanNotFound(ScanNotFoundException ex) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
            HttpStatus.NOT_FOUND,
            ex.getMessage()
        );
        problem.setType(URI.create("https://statefulscanner.io/errors/scan-not-found"));
        problem.setTitle("Scan Not Found");
        problem.setProperty("timestamp", Instant.now());
        return ResponseEntity.status(404).body(problem);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ProblemDetail> handleValidation(MethodArgumentNotValidException ex) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
            HttpStatus.BAD_REQUEST,
            "Request validation failed"
        );
        Map<String, String> violations = ex.getBindingResult().getFieldErrors().stream()
            .collect(Collectors.toMap(
                FieldError::getField,
                error -> error.getDefaultMessage()
            ));
        problem.setProperty("violations", violations);
        return ResponseEntity.status(400).body(problem);
    }
}
```

---

## Security Architecture

**Security Layers:**

| Layer | Controls |
|-------|----------|
| **Input Validation** | URL validation (SSRF prevention), wordlist size limits, rate limit bounds |
| **Network Security** | HTTPS in production, block internal IP ranges (10.x, 192.168.x, 127.x) |
| **Data Encryption** | Proxy credentials encrypted at rest, HTTPS for data in transit |
| **Authentication** | (Future) JWT or session-based authentication for multi-user mode |
| **Authorization** | (Future) Role-based access control (admin, analyst, viewer) |

**SSRF Prevention:**

```java
@Component
public class UrlValidator {

    private static final Set<String> BLOCKED_IP_RANGES = Set.of(
        "127.", "10.", "192.168.", "169.254.", "172.16."
    );

    public void validateTargetUrl(String url) {
        try {
            URI uri = new URI(url);
            String host = uri.getHost();

            // Check for blocked IP ranges
            if (BLOCKED_IP_RANGES.stream().anyMatch(host::startsWith)) {
                throw new InvalidConfigurationException("Internal IP addresses are not allowed");
            }

            // Perform DNS resolution and check resolved IP
            InetAddress address = InetAddress.getByName(host);
            if (address.isSiteLocalAddress() || address.isLoopbackAddress()) {
                throw new InvalidConfigurationException("Target resolves to internal IP");
            }

        } catch (URISyntaxException | UnknownHostException e) {
            throw new InvalidConfigurationException("Invalid target URL", e);
        }
    }
}
```

---

## Deployment Architecture

**Docker Compose Deployment:**

```yaml
version: '3.9'

services:
  backend:
    image: statefulscanner-backend:latest
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/statefulscanner
      SPRING_PROFILES_ACTIVE: prod
    depends_on:
      db:
        condition: service_healthy

  frontend:
    image: statefulscanner-frontend:latest
    ports:
      - "3000:80"
    depends_on:
      - backend

  db:
    image: postgres:16-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready"]
      interval: 10s
```

---

## Architecture Decision Records

### ADR-001: Layered Monolith Over Microservices

**Decision:** Build as a single Spring Boot application with strict layer separation.

**Rationale:**
- Single bounded domain (scan management)
- Small team, single deployment pipeline
- Avoid network latency and operational complexity
- Can extract scan engine later if needed

**Consequences:**
- ✅ Simpler deployment and debugging
- ✅ Lower operational overhead
- ❌ Harder to scale scan engine independently

### ADR-002: Virtual Threads Over Reactive (WebFlux)

**Decision:** Use Java 21 virtual threads with blocking-style code instead of Spring WebFlux.

**Rationale:**
- Equivalent concurrency to reactive (10,000+ concurrent I/O operations)
- Simpler code (no callbacks, no operators)
- Meaningful stack traces
- Easier debugging and testing

**Consequences:**
- ✅ More maintainable code
- ✅ Lower learning curve
- ❌ Slightly higher memory per virtual thread (~1 KB vs reactive subscriber)

### ADR-003: PostgreSQL JSONB for Configuration

**Decision:** Store scan configurations as JSONB columns instead of normalized tables.

**Rationale:**
- Semi-structured data with many optional fields
- Avoid frequent schema migrations
- GIN indexing enables fast queries on JSONB
- Simpler data model

**Consequences:**
- ✅ Schema flexibility
- ✅ No migrations for new config fields
- ❌ Slightly larger storage vs normalized
- ❌ No foreign key constraints within JSON

---

## Quality Attributes

| Attribute | Target | Implementation |
|-----------|--------|----------------|
| **Performance** | 10,000 req/sec | Virtual threads, batched DB writes, rate limiting |
| **Scalability** | 100 concurrent scans | Horizontal scaling (add more backend instances) |
| **Availability** | 99.9% uptime | Health checks, restart on failure, database replication |
| **Maintainability** | Add feature in <2 days | Layered architecture, clear separation of concerns |
| **Testability** | 80% code coverage | Unit tests (service layer), integration tests (repositories) |
| **Security** | OWASP Top 10 compliance | Input validation, SSRF prevention, HTTPS |

---

## Related Pages

- [Requirements](Requirements.md) - System requirements and dependencies
- [Backend Guide](Backend-Guide.md) - Backend development patterns
- [API Reference](API-Reference.md) - Complete API documentation
- [Getting Started](Getting-Started.md) - Installation and setup

---

**Last Updated:** 2026-02-22
**Maintained By:** StatefulScanner Architecture Team
