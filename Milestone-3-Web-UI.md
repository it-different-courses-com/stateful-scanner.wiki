# Milestone 3: Web UI

> Weeks 7-10 | 160 hours estimated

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

This milestone transforms StatefulScanner into a modern web application with a React-based UI. You will build REST APIs, WebSocket integration for real-time updates, and a comprehensive dashboard for managing scans. This phase expands the addressable market by lowering barriers to entry through an intuitive web interface while maintaining the power of the CLI.

### What You Will Build

By the end of this milestone you will have:
- React 18 application with TypeScript and Vite
- 15+ REST API endpoints for scan and result management
- WebSocket server (STOMP) for real-time scan progress
- Dashboard with scan list, creation, monitoring, and results viewing
- Historical comparison algorithm for detecting infrastructure changes
- Responsive UI with dark/light theme support

### Checkpoint

At the end of this milestone, demonstrate: Create a new scan from the web UI, monitor 5 concurrent scans with real-time progress updates, filter 50,000 results in under 2 seconds, and compare two historical scans showing differences.

---

## Learning Objectives

After completing this milestone, you will be able to:

- [ ] Build modern React applications using TypeScript and functional components
- [ ] Design RESTful APIs following OpenAPI/Swagger specifications
- [ ] Implement WebSocket servers using STOMP protocol for real-time updates
- [ ] Create real-time UI components with live data streaming
- [ ] Build efficient pagination and filtering for large datasets
- [ ] Implement diff algorithms for comparing large result sets
- [ ] Configure CORS and security headers for web applications
- [ ] Write end-to-end tests using Playwright

---

## Prerequisites

Before starting this milestone, ensure:

- [ ] Milestone 2 completed with all success criteria met
- [ ] Backend running on localhost:8080 with database migrations applied
- [ ] PostgreSQL operational with sample scan data
- [ ] All previous tests passing
- [ ] Node.js 18+ and npm/yarn installed

---

## Tasks

### Backend Tasks

#### 3.1: REST API Controllers

**Estimated time:** 20 hours

**Steps:**
1. Create ScanController with CRUD endpoints (create, list, get, pause, resume, delete)
2. Implement ResultController with pagination and filtering
3. Add TemplateController for template management
4. Create ProxyController for proxy configuration
5. Document all endpoints with Swagger/OpenAPI annotations

**Files to create/modify:**
- `src/main/java/scanner/controller/ScanController.java`
- `src/main/java/scanner/controller/ResultController.java`
- `src/main/java/scanner/controller/TemplateController.java`
- `src/main/java/scanner/controller/ProxyController.java`
- `src/main/java/scanner/dto/request/CreateScanRequest.java`
- `src/main/java/scanner/dto/response/ScanResponse.java`
- `src/test/java/scanner/controller/ScanControllerTest.java`

**Reference:** [[Backend Guide]] - REST API Design

---

#### 3.2: WebSocket Configuration

**Estimated time:** 16 hours

**Steps:**
1. Configure STOMP over SockJS WebSocket endpoint
2. Implement message broker for scan progress broadcasting
3. Create subscription topics (/topic/scans/{scanId}/progress)
4. Add heartbeat and reconnection handling
5. Write integration tests for WebSocket communication

**Files to create/modify:**
- `src/main/java/scanner/config/WebSocketConfig.java`
- `src/main/java/scanner/service/ProgressBroadcastService.java`
- `src/main/java/scanner/dto/ScanProgressMessage.java`
- `src/test/java/scanner/integration/WebSocketIntegrationTest.java`

**Reference:** [[Backend Guide]] - WebSocket Configuration

---

#### 3.3: CORS and Security Headers

**Estimated time:** 8 hours

**Steps:**
1. Configure CORS for frontend origin (http://localhost:5173)
2. Add security headers (CSP, X-Frame-Options, X-Content-Type-Options)
3. Implement rate limiting for API endpoints
4. Add request logging and audit trail
5. Test CORS configuration with browser

**Files to create/modify:**
- `src/main/java/scanner/config/SecurityConfig.java`
- `src/main/java/scanner/config/CorsConfig.java`

**Reference:** [[Backend Guide]] - Web Security

---

#### 3.4: Comparison Algorithm

**Estimated time:** 24 hours

**Steps:**
1. Design diff algorithm for comparing two result sets
2. Implement change detection (new, removed, modified URLs)
3. Optimize for large result sets (50k+ entries)
4. Add categorization of changes (status code changes, size changes)
5. Write comprehensive tests with various comparison scenarios

**Files to create/modify:**
- `src/main/java/scanner/service/ComparisonService.java`
- `src/main/java/scanner/model/ComparisonResult.java`
- `src/main/java/scanner/model/UrlDiff.java`
- `src/test/java/scanner/service/ComparisonServiceTest.java`

**Reference:** [[Backend Guide]] - Comparison Algorithms

---

### Frontend Tasks

#### 3.5: React Project Initialization

**Estimated time:** 12 hours

**Steps:**
1. Create Vite project with React and TypeScript templates
2. Configure ESLint and Prettier for code quality
3. Set up Tailwind CSS and Shadcn UI component library
4. Create project structure (components/, hooks/, services/, types/)
5. Configure environment variables and build scripts

**Files to create/modify:**
- `vite.config.ts`
- `tsconfig.json`
- `tailwind.config.js`
- `.eslintrc.json`
- `src/main.tsx`
- `package.json`

**Reference:** [[Frontend Guide]] - Project Setup

---

#### 3.6: API Client and Type Definitions

**Estimated time:** 16 hours

**Steps:**
1. Create typed API client using fetch or axios
2. Define TypeScript interfaces for all DTOs (Scan, ScanResult, Template, etc.)
3. Implement error handling and retry logic
4. Add request/response interceptors for logging
5. Write unit tests for API client methods

**Files to create/modify:**
- `src/services/api/client.ts`
- `src/services/api/scanApi.ts`
- `src/services/api/resultApi.ts`
- `src/types/models.ts`
- `src/types/api.ts`
- `src/__tests__/services/api/client.test.ts`

**Reference:** [[Frontend Guide]] - API Integration

---

#### 3.7: WebSocket Client

**Estimated time:** 12 hours

**Steps:**
1. Integrate SockJS and STOMP.js for WebSocket connections
2. Create WebSocket service with connection lifecycle management
3. Implement subscription handling for scan progress topics
4. Add auto-reconnection and error recovery
5. Write tests for WebSocket communication

**Files to create/modify:**
- `src/services/websocket/client.ts`
- `src/services/websocket/scanProgressSubscriber.ts`
- `src/__tests__/services/websocket/client.test.ts`

**Reference:** [[Frontend Guide]] - WebSocket Integration

---

#### 3.8: Dashboard and Scan List

**Estimated time:** 20 hours

**Steps:**
1. Create Dashboard layout with navigation and sidebar
2. Implement ScanList component with table display
3. Add status indicators (pending, running, completed, failed)
4. Implement sorting and filtering controls
5. Add action buttons (view, pause, resume, delete)

**Files to create/modify:**
- `src/components/Dashboard.tsx`
- `src/components/ScanList.tsx`
- `src/components/ScanListItem.tsx`
- `src/components/StatusBadge.tsx`

**Reference:** [[Frontend Guide]] - Dashboard Design

---

#### 3.9: Scan Creation Form

**Estimated time:** 20 hours

**Steps:**
1. Create form component with validation using React Hook Form
2. Add input fields (target URL, wordlist, rate limit, timeout, etc.)
3. Implement advanced options (proxy, custom headers, authentication)
4. Add template selection and loading
5. Write validation logic and error display

**Files to create/modify:**
- `src/components/ScanCreationForm.tsx`
- `src/components/FormInput.tsx`
- `src/components/FormSelect.tsx`
- `src/hooks/useScanForm.ts`

**Reference:** [[Frontend Guide]] - Form Handling

---

#### 3.10: Results Table with Pagination

**Estimated time:** 24 hours

**Steps:**
1. Create ResultsTable component with virtualization for performance
2. Implement server-side pagination (1,000 results per page)
3. Add column sorting (URL, status code, size, timestamp)
4. Implement expandable rows for response details
5. Add export functionality (JSON, CSV)

**Files to create/modify:**
- `src/components/ResultsTable.tsx`
- `src/components/ResultRow.tsx`
- `src/components/Pagination.tsx`
- `src/hooks/useResultsPagination.ts`

**Reference:** [[Frontend Guide]] - Data Tables

---

#### 3.11: Real-time Progress Display

**Estimated time:** 16 hours

**Steps:**
1. Create ScanProgressCard component with live updates
2. Implement progress bar with percentage and ETA
3. Add statistics display (total URLs, scanned, found, errors)
4. Integrate WebSocket subscriptions for real-time data
5. Handle multiple concurrent scan monitoring

**Files to create/modify:**
- `src/components/ScanProgressCard.tsx`
- `src/components/ProgressBar.tsx`
- `src/components/ScanStatistics.tsx`
- `src/hooks/useScanProgress.ts`

**Reference:** [[Frontend Guide]] - Real-time Components

---

#### 3.12: Filter Panel

**Estimated time:** 16 hours

**Steps:**
1. Create FilterPanel component with multiple filter types
2. Implement status code filtering (200, 301, 403, etc.)
3. Add response size range filtering
4. Implement URL pattern filtering (regex support)
5. Add clear filters and save filter presets

**Files to create/modify:**
- `src/components/FilterPanel.tsx`
- `src/components/StatusCodeFilter.tsx`
- `src/components/SizeRangeFilter.tsx`
- `src/hooks/useFilters.ts`

**Reference:** [[Frontend Guide]] - Filtering Patterns

---

#### 3.13: Comparison View

**Estimated time:** 20 hours

**Steps:**
1. Create ComparisonView component with side-by-side layout
2. Implement scan selection dropdowns
3. Display diff results (new, removed, modified URLs)
4. Add color coding for change types (green=new, red=removed, yellow=modified)
5. Implement filtering and export for comparison results

**Files to create/modify:**
- `src/components/ComparisonView.tsx`
- `src/components/DiffTable.tsx`
- `src/components/ChangeIndicator.tsx`
- `src/hooks/useComparison.ts`

**Reference:** [[Frontend Guide]] - Comparison UI

---

#### 3.14: Theme Support

**Estimated time:** 8 hours

**Steps:**
1. Implement theme context and provider
2. Add theme toggle component
3. Define dark and light color schemes
4. Apply theme classes throughout application
5. Persist theme preference in localStorage

**Files to create/modify:**
- `src/contexts/ThemeContext.tsx`
- `src/components/ThemeToggle.tsx`
- `src/styles/themes.css`

**Reference:** [[Frontend Guide]] - Theming

---

#### 3.15: End-to-End Testing

**Estimated time:** 16 hours

**Steps:**
1. Set up Playwright for E2E testing
2. Write test scenarios for critical user flows (create scan, view results, compare)
3. Add visual regression tests
4. Configure CI/CD integration for automated E2E tests
5. Create test data fixtures

**Files to create/modify:**
- `playwright.config.ts`
- `e2e/scan-creation.spec.ts`
- `e2e/results-viewing.spec.ts`
- `e2e/comparison.spec.ts`

**Reference:** [[Frontend Guide]] - E2E Testing

---

## Success Criteria

All of the following must be true to consider this milestone complete:

### Backend
- [ ] 15+ REST API endpoints operational and documented
- [ ] WebSocket server broadcasting real-time updates
- [ ] CORS configured correctly for frontend origin
- [ ] Comparison algorithm completes 50k-result diff in <3 seconds
- [ ] All API endpoints return appropriate status codes and error messages

### Frontend
- [ ] Start new scan from UI in <30 seconds
- [ ] Monitor 5+ concurrent scans with real-time progress
- [ ] Filter 50,000 results in <2 seconds
- [ ] Compare two 50k-result scans in <3 seconds
- [ ] Lighthouse performance score ≥90
- [ ] Responsive design works on desktop and tablet
- [ ] Dark/light theme functional

### Integration
- [ ] WebSocket connections stable with auto-reconnect
- [ ] Real-time updates appear within 500ms
- [ ] End-to-end user flows working completely
- [ ] Export functionality produces valid files

### Code Quality
- [ ] All frontend tests passing (≥70% coverage)
- [ ] All backend tests passing (≥80% coverage)
- [ ] E2E tests covering critical user flows
- [ ] No console errors or warnings in production build

---

## Testing Checklist

### Backend Tests (Spring MVC Test)

| Test | Endpoint | Expected | Pass |
|------|----------|----------|------|
| Create scan | POST /api/scans | 201 Created | [ ] |
| List scans | GET /api/scans | 200 OK with array | [ ] |
| Get scan details | GET /api/scans/{id} | 200 OK with scan | [ ] |
| Pause scan | POST /api/scans/{id}/pause | 200 OK | [ ] |
| Resume scan | POST /api/scans/{id}/resume | 200 OK | [ ] |
| Get results | GET /api/scans/{id}/results | 200 OK with pagination | [ ] |
| Compare scans | POST /api/scans/compare | 200 OK with diff | [ ] |
| WebSocket connect | /ws | Connection established | [ ] |
| Progress message | /topic/scans/{id}/progress | Message received | [ ] |

### Frontend Tests (Vitest + React Testing Library)

| Test | Component | Expected | Pass |
|------|-----------|----------|------|
| Render dashboard | Dashboard | Scan list displayed | [ ] |
| Create scan form | ScanCreationForm | Form validation works | [ ] |
| Submit scan | ScanCreationForm | API called with correct data | [ ] |
| Display results | ResultsTable | Paginated results shown | [ ] |
| Filter results | FilterPanel | Filtered data displayed | [ ] |
| Real-time progress | ScanProgressCard | Progress updates live | [ ] |
| Theme toggle | ThemeToggle | Dark/light mode switches | [ ] |

### E2E Tests (Playwright)

| Test | Steps | Expected | Pass |
|------|-------|----------|------|
| Complete scan flow | Create → Monitor → View Results | All steps work | [ ] |
| Filter results | Apply multiple filters | Correct results shown | [ ] |
| Compare scans | Select two scans, view diff | Differences highlighted | [ ] |
| Real-time monitoring | Start scan, watch progress | Updates appear live | [ ] |
| Theme persistence | Toggle theme, reload page | Theme persisted | [ ] |

---

## Common Issues

### CORS Errors in Browser

**Problem:** Frontend cannot connect to backend due to CORS policy violations.
**Solution:** Verify CORS configuration in SecurityConfig allows frontend origin (http://localhost:5173). Check for preflight OPTIONS requests. Ensure credentials flag matches backend.

### WebSocket Connection Fails

**Problem:** WebSocket connection to /ws endpoint fails with 404 or handshake errors.
**Solution:** Verify WebSocketConfig registered properly. Check SockJS fallback enabled. Ensure STOMP broker configured. Test with WebSocket client tools.

### Performance Degradation with Large Result Sets

**Problem:** UI freezes when rendering 50k+ results.
**Solution:** Implement virtual scrolling or windowing (react-window). Use server-side pagination. Optimize React renders with useMemo/useCallback. Profile with React DevTools.

### Real-time Updates Not Appearing

**Problem:** WebSocket messages sent but UI not updating.
**Solution:** Verify subscription topic matches server messages. Check state update in subscription callback. Ensure component re-renders on state change. Add logging to debug message flow.

---

## Resources

### Documentation
- [[Backend Guide]] - REST API, WebSocket, Comparison
- [[Frontend Guide]] - React, TypeScript, Real-time UI
- [[API Reference]] - Complete API Documentation
- [[Design System]] - UI Components and Patterns

### External References
- [React 18 Documentation](https://react.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Vite Guide](https://vitejs.dev/guide/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Shadcn UI Components](https://ui.shadcn.com/)
- [Spring WebSocket Guide](https://spring.io/guides/gs/messaging-stomp-websocket/)
- [STOMP.js Documentation](https://stomp-js.github.io/stomp-websocket/)
- [Playwright Testing](https://playwright.dev/)

---

## Related Issues

| Issue | Title | Status |
|-------|-------|--------|
| See [[MILESTONE-03-web-ui]] | Web UI Tracking Issue | In Progress |

---

## Completion

When all success criteria are met:

1. [ ] All backend tests passing (≥80% coverage)
2. [ ] All frontend tests passing (≥70% coverage)
3. [ ] E2E tests covering critical flows
4. [ ] Lighthouse performance score ≥90
5. [ ] Code committed with meaningful messages
6. [ ] GitHub milestone issue updated/closed
7. [ ] Ready for Phase 4 (Advanced Features)

**Next:** [[Milestone 4: Advanced Features]]

---

**Related Pages:** [[Learning Plan]] | [[Home]]
**Last Updated:** 2026-02-21T21:19:27Z
