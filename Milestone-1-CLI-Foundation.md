# Milestone 1: CLI Foundation

> Weeks 1-3 | 120 hours estimated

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

This milestone establishes the foundation of StatefulScanner by building a high-performance CLI scanner using Java 21 virtual threads. You will implement core scanning functionality including concurrent HTTP requests, wordlist processing, rate limiting, and result export capabilities. This phase validates the core value proposition and achieves competitive parity with existing tools like GoBuster.

### What You Will Build

By the end of this milestone you will have:
- Functional CLI scanner achieving 1,000+ requests/second
- Virtual thread-based executor for massive concurrency
- Wordlist streaming parser handling 1M+ entries efficiently
- Rate limiting and error handling with configurable retry logic
- Multi-format result export (JSON/CSV/TXT)

### Checkpoint

At the end of this milestone, demonstrate: A complete 10,000 URL scan finishing in under 2 minutes against a local target, exporting results in multiple formats with zero data loss.

---

## Learning Objectives

After completing this milestone, you will be able to:

- [ ] Configure and utilize Java 21 virtual threads for high-performance concurrent operations
- [ ] Implement efficient HTTP client patterns using Java 21 HttpClient API
- [ ] Build streaming parsers for large file processing with minimal memory footprint
- [ ] Design rate limiting systems using Guava RateLimiter or Bucket4j
- [ ] Implement robust error handling and retry mechanisms for network operations
- [ ] Create CLI frameworks with argument parsing and user feedback

---

## Prerequisites

Before starting this milestone, ensure:

- [ ] Java 21 JDK installed and configured
- [ ] Maven or Gradle build tool set up
- [ ] Git repository initialized with CI/CD pipeline
- [ ] Development environment ready (IDE with Java 21 support)
- [ ] Basic understanding of HTTP protocol and status codes

---

## Tasks

### Backend Tasks

#### 1.1: Project Infrastructure Setup

**Estimated time:** 8 hours

**Steps:**
1. Create GitHub repository with appropriate structure
2. Set up CI/CD pipeline (GitHub Actions) for automated builds
3. Configure Maven/Gradle with Java 21 toolchain
4. Create basic project structure (packages for engine, cli, util, export)
5. Add essential dependencies (Guava, JUnit 5, Mockito)

**Files to create/modify:**
- `pom.xml` or `build.gradle`
- `.github/workflows/ci.yml`
- `src/main/java/scanner/engine/`
- `src/main/java/scanner/cli/`
- `src/main/java/scanner/export/`
- `src/test/java/scanner/`

**Reference:** [[Backend Guide]] - Project Structure

---

#### 1.2: Virtual Thread Executor Configuration

**Estimated time:** 16 hours

**Steps:**
1. Create VirtualThreadExecutor using Executors.newVirtualThreadPerTaskExecutor()
2. Implement task submission and lifecycle management
3. Configure thread pinning prevention (avoid synchronized blocks)
4. Add graceful shutdown handling
5. Write comprehensive unit tests for executor behavior

**Files to create/modify:**
- `src/main/java/scanner/engine/VirtualThreadExecutor.java`
- `src/test/java/scanner/engine/VirtualThreadExecutorTest.java`

**Reference:** [[Backend Guide]] - Virtual Threads Configuration

---

#### 1.3: Java 21 HttpClient Implementation

**Estimated time:** 16 hours

**Steps:**
1. Create HttpClient with custom configuration (timeouts, redirects)
2. Implement asynchronous request methods using CompletableFuture
3. Add response handling and status code extraction
4. Implement connection pooling and keep-alive configuration
5. Write integration tests with mock HTTP server

**Files to create/modify:**
- `src/main/java/scanner/engine/HttpScanner.java`
- `src/main/java/scanner/engine/ScanResponse.java`
- `src/test/java/scanner/engine/HttpScannerTest.java`

**Reference:** [[Backend Guide]] - HTTP Client Patterns

---

#### 1.4: Wordlist Streaming Parser

**Estimated time:** 12 hours

**Steps:**
1. Implement BufferedReader-based streaming parser
2. Add line validation and sanitization
3. Handle different line endings (Unix/Windows)
4. Implement memory-efficient processing for large files
5. Create unit tests with various wordlist formats

**Files to create/modify:**
- `src/main/java/scanner/engine/WordlistParser.java`
- `src/test/java/scanner/engine/WordlistParserTest.java`
- `src/test/resources/test-wordlist.txt`

**Reference:** [[Backend Guide]] - File Processing

---

#### 1.5: URL Generation and Queue Management

**Estimated time:** 12 hours

**Steps:**
1. Create URL template substitution logic
2. Implement BlockingQueue for URL distribution
3. Add URL validation and normalization
4. Handle query parameters and fragments
5. Write tests for various URL patterns

**Files to create/modify:**
- `src/main/java/scanner/engine/UrlGenerator.java`
- `src/main/java/scanner/engine/ScanQueue.java`
- `src/test/java/scanner/engine/UrlGeneratorTest.java`

**Reference:** [[Backend Guide]] - URL Processing

---

#### 1.6: Rate Limiting Implementation

**Estimated time:** 12 hours

**Steps:**
1. Integrate Guava RateLimiter or Bucket4j
2. Configure requests per second limits
3. Implement adaptive rate limiting based on errors
4. Add burst capacity handling
5. Create performance tests validating rate limits

**Files to create/modify:**
- `src/main/java/scanner/engine/RateLimiter.java`
- `src/test/java/scanner/engine/RateLimiterTest.java`

**Reference:** [[Backend Guide]] - Rate Limiting Strategies

---

#### 1.7: Error Handling and Retry Logic

**Estimated time:** 12 hours

**Steps:**
1. Implement retry mechanism with configurable attempts
2. Add exponential backoff for transient errors
3. Handle network timeouts and connection errors
4. Create error categorization (retry vs. skip)
5. Write tests for various error scenarios

**Files to create/modify:**
- `src/main/java/scanner/engine/RetryHandler.java`
- `src/main/java/scanner/engine/ScanException.java`
- `src/test/java/scanner/engine/RetryHandlerTest.java`

**Reference:** [[Backend Guide]] - Error Handling Patterns

---

#### 1.8: CLI Argument Parsing Framework

**Estimated time:** 12 hours

**Steps:**
1. Implement argument parser (using picocli or custom)
2. Define command-line options (target URL, wordlist, rate limit, etc.)
3. Add input validation and help documentation
4. Implement progress indicators and live statistics
5. Create integration tests for CLI flows

**Files to create/modify:**
- `src/main/java/scanner/cli/ScannerCLI.java`
- `src/main/java/scanner/cli/CliOptions.java`
- `src/test/java/scanner/cli/ScannerCLITest.java`

**Reference:** [[Backend Guide]] - CLI Design

---

#### 1.9: Result Filtering and Export

**Estimated time:** 16 hours

**Steps:**
1. Implement filtering by status codes (200, 301, 403, etc.)
2. Add filtering by response size ranges
3. Create exporters for JSON, CSV, and TXT formats
4. Implement streaming export for large result sets
5. Write tests validating export formats

**Files to create/modify:**
- `src/main/java/scanner/export/ResultFilter.java`
- `src/main/java/scanner/export/JsonExporter.java`
- `src/main/java/scanner/export/CsvExporter.java`
- `src/main/java/scanner/export/TxtExporter.java`
- `src/test/java/scanner/export/ExporterTest.java`

**Reference:** [[Backend Guide]] - Export Strategies

---

#### 1.10: Performance Benchmarking Suite

**Estimated time:** 12 hours

**Steps:**
1. Create benchmark harness using JMH
2. Implement scenarios for different concurrency levels
3. Add memory profiling and leak detection
4. Create automated performance regression tests
5. Document baseline performance metrics

**Files to create/modify:**
- `src/test/java/scanner/benchmark/ScannerBenchmark.java`
- `docs/performance-baseline.md`

**Reference:** [[Backend Guide]] - Performance Testing

---

#### 1.11: Integration Testing

**Estimated time:** 12 hours

**Steps:**
1. Set up embedded HTTP server for testing
2. Create end-to-end test scenarios
3. Validate complete scan workflows
4. Test error recovery and edge cases
5. Integrate with CI/CD pipeline

**Files to create/modify:**
- `src/test/java/scanner/integration/ScannerIntegrationTest.java`

**Reference:** [[Backend Guide]] - Integration Testing Strategy

---

### Frontend Tasks

No frontend tasks in this milestone. Focus is entirely on CLI foundation.

---

## Success Criteria

All of the following must be true to consider this milestone complete:

### Backend
- [ ] 10,000 URL scan completes in <2 minutes against local target
- [ ] Achieves 1,000+ requests/second throughput
- [ ] Handles network errors gracefully with configurable retries
- [ ] Memory usage stays <200MB for 1M wordlist
- [ ] Exports results in JSON, CSV, and TXT without data loss
- [ ] All unit tests pass with ≥80% code coverage
- [ ] Integration tests validate end-to-end workflows

### Performance
- [ ] Matches GoBuster performance within ±10%
- [ ] Virtual threads demonstrate scalability to 1,000+ concurrent requests
- [ ] Rate limiting enforces specified limits accurately

### Code Quality
- [ ] Code committed to Git with meaningful messages
- [ ] No TODO comments remaining in production code
- [ ] All code reviewed and approved
- [ ] CI/CD builds passing consistently

---

## Testing Checklist

### Backend Tests (JUnit 5)

| Test | Component | Expected | Pass |
|------|-----------|----------|------|
| Virtual thread creation | VirtualThreadExecutor | 1000+ threads created | [ ] |
| HTTP request success | HttpScanner | 200 OK responses | [ ] |
| HTTP timeout handling | HttpScanner | Timeout exception thrown | [ ] |
| Wordlist streaming | WordlistParser | 1M entries processed | [ ] |
| Rate limit enforcement | RateLimiter | Max 100 req/sec enforced | [ ] |
| Retry on network error | RetryHandler | 3 retries attempted | [ ] |
| JSON export validation | JsonExporter | Valid JSON output | [ ] |
| CSV export validation | CsvExporter | Valid CSV format | [ ] |

### Integration Tests (Manual)

| Test | Steps | Expected | Pass |
|------|-------|----------|------|
| Complete scan | Run scanner with 1000-word list | All URLs scanned | [ ] |
| Error recovery | Disconnect network mid-scan | Graceful error handling | [ ] |
| Export formats | Export to JSON/CSV/TXT | All formats valid | [ ] |
| Rate limiting | Set to 50 req/sec, monitor | Limit enforced | [ ] |

---

## Common Issues

### Virtual Thread Pinning

**Problem:** Virtual threads pinned to carrier threads due to synchronized blocks, reducing concurrency.
**Solution:** Replace synchronized blocks with ReentrantLock. Avoid blocking operations inside synchronized blocks. Use virtual thread-friendly libraries.

### Out of Memory Errors

**Problem:** Loading entire wordlist into memory causes heap exhaustion.
**Solution:** Use streaming parser (BufferedReader) instead of Files.readAllLines(). Process lines one at a time. Configure appropriate heap size (-Xmx).

### HTTP Connection Pool Exhaustion

**Problem:** Too many concurrent connections exceed server/client limits.
**Solution:** Configure HttpClient connection pool size. Implement connection limits. Add connection timeout handling.

### Rate Limiter Not Effective

**Problem:** Rate limiting doesn't prevent overwhelming target servers.
**Solution:** Ensure rate limiter applied before each request. Verify RateLimiter.acquire() called synchronously. Test with monitoring tools.

---

## Resources

### Documentation
- [[Backend Guide]] - Virtual Threads, HTTP Client, Performance
- [[API Reference]] - Core Scanner API
- [[Performance Guide]] - Benchmarking and Optimization

### External References
- [Java 21 Virtual Threads Documentation](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)
- [Java HttpClient API Guide](https://docs.oracle.com/en/java/javase/21/docs/api/java.net.http/java/net/http/HttpClient.html)
- [Guava RateLimiter Guide](https://github.com/google/guava/wiki/RateLimiterExplained)
- [JMH Benchmarking Tutorial](https://github.com/openjdk/jmh)

---

## Related Issues

| Issue | Title | Status |
|-------|-------|--------|
| See [[MILESTONE-01-cli-foundation]] | CLI Foundation Tracking Issue | In Progress |

---

## Completion

When all success criteria are met:

1. [ ] All backend tests passing (≥80% coverage)
2. [ ] Performance benchmarks meeting targets
3. [ ] Code committed with meaningful messages
4. [ ] GitHub milestone issue updated/closed
5. [ ] Ready for Phase 2 (Stateful Architecture)

**Next:** [[Milestone 2: Stateful Architecture]]

---

**Related Pages:** [[Learning Plan]] | [[Home]]
**Last Updated:** 2026-02-21T21:19:27Z
