# StatefulScanner Backend Development Guide

> Comprehensive guide to backend development patterns, best practices, and implementation details for StatefulScanner

---

## Table of Contents

- [Development Environment Setup](#development-environment-setup)
- [Project Structure](#project-structure)
- [Spring Boot Patterns](#spring-boot-patterns)
  - [Dependency Injection](#dependency-injection)
  - [Configuration Management](#configuration-management)
  - [Profile-Based Configuration](#profile-based-configuration)
- [Virtual Threads Implementation](#virtual-threads-implementation)
  - [Creating Virtual Thread Executors](#creating-virtual-thread-executors)
  - [Scan Engine Implementation](#scan-engine-implementation)
  - [Avoiding Virtual Thread Pitfalls](#avoiding-virtual-thread-pitfalls)
- [JPA and Database Patterns](#jpa-and-database-patterns)
  - [Entity Design](#entity-design)
  - [Repository Patterns](#repository-patterns)
  - [Transaction Management](#transaction-management)
  - [Query Optimization](#query-optimization)
- [REST API Development](#rest-api-development)
  - [Controller Best Practices](#controller-best-practices)
  - [Request/Response DTOs](#requestresponse-dtos)
  - [Validation Patterns](#validation-patterns)
  - [Exception Handling](#exception-handling)
- [WebSocket Implementation](#websocket-implementation)
- [Testing Strategies](#testing-strategies)
- [Performance Optimization](#performance-optimization)
- [Common Patterns and Utilities](#common-patterns-and-utilities)
- [Debugging and Troubleshooting](#debugging-and-troubleshooting)

---

## Development Environment Setup

### IDE Configuration

**IntelliJ IDEA (Recommended):**

```xml
<!-- .idea/codeStyles/Project.xml -->
<code_scheme name="Project" version="173">
  <option name="RIGHT_MARGIN" value="120" />
  <JavaCodeStyleSettings>
    <option name="IMPORT_LAYOUT_TABLE">
      <value>
        <package name="java" withSubpackages="true" static="false" />
        <package name="javax" withSubpackages="true" static="false" />
        <package name="org.springframework" withSubpackages="true" static="false" />
        <emptyLine />
        <package name="" withSubpackages="true" static="false" />
        <emptyLine />
        <package name="" withSubpackages="true" static="true" />
      </value>
    </option>
  </JavaCodeStyleSettings>
</code_scheme>
```

**Required Plugins:**
- Lombok Plugin (for `@Data`, `@Builder`, etc.)
- Spring Boot Assistant (code completion, navigation)
- JPA Buddy (entity visualization, query testing)

### Maven Configuration

**pom.xml** key sections:

```xml
<properties>
    <java.version>21</java.version>
    <spring-boot.version>3.2.2</spring-boot.version>
    <lombok.version>1.18.30</lombok.version>
</properties>

<dependencies>
    <!-- Spring Boot Starters -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- Database -->
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- Lombok -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

---

## Project Structure

```
src/main/java/com/statefulscanner/
├── config/
│   ├── AsyncConfig.java              # Virtual thread executor
│   ├── WebSocketConfig.java          # STOMP/SockJS setup
│   ├── CorsConfig.java               # CORS for React dev
│   └── JacksonConfig.java            # JSON serialization
├── controller/
│   ├── ScanController.java
│   ├── ResultController.java
│   └── ProxyController.java
├── dto/
│   ├── request/
│   │   └── CreateScanRequest.java
│   └── response/
│       └── ScanResponse.java
├── entity/
│   ├── Scan.java
│   ├── Result.java
│   └── Proxy.java
├── repository/
│   ├── ScanRepository.java
│   └── ResultRepository.java
├── service/
│   ├── ScanService.java
│   ├── ScanExecutionService.java
│   └── RequestDispatcherService.java
├── engine/
│   ├── ScanEngine.java
│   ├── ScanWorker.java
│   └── RateLimiter.java
├── exception/
│   ├── ScanNotFoundException.java
│   └── GlobalExceptionHandler.java
├── mapper/
│   └── ScanMapper.java
└── StatefulScannerApplication.java

src/main/resources/
├── application.yml                   # Default config
├── application-dev.yml               # Development profile
├── application-prod.yml              # Production profile
└── db/migration/                     # Flyway migrations
    ├── V1__initial_schema.sql
    └── V2__add_templates.sql
```

---

## Spring Boot Patterns

### Dependency Injection

**Constructor Injection (Preferred):**

```java
@Service
@RequiredArgsConstructor  // Lombok generates constructor
public class ScanService {

    private final ScanRepository scanRepository;
    private final ScanExecutionService executionService;
    private final ScanMapper scanMapper;

    public ScanResponse createScan(CreateScanRequest request) {
        Scan scan = new Scan();
        scan.setTargetUrl(request.getTargetUrl());
        scan.setStatus(ScanStatus.PENDING);

        scan = scanRepository.save(scan);
        executionService.startScan(scan.getId());

        return scanMapper.toResponse(scan);
    }
}
```

**Why Constructor Injection?**
- ✅ Immutable dependencies (final fields)
- ✅ Easier to test (no reflection needed)
- ✅ Clear dependencies (visible in constructor)
- ❌ Field injection (`@Autowired` on fields) is discouraged

**Alternative (Manual Constructor):**

```java
@Service
public class ScanService {

    private final ScanRepository scanRepository;
    private final ScanExecutionService executionService;

    public ScanService(ScanRepository scanRepository,
                       ScanExecutionService executionService) {
        this.scanRepository = scanRepository;
        this.executionService = executionService;
    }
}
```

### Configuration Management

**application.yml (Hierarchical Configuration):**

```yaml
spring:
  application:
    name: statefulscanner

  datasource:
    url: ${DB_URL:jdbc:postgresql://localhost:5432/statefulscanner}
    username: ${DB_USERNAME:scanner_user}
    password: ${DB_PASSWORD:scanner_password}

  jpa:
    hibernate:
      ddl-auto: validate  # Flyway manages schema
    open-in-view: false   # Prevent lazy loading in controllers

scanner:
  defaults:
    workers: 50
    requests-per-second: 100
  wordlists:
    storage-path: ${WORDLIST_PATH:./data/wordlists}
    max-upload-size-mb: 100
```

**@ConfigurationProperties (Type-Safe Config):**

```java
@ConfigurationProperties(prefix = "scanner.defaults")
@Validated
@Data
public class ScannerProperties {

    @Min(1)
    @Max(10000)
    private int workers = 50;

    @Min(1)
    @Max(10000)
    private int requestsPerSecond = 100;

    private int burstCapacity = 200;
}

// Enable in main application class
@SpringBootApplication
@EnableConfigurationProperties(ScannerProperties.class)
public class StatefulScannerApplication {
    public static void main(String[] args) {
        SpringApplication.run(StatefulScannerApplication.class, args);
    }
}

// Inject in services
@Service
@RequiredArgsConstructor
public class ScanService {
    private final ScannerProperties properties;

    public int getDefaultWorkers() {
        return properties.getWorkers();
    }
}
```

### Profile-Based Configuration

**Development Profile (application-dev.yml):**

```yaml
spring:
  jpa:
    show-sql: true          # Log SQL queries
    properties:
      hibernate:
        format_sql: true    # Format SQL output

logging:
  level:
    com.statefulscanner: DEBUG
    org.springframework.web: DEBUG
    org.hibernate.SQL: DEBUG
```

**Production Profile (application-prod.yml):**

```yaml
spring:
  jpa:
    show-sql: false

logging:
  level:
    com.statefulscanner: INFO
    org.springframework.web: WARN

server:
  compression:
    enabled: true
```

**Activate Profile:**

```bash
# Via command line
java -jar statefulscanner.jar --spring.profiles.active=dev

# Via environment variable
export SPRING_PROFILES_ACTIVE=prod
java -jar statefulscanner.jar

# In application.yml (default)
spring:
  profiles:
    active: dev
```

---

## Virtual Threads Implementation

### Creating Virtual Thread Executors

**AsyncConfig.java:**

```java
@Configuration
public class AsyncConfig {

    /**
     * Primary executor for scan workers.
     * Creates a new virtual thread for each submitted task.
     */
    @Bean("scanExecutor")
    public ExecutorService scanExecutor() {
        return Executors.newVirtualThreadPerTaskExecutor();
    }

    /**
     * Enable virtual threads for Spring's @Async methods and Tomcat.
     */
    @Bean
    public TaskExecutor taskExecutor() {
        return new TaskExecutorAdapter(Executors.newVirtualThreadPerTaskExecutor());
    }
}

// application.yml
spring:
  threads:
    virtual:
      enabled: true  # Enable virtual threads for Tomcat request handling
```

### Scan Engine Implementation

**ScanEngine.java (Core Scanning Logic):**

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class ScanEngine {

    private final ExecutorService scanExecutor;
    private final RequestDispatcherService requestDispatcher;
    private final ResultRepository resultRepository;
    private final NotificationService notificationService;

    private static final int BATCH_SIZE = 100;
    private static final long FLUSH_INTERVAL_MS = 500;

    public void execute(Scan scan, List<String> wordlist) {
        log.info("Starting scan {} with {} URLs", scan.getId(), wordlist.size());

        BlockingQueue<ScanTask> taskQueue = new LinkedBlockingQueue<>(10000);
        BlockingQueue<Result> resultBuffer = new LinkedBlockingQueue<>(1000);
        Semaphore concurrencyLimiter = new Semaphore(scan.getConfig().getWorkers());

        AtomicLong completedCount = new AtomicLong(0);
        AtomicLong failedCount = new AtomicLong(0);
        AtomicBoolean running = new AtomicBoolean(true);

        // 1. Populate task queue
        wordlist.forEach(word -> taskQueue.offer(
            new ScanTask(scan.getId(), scan.getTargetUrl() + "/" + word)
        ));

        // 2. Start result flusher (separate virtual thread)
        Future<?> flusher = scanExecutor.submit(() ->
            resultFlusher(scan.getId(), resultBuffer, running)
        );

        // 3. Submit worker tasks
        List<Future<?>> workers = new ArrayList<>();
        while (!taskQueue.isEmpty() && running.get()) {
            ScanTask task = taskQueue.poll();
            if (task == null) break;

            try {
                concurrencyLimiter.acquire();  // Blocks virtual thread
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                break;
            }

            workers.add(scanExecutor.submit(() -> {
                try {
                    executeTask(task, scan, resultBuffer, completedCount, failedCount);
                } finally {
                    concurrencyLimiter.release();
                }
            }));
        }

        // 4. Wait for all workers
        workers.forEach(future -> {
            try {
                future.get();
            } catch (Exception e) {
                log.error("Worker failed", e);
            }
        });

        // 5. Shutdown flusher
        running.set(false);
        try {
            flusher.get(5, TimeUnit.SECONDS);
        } catch (Exception e) {
            log.error("Flusher shutdown failed", e);
        }

        log.info("Scan {} completed: {} successful, {} failed",
            scan.getId(), completedCount.get(), failedCount.get());
    }

    private void executeTask(ScanTask task, Scan scan,
                            BlockingQueue<Result> resultBuffer,
                            AtomicLong completedCount,
                            AtomicLong failedCount) {
        try {
            RequestResult result = requestDispatcher.dispatch(task, scan.getConfig());

            if (result.isSuccess()) {
                Result entity = mapToResult(task, result);
                resultBuffer.offer(entity, 5, TimeUnit.SECONDS);
                completedCount.incrementAndGet();
            } else {
                failedCount.incrementAndGet();
            }

        } catch (Exception e) {
            log.error("Task execution failed for URL: {}", task.getUrl(), e);
            failedCount.incrementAndGet();
        }
    }

    private void resultFlusher(Long scanId,
                               BlockingQueue<Result> resultBuffer,
                               AtomicBoolean running) {
        List<Result> batch = new ArrayList<>(BATCH_SIZE);
        long lastFlush = System.currentTimeMillis();

        while (running.get() || !resultBuffer.isEmpty()) {
            try {
                Result item = resultBuffer.poll(FLUSH_INTERVAL_MS, TimeUnit.MILLISECONDS);

                if (item != null) {
                    batch.add(item);
                }

                boolean shouldFlush = batch.size() >= BATCH_SIZE ||
                    (System.currentTimeMillis() - lastFlush) >= FLUSH_INTERVAL_MS;

                if (shouldFlush && !batch.isEmpty()) {
                    resultRepository.saveAll(batch);
                    batch.clear();
                    lastFlush = System.currentTimeMillis();

                    // Send progress update
                    notificationService.sendProgress(scanId);
                }

            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                break;
            }
        }
    }
}
```

### Avoiding Virtual Thread Pitfalls

**❌ DON'T: Use synchronized blocks**

```java
// BAD: Pins carrier thread
private synchronized void updateCounter() {
    counter++;
}
```

**✅ DO: Use ReentrantLock or atomic operations**

```java
// GOOD: Virtual thread-friendly
private final AtomicInteger counter = new AtomicInteger(0);

private void updateCounter() {
    counter.incrementAndGet();
}

// Or use ReentrantLock for complex critical sections
private final ReentrantLock lock = new ReentrantLock();

private void criticalSection() {
    lock.lock();
    try {
        // Critical code
    } finally {
        lock.unlock();
    }
}
```

**❌ DON'T: Use ThreadLocal heavily**

```java
// BAD: ThreadLocal with virtual threads can cause memory leaks
private static final ThreadLocal<Context> context = new ThreadLocal<>();
```

**✅ DO: Use ScopedValue (Java 21 Preview)**

```java
// GOOD: ScopedValue is virtual thread-aware
private static final ScopedValue<Context> context = ScopedValue.newInstance();

ScopedValue.where(context, new Context()).run(() -> {
    // Use context.get()
});
```

---

## JPA and Database Patterns

### Entity Design

**Scan Entity (Complete Example):**

```java
@Entity
@Table(name = "scans", indexes = {
    @Index(name = "idx_scans_status", columnList = "status"),
    @Index(name = "idx_scans_target", columnList = "target_url")
})
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Scan {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "target_url", nullable = false, length = 2048)
    private String targetUrl;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 50)
    private ScanStatus status;

    @JdbcTypeCode(SqlTypes.JSON)
    @Column(columnDefinition = "jsonb", nullable = false)
    private ScanConfig config;

    @Column(name = "start_time")
    private Instant startTime;

    @Column(name = "end_time")
    private Instant endTime;

    @Column(name = "total_requests", nullable = false)
    @Builder.Default
    private int totalRequests = 0;

    @Column(name = "successful_requests", nullable = false)
    @Builder.Default
    private int successfulRequests = 0;

    @Column(name = "failed_requests", nullable = false)
    @Builder.Default
    private int failedRequests = 0;

    @Column(name = "progress_percent", nullable = false, precision = 5, scale = 2)
    @Builder.Default
    private BigDecimal progressPercent = BigDecimal.ZERO;

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt;

    @Column(name = "updated_at", nullable = false)
    private Instant updatedAt;

    @OneToMany(mappedBy = "scan", cascade = CascadeType.ALL, orphanRemoval = true)
    @Builder.Default
    private List<Result> results = new ArrayList<>();

    @PrePersist
    protected void onCreate() {
        createdAt = Instant.now();
        updatedAt = Instant.now();
    }

    @PreUpdate
    protected void onUpdate() {
        updatedAt = Instant.now();
    }

    // Business methods
    public void markAsRunning() {
        this.status = ScanStatus.RUNNING;
        this.startTime = Instant.now();
    }

    public void markAsCompleted() {
        this.status = ScanStatus.COMPLETED;
        this.endTime = Instant.now();
        this.progressPercent = new BigDecimal("100.00");
    }

    public void updateProgress(long completed, long total) {
        this.progressPercent = BigDecimal.valueOf(completed * 100.0 / total)
            .setScale(2, RoundingMode.HALF_UP);
    }
}
```

**Entity Annotations Explained:**

| Annotation | Purpose | Example |
|------------|---------|---------|
| `@Entity` | Mark as JPA entity | Maps to database table |
| `@Table(name = "...")` | Specify table name | `@Table(name = "scans")` |
| `@Id` | Primary key | Usually on `id` field |
| `@GeneratedValue` | Auto-increment strategy | `GenerationType.IDENTITY` for PostgreSQL |
| `@Column` | Column constraints | `nullable = false`, `length = 2048` |
| `@Enumerated(EnumType.STRING)` | Store enum as string | `"RUNNING"` vs `1` |
| `@JdbcTypeCode(SqlTypes.JSON)` | JSONB column | Hibernate 6+ feature |
| `@OneToMany` | Relationship | Scan has many Results |
| `@PrePersist` | Before INSERT | Set `createdAt`, `updatedAt` |
| `@PreUpdate` | Before UPDATE | Update `updatedAt` |

### Repository Patterns

**Basic Repository (Spring Data JPA):**

```java
public interface ScanRepository extends JpaRepository<Scan, Long> {

    // Query method (derived from method name)
    List<Scan> findByStatus(ScanStatus status);

    // Query with pagination
    Page<Scan> findByTargetUrlContaining(String domain, Pageable pageable);

    // Count method
    long countByStatus(ScanStatus status);

    // Exists check
    boolean existsByTargetUrlAndStatus(String targetUrl, ScanStatus status);
}
```

**Custom JPQL Queries:**

```java
public interface ResultRepository extends JpaRepository<Result, Long> {

    @Query("SELECT r FROM Result r WHERE r.scan.id = :scanId " +
           "AND r.statusCode IN :statusCodes " +
           "ORDER BY r.discoveredAt DESC")
    List<Result> findByScanAndStatusCodes(
        @Param("scanId") Long scanId,
        @Param("statusCodes") List<Integer> statusCodes
    );

    // Projection to avoid fetching entire entity
    @Query("SELECT r.url, r.statusCode, r.responseSize FROM Result r " +
           "WHERE r.scan.id = :scanId")
    List<Object[]> findUrlsAndStatusByScan(@Param("scanId") Long scanId);

    // Native SQL for performance
    @Query(value = "SELECT * FROM results WHERE scan_id = :scanId " +
                   "AND body_hash = :bodyHash LIMIT 1",
           nativeQuery = true)
    Optional<Result> findByHashNative(@Param("scanId") Long scanId,
                                       @Param("bodyHash") String bodyHash);
}
```

**Batch Insert (Performance Critical):**

```java
@Repository
public class ResultRepositoryCustom {

    @PersistenceContext
    private EntityManager entityManager;

    @Transactional
    public void batchInsert(List<Result> results) {
        int batchSize = 50;
        for (int i = 0; i < results.size(); i++) {
            entityManager.persist(results.get(i));
            if (i % batchSize == 0 && i > 0) {
                entityManager.flush();
                entityManager.clear();
            }
        }
        entityManager.flush();
        entityManager.clear();
    }
}
```

### Transaction Management

**@Transactional Patterns:**

```java
@Service
@Transactional  // Class-level: all methods are transactional
public class ScanService {

    @Transactional(readOnly = true)  // Optimization for read-only
    public ScanResponse getScan(Long id) {
        Scan scan = scanRepository.findById(id)
            .orElseThrow(() -> new ScanNotFoundException(id));
        return scanMapper.toResponse(scan);
    }

    @Transactional  // Read-write transaction
    public ScanResponse createScan(CreateScanRequest request) {
        Scan scan = new Scan();
        scan.setTargetUrl(request.getTargetUrl());
        scan = scanRepository.save(scan);
        return scanMapper.toResponse(scan);
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void logAudit(String action) {
        // Runs in separate transaction (commits even if parent rolls back)
        auditRepository.save(new AuditLog(action));
    }
}
```

**Transaction Isolation Levels:**

```java
@Transactional(isolation = Isolation.SERIALIZABLE)
public void pauseScan(Long scanId) {
    // Highest isolation: prevents concurrent modifications
    // Use for critical state changes
}

@Transactional(isolation = Isolation.READ_COMMITTED)
public List<Result> getResults(Long scanId) {
    // Default: prevents dirty reads
    // Sufficient for most operations
}
```

### Query Optimization

**N+1 Query Problem:**

```java
// ❌ BAD: N+1 queries (1 query for scans, N queries for results)
@Transactional(readOnly = true)
public List<ScanResponse> getAllScans() {
    List<Scan> scans = scanRepository.findAll();
    return scans.stream()
        .map(scan -> {
            int resultCount = scan.getResults().size();  // Lazy load triggers query
            return new ScanResponse(scan.getId(), resultCount);
        })
        .toList();
}

// ✅ GOOD: Single query with JOIN FETCH
@Query("SELECT s FROM Scan s LEFT JOIN FETCH s.results WHERE s.status = :status")
List<Scan> findByStatusWithResults(@Param("status") ScanStatus status);

// ✅ ALTERNATIVE: Use DTO projection
@Query("SELECT new com.statefulscanner.dto.ScanSummary(s.id, COUNT(r)) " +
       "FROM Scan s LEFT JOIN s.results r GROUP BY s.id")
List<ScanSummary> findAllSummaries();
```

---

## REST API Development

### Controller Best Practices

**ScanController.java (Complete Example):**

```java
@RestController
@RequestMapping("/api/v1/scans")
@RequiredArgsConstructor
@Slf4j
public class ScanController {

    private final ScanService scanService;

    @PostMapping
    public ResponseEntity<ScanResponse> createScan(
            @Valid @RequestBody CreateScanRequest request) {

        log.info("Creating scan for target: {}", request.getTargetUrl());

        ScanResponse scan = scanService.createScan(request);

        return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(scan);
    }

    @GetMapping
    public ResponseEntity<PagedResponse<ScanResponse>> listScans(
            @RequestParam(required = false) ScanStatus status,
            @PageableDefault(size = 20, sort = "createdAt", direction = Sort.Direction.DESC)
            Pageable pageable) {

        Page<ScanResponse> scans = scanService.findAll(status, pageable);

        return ResponseEntity.ok(PagedResponse.of(scans));
    }

    @GetMapping("/{id}")
    public ResponseEntity<ScanResponse> getScan(@PathVariable Long id) {
        ScanResponse scan = scanService.getScan(id);
        return ResponseEntity.ok(scan);
    }

    @PostMapping("/{id}/pause")
    public ResponseEntity<ScanResponse> pauseScan(@PathVariable Long id) {
        ScanResponse scan = scanService.pauseScan(id);
        return ResponseEntity.ok(scan);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteScan(@PathVariable Long id) {
        scanService.deleteScan(id);
        return ResponseEntity.noContent().build();
    }
}
```

**Controller Annotations:**

| Annotation | Purpose | Example |
|------------|---------|---------|
| `@RestController` | Combines `@Controller` + `@ResponseBody` | All methods return JSON |
| `@RequestMapping` | Base URL path | `/api/v1/scans` |
| `@PostMapping` | Handle HTTP POST | Create resource |
| `@GetMapping` | Handle HTTP GET | Retrieve resource |
| `@PathVariable` | Extract URL segment | `/scans/{id}` |
| `@RequestParam` | Extract query parameter | `?status=RUNNING` |
| `@RequestBody` | Parse JSON body | Request DTO |
| `@Valid` | Trigger bean validation | Validates request DTO |

### Request/Response DTOs

**CreateScanRequest.java:**

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class CreateScanRequest {

    @NotBlank(message = "Target URL is required")
    @URL(message = "Target URL must be valid")
    @Pattern(regexp = "^https?://.*", message = "URL must start with http:// or https://")
    private String targetUrl;

    @NotBlank(message = "Wordlist ID is required")
    private String wordlistId;

    @Valid
    @NotNull(message = "Configuration is required")
    private ScanConfigDto config;
}

@Data
public class ScanConfigDto {

    @Valid
    @NotNull
    private ConcurrencyConfig concurrency;

    @Valid
    private ProxyConfig proxy;

    @Data
    public static class ConcurrencyConfig {
        @Min(1)
        @Max(10000)
        private int workers = 50;

        @Min(1)
        @Max(10000)
        private int requestsPerSecond = 100;
    }

    @Data
    public static class ProxyConfig {
        private boolean enabled = false;

        @Pattern(regexp = "PER_REQUEST|ON_ERROR|TIME_BASED")
        private String rotationStrategy = "PER_REQUEST";
    }
}
```

**ScanResponse.java:**

```java
@Data
@Builder
public class ScanResponse {

    private Long id;
    private String targetUrl;
    private ScanStatus status;
    private ScanConfigDto config;
    private Instant startTime;
    private Instant endTime;
    private int totalRequests;
    private int successfulRequests;
    private int failedRequests;
    private BigDecimal progressPercent;
    private Instant createdAt;
    private Instant updatedAt;
}
```

**Mapper (Entity → DTO):**

```java
@Component
public class ScanMapper {

    public ScanResponse toResponse(Scan scan) {
        return ScanResponse.builder()
            .id(scan.getId())
            .targetUrl(scan.getTargetUrl())
            .status(scan.getStatus())
            .config(toConfigDto(scan.getConfig()))
            .startTime(scan.getStartTime())
            .endTime(scan.getEndTime())
            .totalRequests(scan.getTotalRequests())
            .successfulRequests(scan.getSuccessfulRequests())
            .failedRequests(scan.getFailedRequests())
            .progressPercent(scan.getProgressPercent())
            .createdAt(scan.getCreatedAt())
            .updatedAt(scan.getUpdatedAt())
            .build();
    }

    private ScanConfigDto toConfigDto(ScanConfig config) {
        // Map domain config to DTO
        return new ScanConfigDto(/* ... */);
    }
}
```

### Validation Patterns

**Bean Validation Annotations:**

| Annotation | Purpose | Example |
|------------|---------|---------|
| `@NotNull` | Field cannot be null | `@NotNull String name` |
| `@NotBlank` | String not null/empty/whitespace | `@NotBlank String url` |
| `@Min`, `@Max` | Numeric bounds | `@Min(1) @Max(10000) int workers` |
| `@Size` | Collection/string size | `@Size(min = 1, max = 100) List<String>` |
| `@Email` | Valid email format | `@Email String email` |
| `@URL` | Valid URL format | `@URL String targetUrl` |
| `@Pattern` | Regex match | `@Pattern(regexp = "^https?://.*")` |

**Custom Validator:**

```java
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = TargetUrlValidator.class)
public @interface ValidTargetUrl {
    String message() default "Invalid target URL (internal IPs not allowed)";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class TargetUrlValidator implements ConstraintValidator<ValidTargetUrl, String> {

    @Override
    public boolean isValid(String url, ConstraintValidatorContext context) {
        if (url == null) return false;

        try {
            URI uri = new URI(url);
            String host = uri.getHost();

            // Block internal IP ranges
            if (host.startsWith("127.") || host.startsWith("10.") ||
                host.startsWith("192.168.") || host.startsWith("169.254.")) {
                return false;
            }

            return true;
        } catch (URISyntaxException e) {
            return false;
        }
    }
}

// Usage in DTO
@ValidTargetUrl
private String targetUrl;
```

### Exception Handling

**GlobalExceptionHandler.java:**

```java
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    @ExceptionHandler(ScanNotFoundException.class)
    public ResponseEntity<ProblemDetail> handleScanNotFound(ScanNotFoundException ex) {
        log.error("Scan not found: {}", ex.getMessage());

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
        Map<String, String> violations = ex.getBindingResult().getFieldErrors().stream()
            .collect(Collectors.toMap(
                FieldError::getField,
                error -> Objects.requireNonNullElse(error.getDefaultMessage(), "Invalid value")
            ));

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
            HttpStatus.BAD_REQUEST,
            "Request validation failed"
        );
        problem.setType(URI.create("https://statefulscanner.io/errors/validation-error"));
        problem.setTitle("Validation Error");
        problem.setProperty("violations", violations);

        return ResponseEntity.status(400).body(problem);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ProblemDetail> handleGeneric(Exception ex) {
        log.error("Unhandled exception", ex);

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
            HttpStatus.INTERNAL_SERVER_ERROR,
            "An unexpected error occurred"
        );
        problem.setType(URI.create("https://statefulscanner.io/errors/internal-error"));
        problem.setTitle("Internal Server Error");

        return ResponseEntity.status(500).body(problem);
    }
}
```

---

## WebSocket Implementation

**WebSocketConfig.java:**

```java
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void configureMessageBroker(MessageBrokerRegistry config) {
        config.enableSimpleBroker("/topic", "/queue");
        config.setApplicationDestinationPrefixes("/app");
    }

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws")
                .setAllowedOriginPatterns("*")
                .withSockJS();
    }
}
```

**NotificationService.java:**

```java
@Service
@RequiredArgsConstructor
public class NotificationService {

    private final SimpMessagingTemplate messagingTemplate;
    private final ScanRepository scanRepository;

    public void sendProgress(Long scanId) {
        Scan scan = scanRepository.findById(scanId).orElse(null);
        if (scan == null) return;

        ScanProgressEvent event = ScanProgressEvent.builder()
            .scanId(scanId)
            .completedRequests(scan.getSuccessfulRequests() + scan.getFailedRequests())
            .totalRequests(scan.getTotalRequests())
            .progressPercent(scan.getProgressPercent())
            .requestsPerSecond(calculateRps(scan))
            .timestamp(Instant.now())
            .build();

        messagingTemplate.convertAndSend(
            "/topic/scans/" + scanId + "/progress",
            event
        );
    }

    public void sendCompletionEvent(Long scanId) {
        Scan scan = scanRepository.findById(scanId).orElse(null);
        if (scan == null) return;

        ScanCompletedEvent event = ScanCompletedEvent.builder()
            .scanId(scanId)
            .status(scan.getStatus())
            .totalRequests(scan.getTotalRequests())
            .successfulRequests(scan.getSuccessfulRequests())
            .failedRequests(scan.getFailedRequests())
            .timestamp(Instant.now())
            .build();

        messagingTemplate.convertAndSend(
            "/topic/scans/" + scanId + "/events",
            event
        );
    }
}
```

---

## Testing Strategies

**Unit Test (Service Layer):**

```java
@ExtendWith(MockitoExtension.class)
class ScanServiceTest {

    @Mock
    private ScanRepository scanRepository;

    @Mock
    private ScanExecutionService executionService;

    @Mock
    private ScanMapper scanMapper;

    @InjectMocks
    private ScanService scanService;

    @Test
    void createScan_ShouldSaveAndStartScan() {
        // Given
        CreateScanRequest request = new CreateScanRequest("https://example.com", "common-1k", new ScanConfigDto());
        Scan scan = new Scan();
        scan.setId(1L);
        ScanResponse response = new ScanResponse();

        when(scanRepository.save(any(Scan.class))).thenReturn(scan);
        when(scanMapper.toResponse(scan)).thenReturn(response);

        // When
        ScanResponse result = scanService.createScan(request);

        // Then
        assertThat(result).isNotNull();
        verify(scanRepository).save(any(Scan.class));
        verify(executionService).startScan(1L);
    }
}
```

**Integration Test (Repository Layer):**

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Testcontainers
class ScanRepositoryTest {

    @Container
    private static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine")
        .withDatabaseName("testdb")
        .withUsername("test")
        .withPassword("test");

    @Autowired
    private ScanRepository scanRepository;

    @Test
    void findByStatus_ShouldReturnScansWithStatus() {
        // Given
        Scan scan1 = new Scan();
        scan1.setTargetUrl("https://example.com");
        scan1.setStatus(ScanStatus.RUNNING);
        scanRepository.save(scan1);

        Scan scan2 = new Scan();
        scan2.setTargetUrl("https://test.com");
        scan2.setStatus(ScanStatus.COMPLETED);
        scanRepository.save(scan2);

        // When
        List<Scan> runningScans = scanRepository.findByStatus(ScanStatus.RUNNING);

        // Then
        assertThat(runningScans).hasSize(1);
        assertThat(runningScans.get(0).getTargetUrl()).isEqualTo("https://example.com");
    }
}
```

**REST API Test (Controller Layer):**

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class ScanControllerIntegrationTest {

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void createScan_ShouldReturn201Created() {
        // Given
        CreateScanRequest request = new CreateScanRequest(
            "https://example.com",
            "common-1k",
            new ScanConfigDto()
        );

        // When
        ResponseEntity<ScanResponse> response = restTemplate.postForEntity(
            "/api/v1/scans",
            request,
            ScanResponse.class
        );

        // Then
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(response.getBody()).isNotNull();
        assertThat(response.getBody().getTargetUrl()).isEqualTo("https://example.com");
    }
}
```

---

## Performance Optimization

**1. Database Query Optimization:**

```java
// Use projections to fetch only needed columns
interface ScanSummary {
    Long getId();
    String getTargetUrl();
    ScanStatus getStatus();
}

@Query("SELECT s.id as id, s.targetUrl as targetUrl, s.status as status FROM Scan s")
List<ScanSummary> findAllSummaries();
```

**2. Batch Processing:**

```java
// Configure batch size in application.yml
spring:
  jpa:
    properties:
      hibernate:
        jdbc:
          batch_size: 50
        order_inserts: true
        order_updates: true
```

**3. Caching:**

```java
@EnableCaching
@Configuration
public class CacheConfig {

    @Bean
    public CacheManager cacheManager() {
        return new ConcurrentMapCacheManager("scans", "proxies");
    }
}

@Service
public class ProxyService {

    @Cacheable("proxies")
    public List<Proxy> getHealthyProxies() {
        return proxyRepository.findByIsHealthy(true);
    }

    @CacheEvict(value = "proxies", allEntries = true)
    public void updateProxyHealth(Long proxyId, boolean healthy) {
        // Update invalidates cache
    }
}
```

---

## Common Patterns and Utilities

**Retry Logic:**

```java
@Service
public class RequestDispatcherService {

    public RequestResult dispatch(ScanTask task, ScanConfig config) {
        int maxRetries = config.getRetry().getMaxAttempts();
        long delayMs = config.getRetry().getInitialDelayMs();

        for (int attempt = 1; attempt <= maxRetries; attempt++) {
            try {
                return executeRequest(task);
            } catch (IOException e) {
                if (attempt == maxRetries) {
                    throw new RuntimeException("Max retries exceeded", e);
                }
                Thread.sleep(delayMs * attempt);  // Exponential backoff
            }
        }
    }
}
```

**Circuit Breaker (Future Enhancement):**

```java
// Using Resilience4j
@CircuitBreaker(name = "scanEngine", fallbackMethod = "fallbackScan")
public void executeTask(ScanTask task) {
    // Execute HTTP request
}

public void fallbackScan(ScanTask task, Exception ex) {
    log.error("Circuit breaker triggered for task: {}", task.getUrl(), ex);
    // Handle failure gracefully
}
```

---

## Debugging and Troubleshooting

**Enable SQL Logging:**

```yaml
# application-dev.yml
logging:
  level:
    org.hibernate.SQL: DEBUG
    org.hibernate.type.descriptor.sql.BasicBinder: TRACE  # Log bind parameters
```

**Debug Virtual Threads:**

```java
// Add to JVM options
-Djdk.tracePinnedThreads=full

// Logs when virtual threads pin carrier threads
```

**Actuator Endpoints for Debugging:**

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, metrics, threaddump, heapdump
```

Access: `http://localhost:8080/actuator/threaddump`

---

## Related Pages

- [Architecture](Architecture.md) - System design and patterns
- [API Reference](API-Reference.md) - Complete API documentation
- [Requirements](Requirements.md) - System requirements
- [Frontend Guide](Frontend-Guide.md) - Frontend development patterns

---

**Last Updated:** 2026-02-22
**Maintained By:** StatefulScanner Backend Team
