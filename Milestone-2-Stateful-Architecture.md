# Milestone 2: Stateful Architecture

> Weeks 4-6 | 120 hours estimated

---

## Table of Contents

- [Overview](#overview)
- [Learning Objectives](#learning-objectives)
- [Prerequisites](#prerequisites)
- [Tasks](#tasks)
  - [Backend Tasks](#backend-tasks)
  - [Frontend Tasks](#frontend-tasks)
- [Success Criteria](#success-criteria)
- [Testing Checklist](#testing-checklist)
- [Common Issues](#common-issues)
- [Resources](#resources)
- [Related Issues](#related-issues)

---

## Overview

This milestone transforms StatefulScanner from a stateless CLI tool into a persistent, resumable scanning platform. You will implement PostgreSQL-backed state management, scan lifecycle orchestration, and checkpoint-based resume capabilities. This phase establishes the core differentiation from competitors by enabling interrupted scan recovery and historical comparison foundations.

### What You Will Build

By the end of this milestone you will have:
- PostgreSQL schema optimized for scan state and results storage
- Scan lifecycle state machine (pending → running → completed)
- Checkpoint system saving progress every 1,000 requests
- Resume logic recovering interrupted scans with 95%+ success rate
- Batch insert optimization achieving 1,000 inserts/second

### Checkpoint

At the end of this milestone, demonstrate: Pause a 50,000 URL scan at 30%, resume from checkpoint, and complete with zero data loss and 95%+ resume success rate.

---

## Learning Objectives

After completing this milestone, you will be able to:

- [ ] Design normalized database schemas for scan state and result persistence
- [ ] Implement JPA entities and repositories with Spring Data
- [ ] Manage database migrations using Flyway for versioned schema evolution
- [ ] Build state machines for complex workflow orchestration
- [ ] Optimize batch database operations for high-throughput writes
- [ ] Implement transactional consistency with @Transactional annotations
- [ ] Create checkpoint systems for fault-tolerant processing

---

## Prerequisites

Before starting this milestone, ensure:

- [ ] Milestone 1 completed with all success criteria met
- [ ] PostgreSQL 16+ installed and running locally
- [ ] CLI scanner achieving 1,000 req/sec baseline
- [ ] All Phase 1 tests passing
- [ ] Understanding of ACID properties and transaction isolation

---

## Tasks

### Backend Tasks

#### 2.1: PostgreSQL Schema Design

**Estimated time:** 16 hours

**Steps:**
1. Design normalized schema for scans, results, scan_queue, proxies, templates tables
2. Define indexes for query optimization (scan_id, status, created_at)
3. Add constraints for referential integrity and data validation
4. Create database initialization scripts
5. Document schema with ER diagrams

**Files to create/modify:**
- `src/main/resources/db/migration/V1__initial_schema.sql`
- `src/main/resources/db/migration/V2__indexes.sql`
- `docs/database-schema.md`

**Reference:** [[Backend Guide]] - Database Design

---

#### 2.2: Spring Data JPA Entities

**Estimated time:** 12 hours

**Steps:**
1. Create JPA entities for Scan, ScanResult, ScanQueue, Proxy, Template
2. Define relationships (@OneToMany, @ManyToOne, @ManyToMany)
3. Add audit fields (createdAt, updatedAt) with @CreatedDate/@LastModifiedDate
4. Configure entity lifecycle callbacks
5. Write tests for entity persistence

**Files to create/modify:**
- `src/main/java/scanner/entity/Scan.java`
- `src/main/java/scanner/entity/ScanResult.java`
- `src/main/java/scanner/entity/ScanQueue.java`
- `src/main/java/scanner/entity/Proxy.java`
- `src/main/java/scanner/entity/Template.java`
- `src/test/java/scanner/entity/EntityTest.java`

**Reference:** [[Backend Guide]] - JPA Entity Mapping

---

#### 2.3: Spring Data Repositories

**Estimated time:** 12 hours

**Steps:**
1. Create repository interfaces extending JpaRepository
2. Add custom query methods using method naming convention
3. Implement @Query annotations for complex queries
4. Add pagination support using Pageable
5. Write repository integration tests with Testcontainers

**Files to create/modify:**
- `src/main/java/scanner/repository/ScanRepository.java`
- `src/main/java/scanner/repository/ScanResultRepository.java`
- `src/main/java/scanner/repository/ScanQueueRepository.java`
- `src/test/java/scanner/repository/RepositoryIntegrationTest.java`

**Reference:** [[Backend Guide]] - Spring Data JPA

---

#### 2.4: Flyway Migration Setup

**Estimated time:** 8 hours

**Steps:**
1. Configure Flyway in application.properties
2. Create baseline migration scripts
3. Add versioning strategy documentation
4. Test migration rollback scenarios
5. Integrate with CI/CD for automated migrations

**Files to create/modify:**
- `src/main/resources/application.properties`
- `src/main/resources/db/migration/`
- `docs/migration-guide.md`

**Reference:** [[Backend Guide]] - Database Migrations

---

#### 2.5: Batch Insert Optimization

**Estimated time:** 16 hours

**Steps:**
1. Configure Hibernate batch size (hibernate.jdbc.batch_size=50)
2. Implement batch repository methods using saveAll()
3. Add flush and clear logic to prevent memory buildup
4. Optimize transaction boundaries for batch operations
5. Benchmark insert performance (target: 1,000/sec)

**Files to create/modify:**
- `src/main/java/scanner/service/BatchInsertService.java`
- `src/test/java/scanner/service/BatchInsertPerformanceTest.java`

**Reference:** [[Backend Guide]] - Batch Processing

---

#### 2.6: Scan State Machine Implementation

**Estimated time:** 20 hours

**Steps:**
1. Define scan states (PENDING, RUNNING, PAUSED, COMPLETED, FAILED)
2. Implement state transition validation logic
3. Create ScanService orchestrating state changes
4. Add event listeners for state transitions
5. Write comprehensive state machine tests

**Files to create/modify:**
- `src/main/java/scanner/service/ScanService.java`
- `src/main/java/scanner/model/ScanState.java`
- `src/main/java/scanner/service/ScanStateMachine.java`
- `src/test/java/scanner/service/ScanServiceTest.java`

**Reference:** [[Backend Guide]] - State Machine Patterns

---

#### 2.7: Transaction Management

**Estimated time:** 12 hours

**Steps:**
1. Configure @Transactional at service layer
2. Define transaction propagation and isolation levels
3. Implement rollback rules for exception handling
4. Add transaction logging and monitoring
5. Test transactional consistency under failure

**Files to create/modify:**
- `src/main/java/scanner/config/TransactionConfig.java`
- `src/test/java/scanner/service/TransactionTest.java`

**Reference:** [[Backend Guide]] - Transaction Management

---

#### 2.8: Checkpoint Logic Implementation

**Estimated time:** 20 hours

**Steps:**
1. Implement checkpoint triggers (every 1,000 requests or 30 seconds)
2. Create checkpoint snapshot persistence
3. Add checkpoint validation on scan resume
4. Implement checkpoint cleanup policies
5. Write tests for checkpoint reliability

**Files to create/modify:**
- `src/main/java/scanner/service/CheckpointService.java`
- `src/main/java/scanner/model/Checkpoint.java`
- `src/test/java/scanner/service/CheckpointServiceTest.java`

**Reference:** [[Backend Guide]] - Fault Tolerance

---

#### 2.9: Scan Resume Logic

**Estimated time:** 20 hours

**Steps:**
1. Implement scan_queue recovery on resume
2. Add deduplication for already-scanned URLs
3. Create resume validation and integrity checks
4. Handle edge cases (concurrent resumes, corrupted checkpoints)
5. Write integration tests for resume scenarios

**Files to create/modify:**
- `src/main/java/scanner/service/ResumeService.java`
- `src/test/java/scanner/service/ResumeIntegrationTest.java`

**Reference:** [[Backend Guide]] - Resume Strategies

---

#### 2.10: Query Optimization

**Estimated time:** 12 hours

**Steps:**
1. Analyze slow queries using EXPLAIN ANALYZE
2. Add database indexes for frequent queries
3. Optimize pagination queries
4. Implement query result caching where appropriate
5. Document query performance baselines

**Files to create/modify:**
- `src/main/resources/db/migration/V3__performance_indexes.sql`
- `docs/query-optimization.md`

**Reference:** [[Backend Guide]] - Database Performance

---

#### 2.11: Integration Testing with Testcontainers

**Estimated time:** 16 hours

**Steps:**
1. Set up Testcontainers for PostgreSQL
2. Create end-to-end test scenarios for scan lifecycle
3. Test pause/resume workflows
4. Validate data integrity under various failure modes
5. Integrate with CI/CD pipeline

**Files to create/modify:**
- `src/test/java/scanner/integration/StatefulScanIntegrationTest.java`
- `src/test/java/scanner/integration/ResumeIntegrationTest.java`

**Reference:** [[Backend Guide]] - Integration Testing

---

### Frontend Tasks

No frontend tasks in this milestone. Focus is on backend persistence layer.

---

## Success Criteria

All of the following must be true to consider this milestone complete:

### Backend
- [ ] Pause and resume scan with zero data loss
- [ ] 95%+ resume success rate across 20 test scenarios
- [ ] Store 100,000 results in <100 seconds
- [ ] Query 50,000 results with filters in <1 second
- [ ] Database schema normalized to 3NF
- [ ] All migrations reversible and tested
- [ ] Transaction integrity maintained under concurrent operations

### Performance
- [ ] Batch insert achieves 1,000 inserts/second
- [ ] Checkpoint creation overhead <50ms
- [ ] Database queries use appropriate indexes (verified with EXPLAIN)

### Data Integrity
- [ ] No duplicate results after resume
- [ ] Scan state transitions follow state machine rules
- [ ] Referential integrity maintained across all tables

### Code Quality
- [ ] All unit tests passing with ≥80% coverage
- [ ] Integration tests validate complete workflows
- [ ] No TODO comments in production code
- [ ] Code reviewed and approved

---

## Testing Checklist

### Backend Tests (JUnit 5 + Testcontainers)

| Test | Component | Expected | Pass |
|------|-----------|----------|------|
| Schema migration | Flyway | All migrations applied | [ ] |
| Entity persistence | JPA | Scan entity saved/loaded | [ ] |
| Batch insert | BatchInsertService | 1000 results/sec | [ ] |
| State transition | ScanStateMachine | PENDING → RUNNING → COMPLETED | [ ] |
| Invalid state change | ScanStateMachine | Exception thrown | [ ] |
| Checkpoint creation | CheckpointService | Checkpoint saved every 1000 reqs | [ ] |
| Resume from checkpoint | ResumeService | Scan continues from 30% | [ ] |
| Query performance | ScanResultRepository | <1s for 50k results | [ ] |
| Transaction rollback | ScanService | Rollback on exception | [ ] |

### Integration Tests (Testcontainers)

| Test | Steps | Expected | Pass |
|------|-------|----------|------|
| Complete scan lifecycle | Start → pause → resume → complete | Zero data loss | [ ] |
| Concurrent scan resumes | Resume same scan twice | Second blocked | [ ] |
| Database failure recovery | Kill DB mid-scan, restart | Graceful reconnect | [ ] |
| Checkpoint corruption | Delete checkpoint, attempt resume | Validation error | [ ] |

---

## Common Issues

### HikariCP Connection Pool Exhaustion

**Problem:** Database connections exhausted under high concurrency, causing timeouts.
**Solution:** Configure HikariCP pool size (maximumPoolSize=20). Monitor connection usage. Ensure connections released in finally blocks. Use @Transactional properly.

### Hibernate N+1 Query Problem

**Problem:** Loading scan with results triggers N+1 queries, degrading performance.
**Solution:** Use @EntityGraph or JOIN FETCH in queries. Configure lazy loading appropriately. Analyze queries with Hibernate statistics.

### Checkpoint Overhead

**Problem:** Frequent checkpoints slow down scanning significantly.
**Solution:** Adjust checkpoint frequency (1,000 requests or 30 seconds). Use asynchronous checkpoint writes. Optimize checkpoint data size.

### Resume Deduplication Fails

**Problem:** Resumed scans re-scan already-completed URLs.
**Solution:** Verify scan_queue cleanup on checkpoint. Add unique constraints on (scan_id, url). Test edge cases thoroughly.

---

## Resources

### Documentation
- [[Backend Guide]] - Database Design, JPA, Transactions
- [[API Reference]] - Scan Lifecycle API
- [[Performance Guide]] - Database Optimization

### External References
- [Spring Data JPA Documentation](https://spring.io/projects/spring-data-jpa)
- [Flyway Migration Guide](https://flywaydb.org/documentation/)
- [Testcontainers PostgreSQL Module](https://www.testcontainers.org/modules/databases/postgres/)
- [HikariCP Configuration](https://github.com/brettwooldridge/HikariCP#configuration-knobs-baby)
- [Hibernate Batch Processing](https://docs.jboss.org/hibernate/orm/6.0/userguide/html_single/Hibernate_User_Guide.html#batch)

---

## Related Issues

| Issue | Title | Status |
|-------|-------|--------|
| See [[MILESTONE-02-stateful-architecture]] | Stateful Architecture Tracking Issue | In Progress |

---

## Completion

When all success criteria are met:

1. [ ] All backend tests passing (≥80% coverage)
2. [ ] Integration tests validating pause/resume workflows
3. [ ] Database performance benchmarks meeting targets
4. [ ] Code committed with meaningful messages
5. [ ] GitHub milestone issue updated/closed
6. [ ] Ready for Phase 3 (Web UI)

**Next:** [[Milestone 3: Web UI]]

---

**Related Pages:** [[Learning Plan]] | [[Home]]
**Last Updated:** 2026-02-21T21:19:27Z
