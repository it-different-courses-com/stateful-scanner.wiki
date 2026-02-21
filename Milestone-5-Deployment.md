# Milestone 5: Deployment & Containerization

> Weeks 15-16 | 80 hours estimated

---

## Table of Contents

- [Overview](#overview)
- [Learning Objectives](#learning-objectives)
- [Prerequisites](#prerequisites)
- [Tasks](#tasks)
  - [Backend Tasks](#backend-tasks)
  - [Frontend Tasks](#frontend-tasks)
  - [DevOps Tasks](#devops-tasks)
- [Success Criteria](#success-criteria)
- [Testing Checklist](#testing-checklist)
- [Common Issues](#common-issues)
- [Resources](#resources)
- [Related Issues](#related-issues)

---

## Overview

This milestone finalizes StatefulScanner as a production-ready, deployable application. You will containerize all components using Docker, create single-command deployment with Docker Compose, build CI/CD pipelines for automated testing and releases, and optionally prepare Kubernetes manifests for enterprise deployment. This phase enables easy adoption by users and establishes the foundation for commercial offerings.

### What You Will Build

By the end of this milestone you will have:
- Multi-stage Dockerfiles for backend (Spring Boot) and frontend (Nginx)
- docker-compose.yml enabling one-command deployment (`docker-compose up -d`)
- CI/CD pipeline (GitHub Actions) with automated builds, tests, and Docker image publishing
- Health check endpoints for all services
- Production deployment guide with troubleshooting documentation
- Optional Kubernetes manifests for scalable enterprise deployment

### Checkpoint

At the end of this milestone, demonstrate: Deploy entire StatefulScanner stack (backend, frontend, PostgreSQL) on a fresh machine using a single `docker-compose up -d` command, achieving 99.9% uptime with automated health checks and database migrations.

---

## Learning Objectives

After completing this milestone, you will be able to:

- [ ] Build optimized Docker images using multi-stage builds
- [ ] Orchestrate multi-container applications with Docker Compose
- [ ] Design health check endpoints for microservices monitoring
- [ ] Create CI/CD pipelines with GitHub Actions for automated testing and deployment
- [ ] Publish Docker images to container registries (GHCR, Docker Hub)
- [ ] Configure environment-based application settings (dev, staging, production)
- [ ] Implement automated database migrations in containerized environments
- [ ] Design Kubernetes deployments with Services, Ingress, and ConfigMaps

---

## Prerequisites

Before starting this milestone, ensure:

- [ ] Milestone 4 completed with all success criteria met
- [ ] All features operational and tested
- [ ] Docker and Docker Compose installed locally
- [ ] GitHub repository with all code committed
- [ ] Understanding of containerization concepts
- [ ] (Optional) Kubernetes cluster access for K8s deployment

---

## Tasks

### Backend Tasks

#### 5.1: Multi-stage Dockerfile for Backend

**Estimated time:** 12 hours

**Steps:**
1. Create multi-stage Dockerfile (build stage with Maven, runtime stage with JRE)
2. Optimize layer caching for faster rebuilds
3. Configure non-root user for security
4. Add health check instruction
5. Test Docker image build and runtime

**Files to create/modify:**
- `backend/Dockerfile`
- `backend/.dockerignore`

**Reference:** [[DevOps Guide]] - Docker Best Practices

---

#### 5.2: Health Check Endpoints

**Estimated time:** 8 hours

**Steps:**
1. Implement /actuator/health endpoint using Spring Boot Actuator
2. Add custom health indicators (database, disk space)
3. Create liveness and readiness probes
4. Configure health check timeouts and intervals
5. Write tests for health check endpoints

**Files to create/modify:**
- `src/main/java/scanner/health/DatabaseHealthIndicator.java`
- `src/main/resources/application.properties`
- `src/test/java/scanner/health/HealthCheckTest.java`

**Reference:** [[Backend Guide]] - Health Monitoring

---

#### 5.3: Environment Configuration

**Estimated time:** 8 hours

**Steps:**
1. Externalize all configuration to environment variables
2. Create application-prod.properties for production settings
3. Document all required environment variables
4. Add configuration validation on startup
5. Test with different environment configurations

**Files to create/modify:**
- `src/main/resources/application-prod.properties`
- `docs/environment-variables.md`

**Reference:** [[Backend Guide]] - Configuration Management

---

### Frontend Tasks

#### 5.4: Multi-stage Dockerfile for Frontend

**Estimated time:** 12 hours

**Steps:**
1. Create multi-stage Dockerfile (build with Node.js, serve with Nginx)
2. Optimize Vite build for production (minification, tree-shaking)
3. Configure Nginx for SPA routing
4. Add Nginx gzip compression
5. Test Docker image and Nginx configuration

**Files to create/modify:**
- `frontend/Dockerfile`
- `frontend/nginx.conf`
- `frontend/.dockerignore`

**Reference:** [[DevOps Guide]] - Frontend Containerization

---

#### 5.5: Build Optimization

**Estimated time:** 6 hours

**Steps:**
1. Analyze bundle size and optimize imports
2. Enable code splitting for route-based loading
3. Configure asset optimization (images, fonts)
4. Add production environment variable configuration
5. Benchmark production build performance

**Files to create/modify:**
- `vite.config.ts`
- `src/main.tsx`

**Reference:** [[Frontend Guide]] - Build Optimization

---

### DevOps Tasks

#### 5.6: Docker Compose Configuration

**Estimated time:** 12 hours

**Steps:**
1. Create docker-compose.yml with backend, frontend, PostgreSQL services
2. Configure service dependencies and startup order
3. Add volume mounts for PostgreSQL data persistence
4. Configure networking and port mappings
5. Add environment variable files (.env.example)

**Files to create/modify:**
- `docker-compose.yml`
- `.env.example`
- `docs/docker-compose-guide.md`

**Reference:** [[DevOps Guide]] - Docker Compose

---

#### 5.7: Automated Database Migrations

**Estimated time:** 8 hours

**Steps:**
1. Configure Flyway to run on application startup
2. Add migration verification and rollback procedures
3. Test migrations in fresh Docker container
4. Document migration troubleshooting
5. Create database backup scripts

**Files to create/modify:**
- `src/main/resources/application.properties` (Flyway config)
- `scripts/backup-database.sh`
- `docs/database-migrations.md`

**Reference:** [[DevOps Guide]] - Database Operations

---

#### 5.8: CI/CD Pipeline with GitHub Actions

**Estimated time:** 16 hours

**Steps:**
1. Create workflow for automated testing on every push
2. Add workflow for building Docker images on main branch
3. Configure Docker image publishing to GHCR/Docker Hub
4. Add semantic versioning and release tagging
5. Create workflow for deployment to staging environment

**Files to create/modify:**
- `.github/workflows/test.yml`
- `.github/workflows/build-and-publish.yml`
- `.github/workflows/deploy-staging.yml`
- `docs/ci-cd-guide.md`

**Reference:** [[DevOps Guide]] - CI/CD Pipelines

---

#### 5.9: Docker Image Publishing

**Estimated time:** 8 hours

**Steps:**
1. Configure GitHub Container Registry (GHCR) authentication
2. Add Docker Hub as alternative registry
3. Create image tagging strategy (latest, version tags)
4. Document image pull and usage instructions
5. Test image pull from both registries

**Files to create/modify:**
- `.github/workflows/publish.yml`
- `docs/docker-images.md`

**Reference:** [[DevOps Guide]] - Container Registries

---

#### 5.10: Production Deployment Guide

**Estimated time:** 12 hours

**Steps:**
1. Write step-by-step deployment instructions
2. Add platform-specific guides (Windows, macOS, Linux)
3. Create troubleshooting section with common issues
4. Document resource requirements (CPU, RAM, disk)
5. Add monitoring and logging setup instructions

**Files to create/modify:**
- `docs/deployment-guide.md`
- `docs/troubleshooting.md`
- `docs/monitoring-guide.md`

**Reference:** [[DevOps Guide]] - Production Operations

---

#### 5.11: Kubernetes Manifests (Optional)

**Estimated time:** 20 hours

**Steps:**
1. Create Deployment manifests for backend and frontend
2. Add Service manifests for internal/external access
3. Configure Ingress for HTTP routing
4. Create ConfigMaps and Secrets for configuration
5. Add HorizontalPodAutoscaler for scaling

**Files to create/modify:**
- `k8s/backend-deployment.yaml`
- `k8s/frontend-deployment.yaml`
- `k8s/postgres-statefulset.yaml`
- `k8s/ingress.yaml`
- `k8s/configmap.yaml`
- `docs/kubernetes-guide.md`

**Reference:** [[DevOps Guide]] - Kubernetes Deployment

---

#### 5.12: Monitoring and Observability

**Estimated time:** 12 hours

**Steps:**
1. Configure Prometheus metrics exposure
2. Add Grafana dashboard templates
3. Implement structured logging with correlation IDs
4. Configure log aggregation (optional)
5. Document monitoring setup

**Files to create/modify:**
- `docker-compose-monitoring.yml`
- `grafana/dashboards/statefulscanner.json`
- `prometheus/prometheus.yml`
- `docs/monitoring.md`

**Reference:** [[DevOps Guide]] - Observability

---

## Success Criteria

All of the following must be true to consider this milestone complete:

### Deployment
- [ ] Single command deployment (`docker-compose up -d`) works on Windows, macOS, and Linux
- [ ] Automated builds trigger on every commit to main branch
- [ ] Docker images published to GHCR and Docker Hub automatically
- [ ] Health checks passing for all services (99.9% uptime target)
- [ ] Database migrations run automatically on container startup

### Performance
- [ ] Production deployment completes in <30 minutes
- [ ] Backend Docker image <500MB
- [ ] Frontend Docker image <100MB
- [ ] Application starts in <60 seconds

### Documentation
- [ ] Deployment guide tested on all platforms
- [ ] Troubleshooting section addresses common issues
- [ ] Monitoring setup documented with examples
- [ ] All environment variables documented

### Code Quality
- [ ] CI/CD pipeline runs all tests successfully
- [ ] No critical security vulnerabilities in Docker images
- [ ] All secrets externalized to environment variables
- [ ] Health checks properly configured

---

## Testing Checklist

### Docker Build Tests

| Test | Component | Expected | Pass |
|------|-----------|----------|------|
| Build backend image | Backend Dockerfile | Image builds successfully | [ ] |
| Build frontend image | Frontend Dockerfile | Image builds successfully | [ ] |
| Multi-stage optimization | Both Dockerfiles | Build stage not in final image | [ ] |
| Image size | Backend image | <500MB | [ ] |
| Image size | Frontend image | <100MB | [ ] |

### Docker Compose Tests

| Test | Steps | Expected | Pass |
|------|-------|----------|------|
| Fresh deployment | `docker-compose up -d` | All services start | [ ] |
| Health checks | Wait 60s, check `/actuator/health` | All healthy | [ ] |
| Database migration | Check DB schema | Migrations applied | [ ] |
| Frontend access | Browse to http://localhost:3000 | UI loads | [ ] |
| Backend access | curl http://localhost:8080/api/scans | API responds | [ ] |
| Service restart | `docker-compose restart backend` | No data loss | [ ] |
| Volume persistence | Stop, remove containers, restart | Data persists | [ ] |

### CI/CD Pipeline Tests

| Test | Trigger | Expected | Pass |
|------|---------|----------|------|
| Test workflow | Push to any branch | Tests run | [ ] |
| Build workflow | Push to main | Docker images built | [ ] |
| Publish workflow | Tag release | Images published to registries | [ ] |
| Version tagging | Create v1.0.0 tag | Image tagged correctly | [ ] |

### Production Deployment Tests

| Test | Platform | Expected | Pass |
|------|----------|----------|------|
| Deploy on Windows | Follow guide | Successful deployment | [ ] |
| Deploy on macOS | Follow guide | Successful deployment | [ ] |
| Deploy on Linux | Follow guide | Successful deployment | [ ] |
| Resource usage | Monitor CPU/RAM | Within documented limits | [ ] |

---

## Common Issues

### Docker Build Failures on Apple Silicon

**Problem:** Docker builds fail on M1/M2 Macs due to architecture mismatch.
**Solution:** Use `--platform linux/amd64` flag in Dockerfile FROM statements. Test builds with Docker Desktop's multi-platform support. Document platform-specific instructions.

### Database Connection Refused

**Problem:** Backend cannot connect to PostgreSQL on startup.
**Solution:** Verify `depends_on` in docker-compose.yml. Add health check for PostgreSQL. Increase backend startup timeout. Check network configuration.

### Frontend Nginx 404 on Refresh

**Problem:** Refreshing page in browser returns 404 instead of SPA route.
**Solution:** Configure Nginx `try_files` directive: `try_files $uri $uri/ /index.html;`. Test with various routes. Update nginx.conf documentation.

### Volume Permission Errors

**Problem:** PostgreSQL container fails to start due to volume permission issues.
**Solution:** Set correct user/group ownership in Dockerfile. Use named volumes instead of bind mounts. Document volume setup for different platforms.

### CI/CD Image Push Authentication Fails

**Problem:** GitHub Actions cannot push Docker images to registry.
**Solution:** Verify GITHUB_TOKEN or Docker Hub credentials configured. Check registry permissions. Update secrets in repository settings. Test authentication locally.

---

## Resources

### Documentation
- [[DevOps Guide]] - Docker, Kubernetes, CI/CD
- [[Backend Guide]] - Health Checks, Configuration
- [[Frontend Guide]] - Build Optimization
- [[Deployment Guide]] - Production Operations

### External References
- [Docker Multi-stage Builds](https://docs.docker.com/build/building/multi-stage/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Spring Boot Actuator](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html)
- [Kubernetes Best Practices](https://kubernetes.io/docs/concepts/configuration/overview/)
- [Nginx Configuration](https://nginx.org/en/docs/)

---

## Related Issues

| Issue | Title | Status |
|-------|-------|--------|
| See [[MILESTONE-05-deployment]] | Deployment Tracking Issue | In Progress |

---

## Completion

When all success criteria are met:

1. [ ] Docker images building successfully on CI/CD
2. [ ] Docker Compose deployment tested on all platforms
3. [ ] CI/CD pipeline publishing images to registries
4. [ ] Health checks operational with 99.9% uptime
5. [ ] Production deployment guide validated
6. [ ] Monitoring and logging configured
7. [ ] All documentation complete
8. [ ] Code committed with meaningful messages
9. [ ] GitHub milestone issue updated/closed
10. [ ] Ready for public launch

**Next:** Public Launch and Community Building

---

**Related Pages:** [[Learning Plan]] | [[Home]]
**Last Updated:** 2026-02-21T21:19:27Z
