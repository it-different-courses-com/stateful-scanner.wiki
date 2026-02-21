# StatefulScanner API Reference

> Complete REST API documentation with endpoints, request/response examples, and WebSocket integration

---

## Table of Contents

- [API Overview](#api-overview)
- [Authentication](#authentication)
- [Base URL & Versioning](#base-url--versioning)
- [Common Patterns](#common-patterns)
- [Scans API](#scans-api)
- [Results API](#results-api)
- [Proxies API](#proxies-api)
- [Templates API](#templates-api)
- [Comparisons API](#comparisons-api)
- [Wordlists API](#wordlists-api)
- [System API](#system-api)
- [WebSocket Endpoints](#websocket-endpoints)
- [Error Responses](#error-responses)
- [Rate Limiting](#rate-limiting)

---

## API Overview

The StatefulScanner API is a **RESTful HTTP API** that returns JSON responses. All requests and responses follow consistent patterns for predictable integration.

**Key Features:**
- **RESTful design** with resource-based URLs
- **JSON** request and response bodies
- **Pagination** for large datasets
- **Filtering and sorting** on list endpoints
- **WebSocket support** for real-time updates
- **RFC 7807 Problem Details** for error responses

---

## Authentication

**Current Version (MVP):**
- ❌ **No authentication required** (single-user mode)
- All API endpoints are publicly accessible

**Future Version:**
- ✅ JWT-based authentication
- ✅ API key support for programmatic access
- ✅ Role-based authorization (admin, analyst, viewer)

---

## Base URL & Versioning

**Base URL:**
```
http://localhost:8080/api/v1
```

**Production URL:**
```
https://your-domain.com/api/v1
```

**Versioning Strategy:**
- API version specified in URL path (`/api/v1`, `/api/v2`)
- Breaking changes trigger new major version
- Backward-compatible changes remain in current version

---

## Common Patterns

### Pagination

All list endpoints support pagination with consistent query parameters:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | integer | 0 | Zero-based page index |
| `size` | integer | 20 | Number of items per page |
| `sort` | string | varies | Sort field and direction (e.g., `createdAt,desc`) |

**Example Request:**
```http
GET /api/v1/scans?page=0&size=20&sort=createdAt,desc
```

**Response Format:**
```json
{
  "content": [ /* array of items */ ],
  "page": 0,
  "size": 20,
  "totalElements": 150,
  "totalPages": 8,
  "first": true,
  "last": false
}
```

### Filtering

List endpoints support filtering via query parameters:

| Parameter | Type | Description |
|-----------|------|-------------|
| `status` | string | Filter by status (e.g., `RUNNING`, `COMPLETED`) |
| `targetUrl` | string | Filter by target URL (contains match) |
| `fromDate` | ISO 8601 | Filter by creation date (after) |
| `toDate` | ISO 8601 | Filter by creation date (before) |

**Example:**
```http
GET /api/v1/scans?status=RUNNING&targetUrl=example.com
```

### Timestamps

All timestamps use **ISO 8601 format** with UTC timezone:

```json
{
  "createdAt": "2026-02-22T10:30:00Z",
  "updatedAt": "2026-02-22T11:45:30Z"
}
```

---

## Scans API

### List All Scans

Retrieve a paginated list of scans with optional filtering.

**Endpoint:**
```http
GET /api/v1/scans
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `page` | integer | No | Page index (default: 0) |
| `size` | integer | No | Page size (default: 20) |
| `sort` | string | No | Sort field (default: `createdAt,desc`) |
| `status` | string | No | Filter by status (`PENDING`, `RUNNING`, `PAUSED`, `COMPLETED`, `INTERRUPTED`, `FAILED`) |
| `targetUrl` | string | No | Filter by target URL (contains) |
| `fromDate` | string | No | Filter by creation date (ISO 8601) |
| `toDate` | string | No | Filter by creation date (ISO 8601) |

**Example Request:**
```bash
curl -X GET "http://localhost:8080/api/v1/scans?page=0&size=10&status=RUNNING"
```

**Response (200 OK):**
```json
{
  "content": [
    {
      "id": 42,
      "targetUrl": "https://example.com",
      "status": "RUNNING",
      "config": {
        "concurrency": {
          "workers": 50,
          "requestsPerSecond": 100
        }
      },
      "startTime": "2026-02-22T10:30:00Z",
      "endTime": null,
      "totalRequests": 10000,
      "successfulRequests": 5420,
      "failedRequests": 8,
      "progressPercent": 54.28,
      "createdAt": "2026-02-22T10:29:45Z",
      "updatedAt": "2026-02-22T10:35:12Z"
    }
  ],
  "page": 0,
  "size": 10,
  "totalElements": 1,
  "totalPages": 1
}
```

---

### Get Scan by ID

Retrieve details of a specific scan.

**Endpoint:**
```http
GET /api/v1/scans/{id}
```

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | integer | Scan ID |

**Example Request:**
```bash
curl -X GET "http://localhost:8080/api/v1/scans/42"
```

**Response (200 OK):**
```json
{
  "id": 42,
  "targetUrl": "https://example.com",
  "status": "COMPLETED",
  "config": {
    "concurrency": {
      "workers": 50,
      "requestsPerSecond": 100,
      "burstCapacity": 200
    },
    "followRedirects": true,
    "maxRedirects": 3,
    "verifySSL": true,
    "extensions": [".php", ".html", ".js"],
    "headers": {
      "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)"
    },
    "filters": {
      "statusCodes": [200, 201, 301, 302, 401, 403],
      "excludeSizes": [0],
      "excludeRegex": null
    },
    "proxy": {
      "enabled": false,
      "rotationStrategy": "PER_REQUEST",
      "fallbackToDirect": true
    },
    "retry": {
      "maxAttempts": 3,
      "backoffStrategy": "EXPONENTIAL",
      "initialDelayMs": 1000
    }
  },
  "startTime": "2026-02-22T10:30:00Z",
  "endTime": "2026-02-22T10:35:22Z",
  "totalRequests": 10000,
  "successfulRequests": 342,
  "failedRequests": 12,
  "progressPercent": 100.0,
  "createdAt": "2026-02-22T10:29:45Z",
  "updatedAt": "2026-02-22T10:35:22Z"
}
```

**Error Response (404 Not Found):**
```json
{
  "type": "https://statefulscanner.io/errors/scan-not-found",
  "title": "Scan Not Found",
  "status": 404,
  "detail": "Scan with ID 999 does not exist.",
  "instance": "/api/v1/scans/999",
  "timestamp": "2026-02-22T10:30:00Z"
}
```

---

### Create Scan

Create and start a new scan.

**Endpoint:**
```http
POST /api/v1/scans
```

**Request Body:**
```json
{
  "targetUrl": "https://example.com",
  "wordlistId": "common-web-1k",
  "config": {
    "concurrency": {
      "workers": 50,
      "requestsPerSecond": 100,
      "burstCapacity": 200
    },
    "followRedirects": true,
    "maxRedirects": 3,
    "verifySSL": true,
    "extensions": [".php", ".html", ".js"],
    "appendSlash": false,
    "httpMethods": ["GET"],
    "headers": {
      "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)"
    },
    "filters": {
      "statusCodes": [200, 201, 301, 302, 401, 403],
      "excludeSizes": [0],
      "excludeRegex": null
    },
    "proxy": {
      "enabled": false,
      "rotationStrategy": "PER_REQUEST",
      "fallbackToDirect": true
    },
    "retry": {
      "maxAttempts": 3,
      "backoffStrategy": "EXPONENTIAL",
      "initialDelayMs": 1000
    },
    "storage": {
      "saveResponseBodies": false,
      "saveHeaders": true
    }
  }
}
```

**Example Request:**
```bash
curl -X POST "http://localhost:8080/api/v1/scans" \
  -H "Content-Type: application/json" \
  -d '{
    "targetUrl": "https://example.com",
    "wordlistId": "common-web-1k",
    "config": {
      "concurrency": {
        "workers": 50,
        "requestsPerSecond": 100
      }
    }
  }'
```

**Response (201 Created):**
```json
{
  "id": 43,
  "targetUrl": "https://example.com",
  "status": "RUNNING",
  "config": { /* ... */ },
  "startTime": "2026-02-22T11:00:00Z",
  "endTime": null,
  "totalRequests": 1000,
  "successfulRequests": 0,
  "failedRequests": 0,
  "progressPercent": 0.0,
  "createdAt": "2026-02-22T11:00:00Z",
  "updatedAt": "2026-02-22T11:00:00Z"
}
```

**Validation Error (400 Bad Request):**
```json
{
  "type": "https://statefulscanner.io/errors/validation-error",
  "title": "Validation Error",
  "status": 400,
  "detail": "Request body contains invalid fields.",
  "instance": "/api/v1/scans",
  "timestamp": "2026-02-22T11:00:00Z",
  "violations": [
    {
      "field": "targetUrl",
      "message": "must be a valid URL (http or https)"
    },
    {
      "field": "config.concurrency.workers",
      "message": "must be between 1 and 10000"
    }
  ]
}
```

---

### Pause Scan

Pause a running scan.

**Endpoint:**
```http
POST /api/v1/scans/{id}/pause
```

**Example Request:**
```bash
curl -X POST "http://localhost:8080/api/v1/scans/42/pause"
```

**Response (200 OK):**
```json
{
  "id": 42,
  "status": "PAUSED",
  /* ... other fields ... */
}
```

**Error (409 Conflict):**
```json
{
  "type": "https://statefulscanner.io/errors/invalid-state-transition",
  "title": "Invalid State Transition",
  "status": 409,
  "detail": "Cannot pause scan in COMPLETED state.",
  "instance": "/api/v1/scans/42/pause"
}
```

---

### Resume Scan

Resume a paused scan.

**Endpoint:**
```http
POST /api/v1/scans/{id}/resume
```

**Response (200 OK):**
```json
{
  "id": 42,
  "status": "RUNNING",
  /* ... */
}
```

---

### Stop Scan

Permanently stop a running or paused scan.

**Endpoint:**
```http
POST /api/v1/scans/{id}/stop
```

**Response (200 OK):**
```json
{
  "id": 42,
  "status": "INTERRUPTED",
  "endTime": "2026-02-22T11:15:30Z",
  /* ... */
}
```

---

### Delete Scan

Delete a scan and all associated results.

**Endpoint:**
```http
DELETE /api/v1/scans/{id}
```

**Example Request:**
```bash
curl -X DELETE "http://localhost:8080/api/v1/scans/42"
```

**Response (204 No Content):**
```
(empty body)
```

---

## Results API

### List Results for Scan

Retrieve paginated results for a specific scan with optional filtering.

**Endpoint:**
```http
GET /api/v1/scans/{scanId}/results
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `page` | integer | No | Page index (default: 0) |
| `size` | integer | No | Page size (default: 50) |
| `sort` | string | No | Sort field (default: `discoveredAt,desc`) |
| `statusCodes` | integer[] | No | Filter by status codes (comma-separated: `200,301,403`) |
| `urlPattern` | string | No | Filter by URL pattern (contains) |
| `contentType` | string | No | Filter by content type |
| `minSize` | integer | No | Minimum response size (bytes) |
| `maxSize` | integer | No | Maximum response size (bytes) |
| `minResponseTime` | integer | No | Minimum response time (ms) |
| `maxResponseTime` | integer | No | Maximum response time (ms) |

**Example Request:**
```bash
curl -X GET "http://localhost:8080/api/v1/scans/42/results?statusCodes=200,403&urlPattern=admin"
```

**Response (200 OK):**
```json
{
  "content": [
    {
      "id": 1001,
      "scanId": 42,
      "url": "https://example.com/admin",
      "statusCode": 403,
      "responseSize": 1234,
      "responseTimeMs": 87,
      "contentType": "text/html",
      "headers": {
        "Server": "nginx/1.18.0",
        "Content-Length": "1234"
      },
      "bodyHash": "a3f2b8c9d4e5f6...",
      "discoveredAt": "2026-02-22T10:31:05Z"
    },
    {
      "id": 1002,
      "scanId": 42,
      "url": "https://example.com/admin/login",
      "statusCode": 200,
      "responseSize": 4567,
      "responseTimeMs": 123,
      "contentType": "text/html",
      "bodyHash": "b4a3c9d8e7f6...",
      "discoveredAt": "2026-02-22T10:31:12Z"
    }
  ],
  "page": 0,
  "size": 50,
  "totalElements": 2,
  "totalPages": 1
}
```

---

### Get Single Result

Retrieve details of a specific result, including body if stored.

**Endpoint:**
```http
GET /api/v1/results/{id}
```

**Response (200 OK):**
```json
{
  "id": 1001,
  "scanId": 42,
  "url": "https://example.com/admin",
  "statusCode": 403,
  "responseSize": 1234,
  "responseTimeMs": 87,
  "contentType": "text/html",
  "headers": {
    "Server": "nginx/1.18.0",
    "Content-Length": "1234"
  },
  "bodyHash": "a3f2b8c9d4e5f6...",
  "body": "<html>...</html>",  // Only if saveResponseBodies was enabled
  "discoveredAt": "2026-02-22T10:31:05Z"
}
```

---

### Export Results

Export scan results in various formats.

**Endpoint:**
```http
GET /api/v1/scans/{scanId}/results/export
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `format` | string | No | Export format: `json`, `csv` (default: `json`) |
| `statusCodes` | integer[] | No | Filter by status codes |

**Example Request (JSON):**
```bash
curl -X GET "http://localhost:8080/api/v1/scans/42/results/export?format=json" \
  -o results.json
```

**Example Request (CSV):**
```bash
curl -X GET "http://localhost:8080/api/v1/scans/42/results/export?format=csv" \
  -o results.csv
```

**Response (200 OK - JSON):**
```json
[
  {
    "url": "https://example.com/admin",
    "statusCode": 403,
    "responseSize": 1234,
    "responseTimeMs": 87,
    "contentType": "text/html",
    "discoveredAt": "2026-02-22T10:31:05Z"
  }
]
```

**Response (200 OK - CSV):**
```csv
url,statusCode,responseSize,responseTimeMs,contentType,discoveredAt
https://example.com/admin,403,1234,87,text/html,2026-02-22T10:31:05Z
https://example.com/api,200,567,45,application/json,2026-02-22T10:31:08Z
```

---

## Proxies API

### List All Proxies

Retrieve all configured proxies with health status.

**Endpoint:**
```http
GET /api/v1/proxies
```

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "protocol": "HTTP",
    "host": "proxy1.example.com",
    "port": 8080,
    "username": "user1",
    "isHealthy": true,
    "lastChecked": "2026-02-22T10:25:00Z",
    "successCount": 450,
    "failureCount": 3,
    "avgLatencyMs": 120,
    "createdAt": "2026-02-20T09:00:00Z"
  },
  {
    "id": 2,
    "protocol": "SOCKS5",
    "host": "proxy2.example.com",
    "port": 1080,
    "isHealthy": false,
    "lastChecked": "2026-02-22T10:25:00Z",
    "successCount": 200,
    "failureCount": 50,
    "avgLatencyMs": 350,
    "createdAt": "2026-02-20T09:00:00Z"
  }
]
```

---

### Add Proxy

Add a new proxy to the pool.

**Endpoint:**
```http
POST /api/v1/proxies
```

**Request Body:**
```json
{
  "protocol": "HTTP",
  "host": "proxy3.example.com",
  "port": 8080,
  "username": "user1",
  "password": "pass1"
}
```

**Response (201 Created):**
```json
{
  "id": 3,
  "protocol": "HTTP",
  "host": "proxy3.example.com",
  "port": 8080,
  "username": "user1",
  "isHealthy": true,
  "createdAt": "2026-02-22T11:00:00Z"
}
```

---

### Delete Proxy

Remove a proxy from the pool.

**Endpoint:**
```http
DELETE /api/v1/proxies/{id}
```

**Response (204 No Content):**
```
(empty body)
```

---

### Trigger Proxy Health Check

Manually trigger health check for a specific proxy or all proxies.

**Endpoint (Single Proxy):**
```http
POST /api/v1/proxies/{id}/healthcheck
```

**Endpoint (All Proxies):**
```http
POST /api/v1/proxies/healthcheck
```

**Response (200 OK):**
```json
{
  "id": 1,
  "isHealthy": true,
  "lastChecked": "2026-02-22T11:05:00Z",
  "avgLatencyMs": 125
}
```

---

## Comparisons API

### Compare Two Scans

Compare results from two scans to identify changes.

**Endpoint:**
```http
POST /api/v1/comparisons
```

**Request Body:**
```json
{
  "baselineScanId": 41,
  "currentScanId": 42,
  "includeUnchanged": false
}
```

**Response (200 OK):**
```json
{
  "baselineScanId": 41,
  "currentScanId": 42,
  "summary": {
    "newEndpoints": 5,
    "removedEndpoints": 2,
    "modifiedEndpoints": 3,
    "unchangedEndpoints": 332
  },
  "changes": [
    {
      "type": "NEW",
      "url": "https://example.com/api/v2/users",
      "current": {
        "statusCode": 200,
        "responseSize": 4567,
        "contentType": "application/json"
      },
      "baseline": null
    },
    {
      "type": "MODIFIED",
      "url": "https://example.com/login",
      "current": {
        "statusCode": 200,
        "responseSize": 8901,
        "bodyHash": "abc123..."
      },
      "baseline": {
        "statusCode": 200,
        "responseSize": 7800,
        "bodyHash": "def456..."
      }
    },
    {
      "type": "REMOVED",
      "url": "https://example.com/debug",
      "current": null,
      "baseline": {
        "statusCode": 200,
        "responseSize": 234
      }
    }
  ]
}
```

---

## Templates API

### List All Templates

Retrieve all saved scan templates.

**Endpoint:**
```http
GET /api/v1/templates
```

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "name": "WordPress Standard",
    "description": "Standard WordPress enumeration",
    "config": {
      "concurrency": {
        "workers": 30,
        "requestsPerSecond": 50
      },
      "extensions": [".php"],
      /* ... */
    },
    "createdAt": "2026-02-20T10:00:00Z",
    "updatedAt": "2026-02-21T15:30:00Z"
  }
]
```

---

### Create Template

Save a new scan template.

**Endpoint:**
```http
POST /api/v1/templates
```

**Request Body:**
```json
{
  "name": "API Enumeration",
  "description": "REST API endpoint discovery",
  "config": {
    "concurrency": {
      "workers": 100,
      "requestsPerSecond": 200
    },
    "extensions": [""],
    "filters": {
      "statusCodes": [200, 201, 400, 401, 403, 404]
    }
  }
}
```

**Response (201 Created):**
```json
{
  "id": 2,
  "name": "API Enumeration",
  "description": "REST API endpoint discovery",
  "config": { /* ... */ },
  "createdAt": "2026-02-22T11:10:00Z",
  "updatedAt": "2026-02-22T11:10:00Z"
}
```

---

### Apply Template to Scan

Create a new scan from a template.

**Endpoint:**
```http
POST /api/v1/templates/{id}/apply
```

**Request Body:**
```json
{
  "targetUrl": "https://api.example.com",
  "wordlistId": "api-common"
}
```

**Response (201 Created):**
```json
{
  "id": 44,
  "targetUrl": "https://api.example.com",
  "status": "RUNNING",
  "config": { /* config from template */ },
  /* ... */
}
```

---

## System API

### Health Check

Check if the application is healthy.

**Endpoint:**
```http
GET /api/v1/system/health
```

**Response (200 OK):**
```json
{
  "status": "UP",
  "components": {
    "db": {
      "status": "UP",
      "details": {
        "database": "PostgreSQL",
        "validationQuery": "isValid()"
      }
    },
    "diskSpace": {
      "status": "UP",
      "details": {
        "free": 50000000000,
        "threshold": 10485760
      }
    }
  }
}
```

---

### System Metrics

Retrieve system metrics (active scans, memory usage, etc.).

**Endpoint:**
```http
GET /api/v1/system/metrics
```

**Response (200 OK):**
```json
{
  "activeScans": 3,
  "totalScans": 150,
  "databaseConnectionsActive": 12,
  "databaseConnectionsMax": 20,
  "memoryUsedMb": 512,
  "memoryMaxMb": 2048,
  "cpuUsagePercent": 45.2
}
```

---

## WebSocket Endpoints

### Connection

**Endpoint:**
```
ws://localhost:8080/ws
```

**Protocol:** STOMP over SockJS

**Connection Example (JavaScript):**
```javascript
import { Client } from '@stomp/stompjs';
import SockJS from 'sockjs-client';

const client = new Client({
  webSocketFactory: () => new SockJS('http://localhost:8080/ws'),
  onConnect: () => {
    console.log('Connected to WebSocket');
  },
});

client.activate();
```

---

### Subscribe to Scan Progress

**Destination:**
```
/topic/scans/{scanId}/progress
```

**Message Format:**
```json
{
  "scanId": 42,
  "type": "PROGRESS",
  "completedRequests": 5420,
  "totalRequests": 10000,
  "successfulRequests": 210,
  "failedRequests": 8,
  "progressPercent": 54.20,
  "requestsPerSecond": 892.5,
  "activeWorkers": 50,
  "activeProxy": "proxy-3.example.com:8080",
  "timestamp": "2026-02-22T10:32:15Z"
}
```

**Subscription Example:**
```javascript
client.subscribe('/topic/scans/42/progress', (message) => {
  const progress = JSON.parse(message.body);
  console.log(`Progress: ${progress.progressPercent}%`);
});
```

---

### Subscribe to Scan Events

**Destination:**
```
/topic/scans/{scanId}/events
```

**Event Types:**
- `SCAN_STARTED`
- `SCAN_PAUSED`
- `SCAN_RESUMED`
- `SCAN_COMPLETED`
- `SCAN_FAILED`

**Message Format:**
```json
{
  "scanId": 42,
  "type": "SCAN_COMPLETED",
  "message": "Scan completed successfully",
  "summary": {
    "totalRequests": 10000,
    "successfulRequests": 342,
    "failedRequests": 12,
    "durationSeconds": 322,
    "avgRequestsPerSecond": 31.1
  },
  "timestamp": "2026-02-22T10:35:22Z"
}
```

---

### Subscribe to Live Results

**Destination:**
```
/topic/scans/{scanId}/results
```

**Message Format:**
```json
{
  "scanId": 42,
  "type": "RESULT_FOUND",
  "result": {
    "url": "https://example.com/admin/config.php",
    "statusCode": 200,
    "responseSize": 4567,
    "responseTimeMs": 123,
    "contentType": "text/html"
  },
  "timestamp": "2026-02-22T10:31:45Z"
}
```

---

## Error Responses

All errors follow **RFC 7807 Problem Details** format.

### Common Error Types

| Type URL | Status | Description |
|----------|--------|-------------|
| `https://statefulscanner.io/errors/scan-not-found` | 404 | Scan does not exist |
| `https://statefulscanner.io/errors/validation-error` | 400 | Request validation failed |
| `https://statefulscanner.io/errors/invalid-state-transition` | 409 | Operation not allowed in current state |
| `https://statefulscanner.io/errors/internal-error` | 500 | Unexpected server error |

### Example Error Response

```json
{
  "type": "https://statefulscanner.io/errors/validation-error",
  "title": "Validation Error",
  "status": 400,
  "detail": "Request body contains invalid fields.",
  "instance": "/api/v1/scans",
  "timestamp": "2026-02-22T10:30:00Z",
  "violations": [
    {
      "field": "targetUrl",
      "message": "must be a valid URL (http or https)"
    },
    {
      "field": "config.concurrency.workers",
      "message": "must be between 1 and 10000"
    }
  ]
}
```

---

## Rate Limiting

**Current Version (MVP):**
- ❌ No rate limiting on API endpoints

**Future Version:**
- ✅ Rate limiting per IP address
- ✅ Different limits for authenticated users
- ✅ Rate limit headers in responses

**Planned Headers:**
```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1645528800
```

---

## Related Pages

- [Architecture](Architecture.md) - System architecture and design
- [Backend Guide](Backend-Guide.md) - Backend development patterns
- [Frontend Guide](Frontend-Guide.md) - Frontend integration guide
- [Getting Started](Getting-Started.md) - Installation and setup

---

**Last Updated:** 2026-02-22
**Maintained By:** StatefulScanner API Team
