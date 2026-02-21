# Milestone 4: Advanced Features

> Weeks 11-14 | 160 hours estimated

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

This milestone elevates StatefulScanner from a functional tool to a production-ready platform with advanced capabilities. You will implement proxy rotation for WAF bypass, scan templates for reusability, enhanced filtering with regex support, and comprehensive documentation. This phase establishes the "killer features" that differentiate StatefulScanner from competitors and enables red team use cases.

### What You Will Build

By the end of this milestone you will have:
- Proxy rotation engine supporting HTTP/HTTPS/SOCKS5 with health checking
- Scan template CRUD system with pre-built templates (WordPress, APIs, Cloud Storage)
- Enhanced filtering with regex support for URLs and response bodies
- Comprehensive user documentation with screenshots, examples, and video tutorials
- Production-ready error handling and retry logic with exponential backoff

### Checkpoint

At the end of this milestone, demonstrate: Successfully bypass a WAF using proxy rotation with 90%+ success rate, create and reuse scan templates across multiple targets, perform historical comparison showing 30% more findings, and complete first scan in under 2 minutes following documentation.

---

## Learning Objectives

After completing this milestone, you will be able to:

- [ ] Implement proxy rotation strategies for distributed scanning
- [ ] Design health checking systems for unreliable network resources
- [ ] Build template systems enabling configuration reuse and sharing
- [ ] Implement advanced regex filtering for complex pattern matching
- [ ] Design retry mechanisms with exponential backoff and circuit breakers
- [ ] Create comprehensive technical documentation with visual aids
- [ ] Optimize user onboarding experiences for developer tools

---

## Prerequisites

Before starting this milestone, ensure:

- [ ] Milestone 3 completed with all success criteria met
- [ ] Backend and frontend running with all features operational
- [ ] Database schema stable with all migrations applied
- [ ] Web UI fully functional with real-time updates
- [ ] All previous tests passing

---

## Tasks

### Backend Tasks

#### 4.1: Proxy Loader Implementation

**Estimated time:** 16 hours

**Steps:**
1. Create proxy configuration parser (HTTP/HTTPS/SOCKS5 formats)
2. Implement proxy file loader with validation
3. Add proxy entity and repository for persistence
4. Create proxy selection strategies (random, round-robin, least-used)
5. Write tests for various proxy formats and selection algorithms

**Files to create/modify:**
- `src/main/java/scanner/proxy/ProxyLoader.java`
- `src/main/java/scanner/proxy/ProxyConfig.java`
- `src/main/java/scanner/entity/Proxy.java`
- `src/main/java/scanner/repository/ProxyRepository.java`
- `src/test/java/scanner/proxy/ProxyLoaderTest.java`

**Reference:** [[Backend Guide]] - Proxy Configuration

---

#### 4.2: Proxy Health Checking

**Estimated time:** 20 hours

**Steps:**
1. Implement health check service with configurable endpoints
2. Add periodic health checking with scheduled tasks
3. Create dead proxy detection and automatic removal
4. Implement proxy resurrection (re-check after cooldown)
5. Write integration tests for health checking lifecycle

**Files to create/modify:**
- `src/main/java/scanner/proxy/ProxyHealthChecker.java`
- `src/main/java/scanner/proxy/HealthCheckConfig.java`
- `src/test/java/scanner/proxy/ProxyHealthCheckerTest.java`

**Reference:** [[Backend Guide]] - Health Checking Patterns

---

#### 4.3: Rotation Strategies

**Estimated time:** 20 hours

**Steps:**
1. Implement per-request rotation strategy
2. Add per-error rotation (switch on failures)
3. Create time-based rotation (switch every N seconds)
4. Implement fallback to direct connection on proxy exhaustion
5. Write comprehensive tests for all rotation scenarios

**Files to create/modify:**
- `src/main/java/scanner/proxy/RotationStrategy.java`
- `src/main/java/scanner/proxy/PerRequestRotation.java`
- `src/main/java/scanner/proxy/PerErrorRotation.java`
- `src/main/java/scanner/proxy/TimeBasedRotation.java`
- `src/test/java/scanner/proxy/RotationStrategyTest.java`

**Reference:** [[Backend Guide]] - Rotation Strategies

---

#### 4.4: Template CRUD Operations

**Estimated time:** 16 hours

**Steps:**
1. Create Template entity with JSONB configuration field
2. Implement TemplateService with CRUD operations
3. Add template validation and schema enforcement
4. Create template import/export functionality
5. Write tests for template operations and validation

**Files to create/modify:**
- `src/main/java/scanner/entity/Template.java`
- `src/main/java/scanner/service/TemplateService.java`
- `src/main/java/scanner/dto/request/CreateTemplateRequest.java`
- `src/main/java/scanner/dto/response/TemplateResponse.java`
- `src/test/java/scanner/service/TemplateServiceTest.java`

**Reference:** [[Backend Guide]] - Template System

---

#### 4.5: Pre-built Templates

**Estimated time:** 12 hours

**Steps:**
1. Create WordPress scanning template (wp-admin, wp-content, plugins)
2. Add REST API discovery template (common API paths)
3. Create cloud storage template (S3, Azure Blob, GCS buckets)
4. Add generic web application template
5. Document template structure and customization

**Files to create/modify:**
- `src/main/resources/templates/wordpress.json`
- `src/main/resources/templates/api-discovery.json`
- `src/main/resources/templates/cloud-storage.json`
- `docs/templates-guide.md`

**Reference:** [[Backend Guide]] - Template Examples

---

#### 4.6: Regex Filtering

**Estimated time:** 16 hours

**Steps:**
1. Implement regex filtering for URL patterns
2. Add regex filtering for response body content
3. Create regex compilation caching for performance
4. Add validation for user-provided regex patterns
5. Write tests for various regex scenarios and edge cases

**Files to create/modify:**
- `src/main/java/scanner/filter/RegexFilter.java`
- `src/main/java/scanner/filter/RegexValidator.java`
- `src/test/java/scanner/filter/RegexFilterTest.java`

**Reference:** [[Backend Guide]] - Advanced Filtering

---

#### 4.7: Enhanced Retry Logic

**Estimated time:** 16 hours

**Steps:**
1. Implement exponential backoff algorithm
2. Add jitter to prevent thundering herd
3. Create circuit breaker for failing targets
4. Implement retry budget limiting
5. Write tests for retry behavior under various failure modes

**Files to create/modify:**
- `src/main/java/scanner/engine/ExponentialBackoff.java`
- `src/main/java/scanner/engine/CircuitBreaker.java`
- `src/test/java/scanner/engine/RetryLogicTest.java`

**Reference:** [[Backend Guide]] - Resilience Patterns

---

#### 4.8: Content Type Filtering

**Estimated time:** 12 hours

**Steps:**
1. Add Content-Type header parsing
2. Implement filtering by MIME types (text/html, application/json, etc.)
3. Create response time filtering
4. Add response size filtering with ranges
5. Write tests for filter combinations

**Files to create/modify:**
- `src/main/java/scanner/filter/ContentTypeFilter.java`
- `src/main/java/scanner/filter/ResponseTimeFilter.java`
- `src/test/java/scanner/filter/ContentTypeFilterTest.java`

**Reference:** [[Backend Guide]] - Response Filtering

---

### Frontend Tasks

#### 4.9: Proxy Configuration UI

**Estimated time:** 20 hours

**Steps:**
1. Create ProxyConfigPanel component
2. Add proxy file upload functionality
3. Implement proxy list display with health status
4. Add rotation strategy selection
5. Create proxy testing interface

**Files to create/modify:**
- `src/components/ProxyConfigPanel.tsx`
- `src/components/ProxyList.tsx`
- `src/components/ProxyUpload.tsx`
- `src/hooks/useProxyConfig.ts`

**Reference:** [[Frontend Guide]] - Configuration Components

---

#### 4.10: Template Management UI

**Estimated time:** 20 hours

**Steps:**
1. Create TemplateManager component
2. Implement template CRUD operations in UI
3. Add template selection in scan creation form
4. Create template preview and editing
5. Add template import/export buttons

**Files to create/modify:**
- `src/components/TemplateManager.tsx`
- `src/components/TemplateEditor.tsx`
- `src/components/TemplateSelector.tsx`
- `src/hooks/useTemplates.ts`

**Reference:** [[Frontend Guide]] - Template UI

---

#### 4.11: Wordlist Management UI

**Estimated time:** 16 hours

**Steps:**
1. Create WordlistManager component
2. Add wordlist upload with progress indicators
3. Implement wordlist preview (first 100 lines)
4. Add wordlist download functionality
5. Create wordlist metadata display (line count, size)

**Files to create/modify:**
- `src/components/WordlistManager.tsx`
- `src/components/WordlistUpload.tsx`
- `src/components/WordlistPreview.tsx`
- `src/hooks/useWordlists.ts`

**Reference:** [[Frontend Guide]] - File Management

---

#### 4.12: Advanced Filter UI

**Estimated time:** 16 hours

**Steps:**
1. Add regex pattern input with validation
2. Create content type filter dropdown
3. Implement response time range sliders
4. Add filter preset saving and loading
5. Create filter combination builder

**Files to create/modify:**
- `src/components/AdvancedFilterPanel.tsx`
- `src/components/RegexInput.tsx`
- `src/components/FilterPresets.tsx`
- `src/hooks/useAdvancedFilters.ts`

**Reference:** [[Frontend Guide]] - Advanced Filtering UI

---

### Documentation Tasks

#### 4.13: Comprehensive README

**Estimated time:** 8 hours

**Steps:**
1. Write clear project overview and value proposition
2. Add quick start guide with single-command setup
3. Create feature highlights with screenshots
4. Document installation requirements and troubleshooting
5. Add contribution guidelines

**Files to create/modify:**
- `README.md`
- `docs/screenshots/`

**Reference:** [[Documentation Guide]] - README Best Practices

---

#### 4.14: User Guide

**Estimated time:** 16 hours

**Steps:**
1. Create detailed user guide with all features
2. Add step-by-step tutorials for common workflows
3. Include screenshots for every major feature
4. Document CLI and UI usage patterns
5. Add FAQ section with common issues

**Files to create/modify:**
- `docs/user-guide.md`
- `docs/screenshots/`
- `docs/faq.md`

**Reference:** [[Documentation Guide]] - User Documentation

---

#### 4.15: API Documentation

**Estimated time:** 12 hours

**Steps:**
1. Generate OpenAPI/Swagger specification
2. Add detailed endpoint descriptions
3. Include request/response examples
4. Document error codes and messages
5. Create Postman collection for API testing

**Files to create/modify:**
- `docs/api-reference.md`
- `postman/StatefulScanner.postman_collection.json`

**Reference:** [[Documentation Guide]] - API Documentation

---

#### 4.16: Video Tutorials

**Estimated time:** 16 hours

**Steps:**
1. Create "Getting Started" video (3-5 minutes)
2. Record "Advanced Features" tutorial (5-7 minutes)
3. Make "Troubleshooting" guide video (3 minutes)
4. Add video hosting and embedding
5. Create video transcripts for accessibility

**Files to create/modify:**
- `docs/videos/getting-started.md`
- `docs/videos/advanced-features.md`
- `docs/videos/troubleshooting.md`

**Reference:** [[Documentation Guide]] - Video Content

---

## Success Criteria

All of the following must be true to consider this milestone complete:

### Backend
- [ ] Successfully bypass WAF using proxy rotation (tested against real WAF)
- [ ] 90%+ proxy rotation success rate on first configuration
- [ ] Templates can be created, saved, loaded, and shared
- [ ] Regex filtering works correctly for complex patterns
- [ ] Retry logic with exponential backoff prevents overwhelming targets
- [ ] All advanced features integrated with existing scanning engine

### Frontend
- [ ] Proxy configuration UI fully functional
- [ ] Template management UI allows CRUD operations
- [ ] Wordlist upload and management working
- [ ] Advanced filters apply correctly to results
- [ ] All new features accessible and intuitive

### Documentation
- [ ] New users complete first scan in <2 minutes following docs
- [ ] All features documented with examples
- [ ] API documentation complete and accurate
- [ ] Video tutorials uploaded and accessible
- [ ] FAQ addresses common issues

### Feature Adoption
- [ ] 60% of users perform historical comparison (tracked)
- [ ] 40% of advanced users configure proxy rotation
- [ ] 50% create at least one custom template

### Code Quality
- [ ] All tests passing (≥80% backend, ≥70% frontend coverage)
- [ ] No critical bugs in advanced features
- [ ] Code reviewed and approved
- [ ] Performance benchmarks maintained

---

## Testing Checklist

### Backend Tests (JUnit 5)

| Test | Component | Expected | Pass |
|------|-----------|----------|------|
| Load proxy file | ProxyLoader | Proxies parsed correctly | [ ] |
| Health check proxy | ProxyHealthChecker | Dead proxy detected | [ ] |
| Per-request rotation | RotationStrategy | Each request uses different proxy | [ ] |
| Per-error rotation | RotationStrategy | Switch proxy on failure | [ ] |
| Fallback to direct | RotationStrategy | Direct connection on exhaustion | [ ] |
| Create template | TemplateService | Template saved to DB | [ ] |
| Load template | TemplateService | Configuration applied to scan | [ ] |
| Regex URL filter | RegexFilter | Matching URLs filtered | [ ] |
| Exponential backoff | ExponentialBackoff | Delay increases exponentially | [ ] |
| Circuit breaker | CircuitBreaker | Opens after threshold failures | [ ] |

### Frontend Tests (Vitest)

| Test | Component | Expected | Pass |
|------|-----------|----------|------|
| Upload proxy file | ProxyUpload | File uploaded successfully | [ ] |
| Display proxy health | ProxyList | Health status shown | [ ] |
| Create template | TemplateEditor | Template created | [ ] |
| Apply template | TemplateSelector | Scan config populated | [ ] |
| Regex validation | RegexInput | Invalid regex rejected | [ ] |

### Integration Tests (Manual)

| Test | Steps | Expected | Pass |
|------|-------|----------|------|
| WAF bypass | Configure proxies, scan protected target | 90%+ success | [ ] |
| Template reuse | Create template, apply to 3 scans | Same config applied | [ ] |
| Historical comparison | Compare scans, identify changes | 30% more findings | [ ] |
| New user onboarding | Follow docs, complete first scan | <2 minutes | [ ] |

---

## Common Issues

### Proxy Connection Failures

**Problem:** Proxies frequently fail health checks or disconnect mid-scan.
**Solution:** Increase health check timeout. Verify proxy credentials. Check proxy server logs. Implement graceful proxy fallback. Add proxy rotation on first failure.

### Regex Performance Degradation

**Problem:** Complex regex patterns slow down result filtering significantly.
**Solution:** Compile and cache regex patterns. Limit regex complexity (reject catastrophic backtracking patterns). Use simple string matching where possible. Profile regex execution time.

### Template Configuration Conflicts

**Problem:** Template configurations conflict with user-provided options.
**Solution:** Define clear precedence rules (user options override template). Validate template schemas. Show configuration preview before applying. Add template reset option.

### Circuit Breaker False Positives

**Problem:** Circuit breaker opens too aggressively, preventing legitimate requests.
**Solution:** Tune failure threshold and timeout window. Add manual circuit breaker reset. Implement half-open state for gradual recovery. Monitor circuit breaker metrics.

---

## Resources

### Documentation
- [[Backend Guide]] - Proxy Rotation, Templates, Advanced Filtering
- [[Frontend Guide]] - Configuration UI, Template Management
- [[API Reference]] - Proxy and Template Endpoints
- [[Documentation Guide]] - Writing Effective Documentation

### External References
- [Resilience4j Circuit Breaker](https://resilience4j.readme.io/docs/circuitbreaker)
- [Java Regex Tutorial](https://docs.oracle.com/javase/tutorial/essential/regex/)
- [Exponential Backoff Algorithm](https://en.wikipedia.org/wiki/Exponential_backoff)
- [OpenAPI Specification](https://swagger.io/specification/)
- [Technical Writing Best Practices](https://developers.google.com/tech-writing)

---

## Related Issues

| Issue | Title | Status |
|-------|-------|--------|
| See [[MILESTONE-04-advanced-features]] | Advanced Features Tracking Issue | In Progress |

---

## Completion

When all success criteria are met:

1. [ ] All backend tests passing (≥80% coverage)
2. [ ] All frontend tests passing (≥70% coverage)
3. [ ] WAF bypass validated with real-world testing
4. [ ] Template system functional and documented
5. [ ] User documentation complete with examples
6. [ ] Video tutorials published
7. [ ] Code committed with meaningful messages
8. [ ] GitHub milestone issue updated/closed
9. [ ] Ready for Phase 5 (Deployment)

**Next:** [[Milestone 5: Deployment]]

---

**Related Pages:** [[Learning Plan]] | [[Home]]
**Last Updated:** 2026-02-21T21:19:27Z
