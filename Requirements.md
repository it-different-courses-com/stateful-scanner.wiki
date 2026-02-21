# StatefulScanner Requirements

> Comprehensive guide to system prerequisites, dependencies, and technical requirements for developing and deploying StatefulScanner

---

## Table of Contents

- [System Requirements](#system-requirements)
  - [Hardware Requirements](#hardware-requirements)
  - [Operating System Support](#operating-system-support)
  - [Network Requirements](#network-requirements)
- [Software Dependencies](#software-dependencies)
  - [Core Dependencies](#core-dependencies)
  - [Development Tools](#development-tools)
  - [Optional Dependencies](#optional-dependencies)
- [Java Requirements](#java-requirements)
  - [Why Java 21?](#why-java-21)
  - [JVM Configuration](#jvm-configuration)
  - [Virtual Threads Requirements](#virtual-threads-requirements)
- [Database Requirements](#database-requirements)
  - [PostgreSQL Configuration](#postgresql-configuration)
  - [Database Sizing](#database-sizing)
- [Runtime Dependencies](#runtime-dependencies)
  - [Backend Dependencies (Maven)](#backend-dependencies-maven)
  - [Frontend Dependencies (npm)](#frontend-dependencies-npm)
- [Deployment Requirements](#deployment-requirements)
  - [Docker Deployment](#docker-deployment)
  - [Kubernetes Deployment](#kubernetes-deployment)
  - [Traditional Deployment](#traditional-deployment)
- [Performance Requirements](#performance-requirements)
- [Security Requirements](#security-requirements)
- [Compliance and Legal Requirements](#compliance-and-legal-requirements)

---

## System Requirements

### Hardware Requirements

#### Development Environment

| Component | Minimum | Recommended | Notes |
|-----------|---------|-------------|-------|
| **CPU** | 2 cores | 4+ cores | Virtual threads scale with platform thread count |
| **RAM** | 4 GB | 8-16 GB | 8 GB for backend+frontend+DB+IDE |
| **Disk Space** | 5 GB | 20+ GB | Includes build artifacts, dependencies, logs |
| **Storage Type** | HDD | SSD | Maven builds 2-3x faster on SSD |
| **Network** | 10 Mbps | 100+ Mbps | For downloading dependencies and testing scans |

#### Production Environment

| Component | Minimum | Recommended | High-Volume |
|-----------|---------|-------------|-------------|
| **CPU** | 2 cores | 4-8 cores | 16+ cores |
| **RAM** | 4 GB | 8-16 GB | 32+ GB |
| **Disk Space** | 10 GB | 50+ GB | 200+ GB |
| **Storage IOPS** | 100 | 1000+ | 5000+ (SSD) |
| **Network Bandwidth** | 100 Mbps | 1 Gbps | 10 Gbps |
| **PostgreSQL** | Same host | Dedicated server | Managed service (RDS) |

**Scaling Characteristics:**
- **CPU**: Scan throughput scales linearly with CPU cores up to ~16 cores
- **RAM**: Base application uses ~512 MB, add 1-2 GB per 10,000 concurrent virtual threads
- **Disk**: Database grows ~100 KB per 1,000 scan results (with headers, no bodies)
- **Network**: Outbound bandwidth limited by target servers, not application

### Operating System Support

| OS Family | Versions | Status | Notes |
|-----------|----------|--------|-------|
| **Linux** | Ubuntu 20.04+, Debian 11+, RHEL 8+, CentOS 8+, Fedora 35+ | ✅ Fully Supported | Primary production platform |
| **macOS** | macOS 11+ (Big Sur and later) | ✅ Fully Supported | Primary development platform |
| **Windows** | Windows 10+, Windows Server 2019+ | ✅ Supported | Requires WSL2 for Docker |

**Java 21 Platform Support:**
- **x86_64 (amd64)**: All platforms
- **ARM64 (aarch64)**: macOS (Apple Silicon), Linux (AWS Graviton)
- **Windows ARM**: Not recommended (limited ecosystem)

### Network Requirements

#### Outbound Access

| Destination | Port | Protocol | Purpose |
|-------------|------|----------|---------|
| Target web servers | 80, 443 | HTTP/HTTPS | Scan execution |
| Maven Central | 443 | HTTPS | Dependency download |
| Docker Hub | 443 | HTTPS | Container image pull |
| PostgreSQL | 5432 | TCP | Database connection |
| Proxy servers (if used) | 8080, 3128, 1080 | HTTP/SOCKS5 | Proxy rotation |

#### Inbound Access (Production)

| Service | Port | Protocol | Purpose |
|---------|------|----------|---------|
| Backend API | 8080 | HTTP | REST API + WebSocket |
| Frontend (Nginx) | 80, 443 | HTTP/HTTPS | Web UI |
| PostgreSQL | 5432 | TCP | Database admin (internal only) |
| Actuator endpoints | 8080 | HTTP | Health checks, metrics |

**Firewall Recommendations:**
- Block all inbound by default
- Allow only 80/443 for web UI
- Whitelist internal IPs for database access
- Use VPN or SSH tunnel for administrative access

---

## Software Dependencies

### Core Dependencies

#### Java Development Kit (JDK)

| Requirement | Details |
|-------------|---------|
| **Version** | Java 21 LTS (JDK 21.0.1 or higher) |
| **Distribution** | Eclipse Temurin (recommended), Oracle JDK, OpenJDK, Amazon Corretto |
| **Required Features** | Virtual Threads (Project Loom), SequencedCollection API, Pattern Matching for switch |
| **Download** | https://adoptium.net/temurin/releases/?version=21 |

**Why not Java 17?** Java 21 virtual threads are essential for high-concurrency scanning without complex async code.

#### Build Tool

| Tool | Version | Purpose |
|------|---------|---------|
| **Maven** | 3.9.0+ | Dependency management, build lifecycle, plugin execution |
| **Alternative** | Gradle 8.5+ | Supported but Maven is primary |

#### Database

| Database | Version | Features Used |
|----------|---------|---------------|
| **PostgreSQL** | 16.0+ | JSONB columns, GIN indexes, B-tree indexes, WAL replication |

**Why not MySQL/MariaDB?** PostgreSQL JSONB support is superior for storing scan configurations and headers with efficient indexing.

**Why not NoSQL?** Relational integrity (scans → results), ACID transactions for pause/resume, and complex JOIN queries for comparison.

### Development Tools

#### Integrated Development Environment (IDE)

| IDE | Version | Plugins/Extensions |
|-----|---------|-------------------|
| **IntelliJ IDEA** | 2023.3+ (Community or Ultimate) | Lombok, Spring Boot, JPA Buddy, Database Tools |
| **VS Code** | 1.85+ | Java Extension Pack, Spring Boot Extension Pack, Maven for Java |
| **Eclipse** | 2023-12+ | Spring Tools 4, Maven Integration (m2e) |

#### Code Quality Tools

| Tool | Version | Purpose |
|------|---------|---------|
| **Spotless** | 2.40+ | Code formatting (Google Java Format) |
| **Checkstyle** | 10.12+ | Static analysis, code style enforcement |
| **SpotBugs** | 4.8+ | Bug detection (FindBugs successor) |
| **SonarLint** | Latest | IDE-integrated code quality checks |

#### Version Control

| Tool | Version | Purpose |
|------|---------|---------|
| **Git** | 2.40+ | Source control |
| **GitHub CLI** | 2.40+ | CI/CD, issue management |

### Optional Dependencies

#### Containerization

| Tool | Version | Purpose |
|------|---------|---------|
| **Docker** | 24.0+ | Container runtime, local PostgreSQL |
| **Docker Compose** | 2.20+ | Multi-container orchestration |

#### Cloud Deployment

| Tool | Version | Purpose |
|------|---------|---------|
| **Kubernetes** | 1.28+ | Production orchestration |
| **kubectl** | Matches cluster version | Cluster management |
| **Helm** | 3.12+ | Package management for K8s |

#### Monitoring

| Tool | Version | Purpose |
|------|---------|---------|
| **Prometheus** | 2.45+ | Metrics collection (via Spring Actuator) |
| **Grafana** | 10.0+ | Metrics visualization |
| **Loki** | 2.9+ | Log aggregation |

---

## Java Requirements

### Why Java 21?

Java 21 is **mandatory** for StatefulScanner due to the following features:

| Feature | Why It Matters | Impact if Missing |
|---------|---------------|-------------------|
| **Virtual Threads (JEP 444)** | Enables 10,000+ concurrent HTTP requests with blocking-style code | Application cannot achieve target performance |
| **Structured Concurrency (Preview)** | Clean resource management for scan workers | Increased code complexity, potential resource leaks |
| **SequencedCollection API** | Cleaner wordlist processing | Minor convenience loss |
| **Pattern Matching for switch** | Cleaner state machine code | More verbose control flow |
| **Record Patterns** | Cleaner DTO destructuring | More verbose data extraction |

**Backward Compatibility:**
- **Java 17**: Will not work (virtual threads not available)
- **Java 21+**: Fully supported (Java 22, 23 will work but not tested)

### JVM Configuration

#### Development JVM Options

```bash
# JAVA_OPTS for development (application.yml or IDE run configuration)
-XX:+UseZGC                           # Low-latency garbage collector
-Xms512m                              # Initial heap size
-Xmx2g                                # Maximum heap size (2 GB)
-XX:+HeapDumpOnOutOfMemoryError       # Debug memory issues
-XX:HeapDumpPath=/tmp/heapdump.hprof  # Heap dump location
-Djava.net.preferIPv4Stack=true       # Force IPv4 (some networks)
```

#### Production JVM Options

```bash
# Production JVM tuning
-XX:+UseZGC                           # ZGC for low-latency
-Xms1g                                # Initial heap
-Xmx4g                                # Max heap (adjust based on RAM)
-XX:+AlwaysPreTouch                   # Pre-allocate heap at startup
-XX:MaxDirectMemorySize=512m          # Off-heap for NIO buffers
-XX:+UseStringDeduplication           # Save memory on duplicate strings
-XX:+ExitOnOutOfMemoryError           # Restart on OOM (orchestrator handles)
-Dspring.threads.virtual.enabled=true # Enable virtual threads in Spring
```

**Garbage Collector Selection:**
- **ZGC (Z Garbage Collector)**: Recommended for production (sub-10ms pause times)
- **G1GC**: Default, acceptable for development
- **SerialGC**: Not recommended (high pause times)

### Virtual Threads Requirements

#### Enabling Virtual Threads

**Spring Boot 3.2+ (application.yml):**
```yaml
spring:
  threads:
    virtual:
      enabled: true
```

**Manual Executor Creation:**
```java
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
```

#### Virtual Thread Limitations

| Limitation | Workaround |
|------------|-----------|
| No support for `synchronized` blocks (pins carrier thread) | Use `ReentrantLock` or `Semaphore` |
| JNI calls pin carrier threads | Minimize native calls in hot paths |
| File I/O on some platforms pins threads | Use NIO.2 AsynchronousFileChannel |

**StatefulScanner Compatibility:**
- ✅ All HTTP I/O uses virtual threads
- ✅ Database calls through HikariCP work correctly
- ✅ Rate limiting uses `Semaphore` (virtual-thread-safe)
- ✅ No `synchronized` in hot paths

---

## Database Requirements

### PostgreSQL Configuration

#### Minimum PostgreSQL Version

| Requirement | Details |
|-------------|---------|
| **Version** | PostgreSQL 16.0+ |
| **Required Extensions** | None (all features built-in) |
| **Optional Extensions** | pg_stat_statements (query performance analysis) |

#### Required PostgreSQL Features

| Feature | Used For | Benefit |
|---------|----------|---------|
| **JSONB Data Type** | Store scan configurations and headers | Schema flexibility, GIN indexing |
| **GIN Indexes** | Index JSONB columns for containment queries | Fast filtering on config properties |
| **Partial Indexes** | Index only healthy proxies, pending queue items | Smaller indexes, faster writes |
| **B-tree Indexes** | Standard indexing on URL, status_code, etc. | Fast equality and range queries |
| **Foreign Keys with CASCADE** | Delete scan → auto-delete results | Data integrity, cascade cleanup |
| **CHECK Constraints** | Validate status enums, port ranges | Data quality enforcement |

#### Database User Permissions

```sql
-- Minimum required permissions for application user
GRANT CONNECT ON DATABASE stateful_scanner TO scanner_user;
GRANT CREATE ON SCHEMA public TO scanner_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO scanner_user;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO scanner_user;
```

**Flyway Migrations:**
Flyway requires schema creation permissions on first run. After initial migration, permissions can be restricted to SELECT/INSERT/UPDATE/DELETE.

### Database Sizing

#### Storage Estimates

| Entity | Avg Size per Row | 1K Scans | 100K Scans |
|--------|-----------------|----------|------------|
| **scans** | 2 KB | 2 MB | 200 MB |
| **results** (no body) | 500 bytes | 500 MB | 50 GB |
| **results** (with body) | 5 KB | 5 GB | 500 GB |
| **scan_queue** | 300 bytes | Transient (cleared on completion) | |
| **proxies** | 500 bytes | 250 KB | 250 KB |
| **templates** | 1 KB | 100 KB | 10 MB |

**Assumptions:**
- 1,000 results per scan (10 KB wordlist)
- Headers stored (200 bytes per result)
- Body storage disabled (default)

#### Connection Pool Sizing

| Parameter | Development | Production (small) | Production (large) |
|-----------|-------------|-------------------|-------------------|
| `maximum-pool-size` | 10 | 20 | 50 |
| `minimum-idle` | 2 | 5 | 10 |
| `connection-timeout` | 5000 ms | 5000 ms | 10000 ms |
| `max-lifetime` | 600000 ms | 600000 ms | 1800000 ms |

**Formula:**
```
max_pool_size = (CPU cores × 2) + effective_disk_spindles
```
For SSD or cloud databases: `max_pool_size = CPU cores × 4`

#### PostgreSQL Configuration (postgresql.conf)

```ini
# Connection settings
max_connections = 100              # Adjust based on pool size × app instances
shared_buffers = 256MB             # 25% of RAM for small DBs
effective_cache_size = 1GB         # 50% of RAM for query planner

# Write performance
wal_buffers = 16MB
checkpoint_timeout = 10min
checkpoint_completion_target = 0.9

# Query performance
random_page_cost = 1.1             # SSD (default 4.0 for HDD)
effective_io_concurrency = 200     # SSD (default 1 for HDD)
work_mem = 16MB                    # Per-operation sort buffer
maintenance_work_mem = 256MB       # For VACUUM, CREATE INDEX

# Logging (development)
log_statement = 'all'              # Log all queries (disable in production)
log_duration = on
log_line_prefix = '%t [%p]: [%l-1] user=%u,db=%d '
```

---

## Runtime Dependencies

### Backend Dependencies (Maven)

#### Spring Boot Framework (pom.xml)

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.2</version>
</parent>
```

#### Core Dependencies

| Dependency | Version | Purpose |
|------------|---------|---------|
| `spring-boot-starter-web` | 3.2.2 | REST API, embedded Tomcat |
| `spring-boot-starter-data-jpa` | 3.2.2 | JPA repositories, Hibernate |
| `spring-boot-starter-websocket` | 3.2.2 | WebSocket/STOMP support |
| `spring-boot-starter-actuator` | 3.2.2 | Health checks, metrics |
| `spring-boot-starter-validation` | 3.2.2 | Bean validation (JSR-380) |
| `postgresql` | 42.7.1 | PostgreSQL JDBC driver |
| `flyway-core` | 10.6.0 | Database migrations |
| `lombok` | 1.18.30 | Boilerplate reduction |
| `jackson-databind` | 2.16.1 | JSON serialization |

#### HTTP Client Dependencies

| Dependency | Version | Purpose |
|------------|---------|---------|
| Java 21 `java.net.http.HttpClient` | Built-in | Modern HTTP client with virtual thread support |
| (Alternative) `httpclient5` | 5.3 | Apache HttpClient 5 (async) |

#### Concurrency and Rate Limiting

| Dependency | Version | Purpose |
|------------|---------|---------|
| `guava` | 33.0.0-jre | RateLimiter, Stopwatch, Immutable collections |
| (Alternative) `bucket4j-core` | 8.7.0 | Token bucket rate limiting |
| Java 21 `java.util.concurrent` | Built-in | Virtual threads, Semaphore, BlockingQueue |

#### Testing Dependencies

| Dependency | Version | Purpose |
|------------|---------|---------|
| `spring-boot-starter-test` | 3.2.2 | JUnit 5, Mockito, AssertJ |
| `testcontainers-postgresql` | 1.19.3 | Integration tests with real PostgreSQL |
| `rest-assured` | 5.4.0 | REST API testing |

### Frontend Dependencies (npm)

#### Core Framework

| Package | Version | Purpose |
|---------|---------|---------|
| `react` | ^18.2.0 | UI framework |
| `react-dom` | ^18.2.0 | React rendering |
| `typescript` | ^5.3.0 | Type safety |
| `vite` | ^5.0.0 | Build tool, dev server |

#### State Management

| Package | Version | Purpose |
|---------|---------|---------|
| `zustand` | ^4.4.0 | Lightweight state management |
| `@tanstack/react-query` | ^5.17.0 | Server state management |

#### UI Components

| Package | Version | Purpose |
|---------|---------|---------|
| `@shadcn/ui` | Latest | Component library (Radix UI + Tailwind) |
| `tailwindcss` | ^3.4.0 | Utility-first CSS |
| `lucide-react` | ^0.303.0 | Icon library |

#### WebSocket Client

| Package | Version | Purpose |
|---------|---------|---------|
| `sockjs-client` | ^1.6.1 | SockJS fallback for WebSocket |
| `@stomp/stompjs` | ^7.0.0 | STOMP protocol over WebSocket |

#### Routing and Forms

| Package | Version | Purpose |
|---------|---------|---------|
| `react-router-dom` | ^6.21.0 | Client-side routing |
| `react-hook-form` | ^7.49.0 | Form management |
| `zod` | ^3.22.4 | Schema validation |

---

## Deployment Requirements

### Docker Deployment

#### Docker Engine

| Requirement | Details |
|-------------|---------|
| **Docker Version** | 24.0+ |
| **Docker Compose** | 2.20+ (V2 syntax) |
| **Platform** | linux/amd64, linux/arm64 |

#### Container Resource Limits

```yaml
# docker-compose.yml resource constraints
services:
  backend:
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 2G
        reservations:
          cpus: '1.0'
          memory: 1G
```

#### Required Images

| Image | Tag | Size | Purpose |
|-------|-----|------|---------|
| `eclipse-temurin:21-jdk-alpine` | 21-jdk-alpine | ~200 MB | Build stage (Maven) |
| `eclipse-temurin:21-jre-alpine` | 21-jre-alpine | ~180 MB | Runtime stage (application) |
| `postgres:16-alpine` | 16-alpine | ~240 MB | Database |
| `nginx:alpine` | alpine | ~40 MB | Frontend server |

### Kubernetes Deployment

#### Cluster Requirements

| Component | Version | Purpose |
|-----------|---------|---------|
| **Kubernetes** | 1.28+ | Orchestration platform |
| **kubectl** | 1.28+ | CLI tool |
| **Helm** | 3.12+ | Package manager |

#### Resource Quotas

```yaml
# Namespace resource quota
apiVersion: v1
kind: ResourceQuota
metadata:
  name: statefulscanner-quota
spec:
  hard:
    requests.cpu: "8"
    requests.memory: 16Gi
    limits.cpu: "16"
    limits.memory: 32Gi
    persistentvolumeclaims: "3"
```

#### Persistent Volume Requirements

| Volume | Size | Access Mode | Storage Class |
|--------|------|-------------|---------------|
| PostgreSQL data | 50 GB | ReadWriteOnce | gp3 (AWS EBS) |
| Application logs | 10 GB | ReadWriteOnce | gp3 |

### Traditional Deployment

#### Linux Server Requirements

| Component | Requirement |
|-----------|-------------|
| **Systemd** | 245+ (for service management) |
| **Java Runtime** | JRE 21+ (can use JDK for development) |
| **PostgreSQL** | Installed or accessible via network |
| **Nginx** | 1.22+ (for serving React frontend) |
| **Process Manager** | systemd, supervisord, or PM2 |

#### Example Systemd Service

```ini
[Unit]
Description=StatefulScanner Backend
After=postgresql.service

[Service]
Type=simple
User=scanner
WorkingDirectory=/opt/statefulscanner
ExecStart=/usr/bin/java -jar statefulscanner.jar
Restart=on-failure
Environment="SPRING_PROFILES_ACTIVE=prod"
Environment="JAVA_OPTS=-Xmx2g -XX:+UseZGC"

[Install]
WantedBy=multi-user.target
```

---

## Performance Requirements

### Throughput Targets

| Metric | Development | Production | High-Volume |
|--------|-------------|-----------|-------------|
| **Requests per second** | 100 | 1,000 | 10,000+ |
| **Concurrent scans** | 1 | 10 | 100+ |
| **Concurrent virtual threads** | 100 | 1,000 | 10,000+ |
| **Database writes/sec** | 100 | 1,000 | 5,000+ (batched) |
| **WebSocket clients** | 1 | 50 | 500+ |

### Latency Targets

| Operation | P50 | P95 | P99 |
|-----------|-----|-----|-----|
| **API request** | <50 ms | <200 ms | <500 ms |
| **Database query** | <10 ms | <50 ms | <100 ms |
| **Scan start** | <500 ms | <2 sec | <5 sec |
| **Result retrieval (1K results)** | <100 ms | <500 ms | <1 sec |
| **Comparison (2 scans, 10K results each)** | <2 sec | <10 sec | <30 sec |

---

## Security Requirements

### Authentication and Authorization

| Feature | MVP (Phase 1) | Future (Phase 2+) |
|---------|---------------|-------------------|
| **Multi-user support** | ❌ Single-user mode | ✅ User accounts |
| **Authentication** | ❌ None | ✅ JWT or session-based |
| **Authorization** | ❌ Full access | ✅ Role-based (admin, analyst, viewer) |
| **API keys** | ❌ None | ✅ For CLI/API access |

### HTTPS Requirements

| Environment | Requirement | Notes |
|-------------|-------------|-------|
| **Development** | Optional | Use HTTP for simplicity |
| **Production** | **Mandatory** | Use Let's Encrypt, AWS ACM, or self-signed |

### Input Validation

| Input | Validation |
|-------|-----------|
| **Target URL** | SSRF protection: block internal IPs (10.x, 192.168.x, 127.x, 169.254.x) |
| **Wordlist size** | Max 100 MB upload, max 10M lines |
| **Rate limits** | Min 1 req/sec, max 10,000 req/sec |
| **Concurrency** | Min 1 worker, max 10,000 workers |

### Data Encryption

| Data Type | At Rest | In Transit |
|-----------|---------|----------|
| **Scan results** | Optional (DB encryption) | ✅ HTTPS |
| **Proxy credentials** | ✅ Encrypted in DB | ✅ HTTPS to proxy |
| **Configuration** | ❌ Plaintext | ✅ HTTPS |

---

## Compliance and Legal Requirements

### Ethical Use Requirements

**MANDATORY DISCLAIMER:**
StatefulScanner is intended **exclusively** for authorized security testing. Users must:

- ✅ Obtain written authorization before scanning any target
- ✅ Use only on systems they own or have explicit permission to test
- ✅ Comply with bug bounty program rules and scope
- ❌ **Never** use for unauthorized access or reconnaissance
- ❌ **Never** use against production systems without approval

**Legal Frameworks:**
- **USA**: Computer Fraud and Abuse Act (CFAA) - unauthorized access is a federal crime
- **EU**: Computer Misuse Act (UK), similar laws in EU member states
- **International**: Most countries criminalize unauthorized system access

### Open Source License

| Component | License | Notes |
|-----------|---------|-------|
| **StatefulScanner Backend** | Apache 2.0 or MIT | Permissive, commercial use allowed |
| **StatefulScanner Frontend** | Apache 2.0 or MIT | Same as backend |
| **Dependencies** | Various (compatible with Apache 2.0) | See `mvn dependency:tree` |

**Third-Party License Compatibility:**
- ✅ Apache 2.0, MIT, BSD licenses (permissive, compatible)
- ⚠️ LGPL (allowed, with dynamic linking)
- ❌ GPL (not used, incompatible with Apache 2.0)

### Data Privacy

| Concern | Mitigation |
|---------|-----------|
| **Scan targets** | Not logged to external services |
| **Discovered endpoints** | Stored locally, user-controlled |
| **Telemetry** | Optional opt-in only (disabled by default) |
| **GDPR compliance** | No PII collected |

---

## Validation Checklist

Before starting development, verify:

- [ ] Java 21 installed (`java --version` shows 21.x.x)
- [ ] Maven 3.9+ installed (`mvn --version`)
- [ ] PostgreSQL 16+ running and accessible
- [ ] Docker installed (if using containers)
- [ ] Network access to Maven Central, Docker Hub
- [ ] 8 GB+ RAM available
- [ ] 10 GB+ free disk space

Before deploying to production:

- [ ] HTTPS configured with valid certificate
- [ ] Database backups scheduled
- [ ] Resource limits configured (CPU, memory, disk)
- [ ] Health check endpoints tested
- [ ] Monitoring and alerting configured
- [ ] Legal disclaimer displayed to users
- [ ] Database connection pool sized appropriately
- [ ] JVM tuning applied (GC, heap size)

---

## Related Pages

- [Getting Started](Getting-Started.md) - Installation and first scan
- [Architecture](Architecture.md) - System design and technical decisions
- [Backend Guide](Backend-Guide.md) - Backend development patterns
- [Deployment Guide](Milestone-5-Deployment.md) - Production deployment

---

**Last Updated:** 2026-02-22
**Maintained By:** StatefulScanner Core Team
