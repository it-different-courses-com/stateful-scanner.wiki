# StatefulScanner Frontend Development Guide

> Complete guide to developing the React frontend for StatefulScanner with TypeScript, real-time updates, and modern UI patterns

---

## Table of Contents

- [Overview](#overview)
- [Technology Stack](#technology-stack)
- [Project Setup](#project-setup)
- [Project Structure](#project-structure)
- [Component Architecture](#component-architecture)
- [State Management with Zustand](#state-management-with-zustand)
- [Server State with TanStack Query](#server-state-with-tanstack-query)
- [WebSocket Integration](#websocket-integration)
- [Styling with Tailwind & Shadcn UI](#styling-with-tailwind--shadcn-ui)
- [Routing with React Router](#routing-with-react-router)
- [Forms and Validation](#forms-and-validation)
- [Real-Time Updates Pattern](#real-time-updates-pattern)
- [Testing Frontend Components](#testing-frontend-components)
- [Performance Optimization](#performance-optimization)
- [Common Patterns](#common-patterns)

---

## Overview

The StatefulScanner frontend is a **React 18+ Single Page Application (SPA)** built with:
- **TypeScript** for type safety
- **Vite** for fast development and builds
- **Zustand** for lightweight global state
- **TanStack Query** for server state management
- **STOMP.js** for WebSocket real-time updates
- **Shadcn UI + Tailwind CSS** for beautiful, accessible components

**Architecture Pattern:** The frontend follows a **component-driven architecture** with clear separation between UI components, business logic (hooks), and API communication.

---

## Technology Stack

| Category | Technology | Version | Purpose |
|----------|-----------|---------|---------|
| **Framework** | React | 18.2+ | UI library |
| **Language** | TypeScript | 5.3+ | Type safety |
| **Build Tool** | Vite | 5.0+ | Dev server, bundler |
| **State Management** | Zustand | 4.4+ | Global client state |
| **Server State** | TanStack Query | 5.17+ | API data fetching, caching |
| **WebSocket** | STOMP.js | 7.0+ | Real-time communication |
| **UI Library** | Shadcn UI | Latest | Component library |
| **Styling** | Tailwind CSS | 3.4+ | Utility-first CSS |
| **Routing** | React Router | 6.21+ | Client-side routing |
| **Forms** | React Hook Form | 7.49+ | Form state management |
| **Validation** | Zod | 3.22+ | Schema validation |
| **Icons** | Lucide React | 0.303+ | Icon library |
| **HTTP Client** | Axios | 1.6+ | API requests |

---

## Project Setup

### Initialize Project

```bash
# Create Vite project with React + TypeScript
npm create vite@latest statefulscanner-frontend -- --template react-ts
cd statefulscanner-frontend

# Install core dependencies
npm install zustand @tanstack/react-query axios react-router-dom
npm install @stomp/stompjs sockjs-client
npm install react-hook-form zod @hookform/resolvers
npm install lucide-react

# Install Tailwind CSS
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# Install Shadcn UI (setup)
npx shadcn-ui@latest init
```

### Configure Tailwind CSS

**tailwind.config.js:**

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

**src/index.css:**

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### TypeScript Configuration

**tsconfig.json:**

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

---

## Project Structure

```
frontend/
├── public/
│   └── vite.svg
├── src/
│   ├── api/
│   │   ├── axios.ts                 # Axios instance configuration
│   │   ├── scans.ts                 # Scan API endpoints
│   │   ├── results.ts               # Result API endpoints
│   │   └── types.ts                 # API type definitions
│   ├── components/
│   │   ├── ui/                      # Shadcn UI components
│   │   │   ├── button.tsx
│   │   │   ├── card.tsx
│   │   │   ├── table.tsx
│   │   │   └── ...
│   │   ├── scans/
│   │   │   ├── ScanCard.tsx
│   │   │   ├── ScanList.tsx
│   │   │   ├── ScanForm.tsx
│   │   │   └── ScanProgress.tsx
│   │   ├── results/
│   │   │   ├── ResultsTable.tsx
│   │   │   └── ResultFilters.tsx
│   │   └── layout/
│   │       ├── Header.tsx
│   │       ├── Sidebar.tsx
│   │       └── Layout.tsx
│   ├── hooks/
│   │   ├── useScans.ts              # TanStack Query hooks for scans
│   │   ├── useResults.ts            # TanStack Query hooks for results
│   │   ├── useWebSocket.ts          # WebSocket connection hook
│   │   └── useScanProgress.ts       # Real-time progress hook
│   ├── pages/
│   │   ├── DashboardPage.tsx
│   │   ├── ScanDetailPage.tsx
│   │   ├── ComparisonPage.tsx
│   │   └── SettingsPage.tsx
│   ├── stores/
│   │   ├── scanStore.ts             # Zustand scan state
│   │   └── uiStore.ts               # Zustand UI state
│   ├── types/
│   │   ├── scan.ts                  # Scan type definitions
│   │   ├── result.ts                # Result type definitions
│   │   └── websocket.ts             # WebSocket event types
│   ├── utils/
│   │   ├── formatters.ts            # Date, number formatters
│   │   └── validators.ts            # Zod schemas
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── package.json
├── tsconfig.json
├── vite.config.ts
└── tailwind.config.js
```

---

## Component Architecture

### Component Hierarchy

```
App
├── Layout
│   ├── Header (navigation, user menu - future)
│   ├── Sidebar (quick actions)
│   └── Main Content Area
├── Routes
│   ├── DashboardPage
│   │   ├── ScanList
│   │   │   └── ScanCard (×N)
│   │   │       ├── ScanProgress (WebSocket)
│   │   │       └── ScanActions
│   │   └── CreateScanButton
│   ├── ScanDetailPage
│   │   ├── ScanHeader
│   │   ├── ProgressChart (WebSocket updates)
│   │   ├── ResultsTable
│   │   │   ├── ResultRow (×N)
│   │   │   └── Pagination
│   │   └── ScanActions (pause, resume, stop, delete)
│   ├── ComparisonPage
│   │   ├── ScanSelector (choose two scans)
│   │   ├── DiffView
│   │   │   ├── NewResults
│   │   │   ├── RemovedResults
│   │   │   └── ModifiedResults
│   │   └── ExportButton
│   └── SettingsPage
│       ├── ProxyManagement
│       ├── TemplateManagement
│       └── WordlistManagement
```

### Example Component: ScanCard

**components/scans/ScanCard.tsx:**

```tsx
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card';
import { Badge } from '@/components/ui/badge';
import { Button } from '@/components/ui/button';
import { Play, Pause, Square } from 'lucide-react';
import { Scan, ScanStatus } from '@/types/scan';
import { useScanProgress } from '@/hooks/useScanProgress';

interface ScanCardProps {
  scan: Scan;
  onPause: (id: number) => void;
  onResume: (id: number) => void;
  onStop: (id: number) => void;
}

export function ScanCard({ scan, onPause, onResume, onStop }: ScanCardProps) {
  const { progress } = useScanProgress(scan.id);

  const statusColor = {
    [ScanStatus.RUNNING]: 'bg-green-500',
    [ScanStatus.PAUSED]: 'bg-yellow-500',
    [ScanStatus.COMPLETED]: 'bg-blue-500',
    [ScanStatus.FAILED]: 'bg-red-500',
  }[scan.status];

  return (
    <Card>
      <CardHeader>
        <CardTitle className="flex items-center justify-between">
          <span className="truncate">{scan.targetUrl}</span>
          <Badge className={statusColor}>{scan.status}</Badge>
        </CardTitle>
      </CardHeader>
      <CardContent>
        <div className="space-y-2">
          {/* Progress Bar */}
          {scan.status === ScanStatus.RUNNING && progress && (
            <div>
              <div className="flex justify-between text-sm text-gray-600 mb-1">
                <span>{progress.progressPercent.toFixed(1)}%</span>
                <span>{progress.requestsPerSecond.toFixed(0)} req/s</span>
              </div>
              <div className="w-full bg-gray-200 rounded-full h-2">
                <div
                  className="bg-blue-600 h-2 rounded-full transition-all duration-300"
                  style={{ width: `${progress.progressPercent}%` }}
                />
              </div>
            </div>
          )}

          {/* Stats */}
          <div className="grid grid-cols-3 gap-2 text-sm">
            <div>
              <div className="text-gray-500">Total</div>
              <div className="font-semibold">{scan.totalRequests}</div>
            </div>
            <div>
              <div className="text-gray-500">Success</div>
              <div className="font-semibold text-green-600">{scan.successfulRequests}</div>
            </div>
            <div>
              <div className="text-gray-500">Failed</div>
              <div className="font-semibold text-red-600">{scan.failedRequests}</div>
            </div>
          </div>

          {/* Actions */}
          <div className="flex gap-2 pt-2">
            {scan.status === ScanStatus.RUNNING && (
              <>
                <Button size="sm" variant="outline" onClick={() => onPause(scan.id)}>
                  <Pause className="h-4 w-4 mr-1" /> Pause
                </Button>
                <Button size="sm" variant="destructive" onClick={() => onStop(scan.id)}>
                  <Square className="h-4 w-4 mr-1" /> Stop
                </Button>
              </>
            )}
            {scan.status === ScanStatus.PAUSED && (
              <Button size="sm" onClick={() => onResume(scan.id)}>
                <Play className="h-4 w-4 mr-1" /> Resume
              </Button>
            )}
          </div>
        </div>
      </CardContent>
    </Card>
  );
}
```

---

## State Management with Zustand

**stores/scanStore.ts:**

```typescript
import { create } from 'zustand';
import { Scan, ScanProgress } from '@/types/scan';

interface ScanStore {
  // State
  scans: Scan[];
  activeProgress: Map<number, ScanProgress>;
  selectedScanId: number | null;

  // Actions
  setScans: (scans: Scan[]) => void;
  addScan: (scan: Scan) => void;
  updateScan: (id: number, updates: Partial<Scan>) => void;
  updateProgress: (scanId: number, progress: ScanProgress) => void;
  setSelectedScan: (id: number | null) => void;
}

export const useScanStore = create<ScanStore>((set) => ({
  scans: [],
  activeProgress: new Map(),
  selectedScanId: null,

  setScans: (scans) => set({ scans }),

  addScan: (scan) => set((state) => ({
    scans: [scan, ...state.scans],
  })),

  updateScan: (id, updates) => set((state) => ({
    scans: state.scans.map((scan) =>
      scan.id === id ? { ...scan, ...updates } : scan
    ),
  })),

  updateProgress: (scanId, progress) => set((state) => {
    const newProgress = new Map(state.activeProgress);
    newProgress.set(scanId, progress);
    return { activeProgress: newProgress };
  }),

  setSelectedScan: (id) => set({ selectedScanId: id }),
}));
```

**Why Zustand?**
- ✅ **Minimal boilerplate** compared to Redux
- ✅ **No Provider wrapper** needed
- ✅ **TypeScript-friendly** with great inference
- ✅ **Devtools support** for debugging
- ✅ **Small bundle size** (~1KB)

---

## Server State with TanStack Query

**hooks/useScans.ts:**

```typescript
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { scansApi } from '@/api/scans';
import { Scan, CreateScanRequest } from '@/types/scan';

export function useScans(status?: string) {
  return useQuery({
    queryKey: ['scans', status],
    queryFn: () => scansApi.getAll({ status }),
    refetchInterval: 5000, // Refetch every 5 seconds
  });
}

export function useScan(id: number) {
  return useQuery({
    queryKey: ['scans', id],
    queryFn: () => scansApi.getById(id),
    enabled: !!id, // Only run if id is truthy
  });
}

export function useCreateScan() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (data: CreateScanRequest) => scansApi.create(data),
    onSuccess: (newScan) => {
      // Update cache with new scan
      queryClient.setQueryData(['scans'], (old: Scan[] = []) => [newScan, ...old]);
      // Invalidate queries to refetch
      queryClient.invalidateQueries({ queryKey: ['scans'] });
    },
  });
}

export function usePauseScan() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (id: number) => scansApi.pause(id),
    onSuccess: (updatedScan) => {
      // Optimistically update cache
      queryClient.setQueryData(['scans', updatedScan.id], updatedScan);
      queryClient.invalidateQueries({ queryKey: ['scans'] });
    },
  });
}
```

**Query Client Setup (main.tsx):**

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5000,
      refetchOnWindowFocus: false,
    },
  },
});

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  </React.StrictMode>
);
```

---

## WebSocket Integration

**hooks/useWebSocket.ts:**

```typescript
import { useEffect, useRef } from 'use';
import { Client, IMessage } from '@stomp/stompjs';
import SockJS from 'sockjs-client';

interface UseWebSocketOptions {
  url: string;
  onConnect?: () => void;
  onDisconnect?: () => void;
  onError?: (error: Error) => void;
}

export function useWebSocket({ url, onConnect, onDisconnect, onError }: UseWebSocketOptions) {
  const clientRef = useRef<Client | null>(null);

  useEffect(() => {
    const client = new Client({
      webSocketFactory: () => new SockJS(url),
      reconnectDelay: 5000,
      heartbeatIncoming: 4000,
      heartbeatOutgoing: 4000,
      onConnect: () => {
        console.log('WebSocket connected');
        onConnect?.();
      },
      onDisconnect: () => {
        console.log('WebSocket disconnected');
        onDisconnect?.();
      },
      onStompError: (frame) => {
        console.error('STOMP error:', frame);
        onError?.(new Error(frame.headers['message']));
      },
    });

    client.activate();
    clientRef.current = client;

    return () => {
      client.deactivate();
    };
  }, [url, onConnect, onDisconnect, onError]);

  const subscribe = (destination: string, callback: (message: IMessage) => void) => {
    if (!clientRef.current?.connected) {
      console.warn('WebSocket not connected, cannot subscribe');
      return () => {};
    }

    const subscription = clientRef.current.subscribe(destination, callback);
    return () => subscription.unsubscribe();
  };

  return { subscribe };
}
```

**hooks/useScanProgress.ts (Real-Time Progress):**

```typescript
import { useEffect } from 'react';
import { useWebSocket } from './useWebSocket';
import { useScanStore } from '@/stores/scanStore';
import { ScanProgress } from '@/types/websocket';

export function useScanProgress(scanId: number) {
  const { subscribe } = useWebSocket({
    url: 'http://localhost:8080/ws',
  });

  const { activeProgress, updateProgress } = useScanStore();

  useEffect(() => {
    const unsubscribe = subscribe(`/topic/scans/${scanId}/progress`, (message) => {
      const progress: ScanProgress = JSON.parse(message.body);
      updateProgress(scanId, progress);
    });

    return unsubscribe;
  }, [scanId, subscribe, updateProgress]);

  return {
    progress: activeProgress.get(scanId),
  };
}
```

**Usage in Component:**

```tsx
function ScanDashboard({ scanId }: { scanId: number }) {
  const { progress } = useScanProgress(scanId);

  if (!progress) return <div>Loading...</div>;

  return (
    <div>
      <h2>Scan Progress</h2>
      <progress value={progress.progressPercent} max={100} />
      <p>{progress.requestsPerSecond.toFixed(0)} req/sec</p>
    </div>
  );
}
```

---

## Styling with Tailwind & Shadcn UI

**Install Shadcn UI Components:**

```bash
# Install individual components as needed
npx shadcn-ui@latest add button
npx shadcn-ui@latest add card
npx shadcn-ui@latest add table
npx shadcn-ui@latest add dialog
npx shadcn-ui@latest add badge
npx shadcn-ui@latest add dropdown-menu
```

**Using Shadcn UI Components:**

```tsx
import { Button } from '@/components/ui/button';
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card';
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from '@/components/ui/table';

function ResultsTable({ results }: { results: Result[] }) {
  return (
    <Card>
      <CardHeader>
        <CardTitle>Scan Results</CardTitle>
      </CardHeader>
      <CardContent>
        <Table>
          <TableHeader>
            <TableRow>
              <TableHead>URL</TableHead>
              <TableHead>Status</TableHead>
              <TableHead>Size</TableHead>
            </TableRow>
          </TableHeader>
          <TableBody>
            {results.map((result) => (
              <TableRow key={result.id}>
                <TableCell>{result.url}</TableCell>
                <TableCell>{result.statusCode}</TableCell>
                <TableCell>{formatBytes(result.responseSize)}</TableCell>
              </TableRow>
            ))}
          </TableBody>
        </Table>
      </CardContent>
    </Card>
  );
}
```

---

## Routing with React Router

**App.tsx:**

```tsx
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom';
import { Layout } from '@/components/layout/Layout';
import { DashboardPage } from '@/pages/DashboardPage';
import { ScanDetailPage } from '@/pages/ScanDetailPage';
import { ComparisonPage } from '@/pages/ComparisonPage';
import { SettingsPage } from '@/pages/SettingsPage';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Layout />}>
          <Route index element={<Navigate to="/dashboard" replace />} />
          <Route path="dashboard" element={<DashboardPage />} />
          <Route path="scans/:id" element={<ScanDetailPage />} />
          <Route path="comparison" element={<ComparisonPage />} />
          <Route path="settings" element={<SettingsPage />} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

**Layout with Nested Routes:**

```tsx
import { Outlet } from 'react-router-dom';
import { Header } from './Header';
import { Sidebar } from './Sidebar';

export function Layout() {
  return (
    <div className="flex h-screen">
      <Sidebar />
      <div className="flex-1 flex flex-col">
        <Header />
        <main className="flex-1 overflow-auto p-6">
          <Outlet />
        </main>
      </div>
    </div>
  );
}
```

**Navigation:**

```tsx
import { Link, useNavigate } from 'react-router-dom';

function ScanCard({ scan }: { scan: Scan }) {
  const navigate = useNavigate();

  return (
    <Card onClick={() => navigate(`/scans/${scan.id}`)}>
      {/* ... */}
    </Card>
  );
}
```

---

## Forms and Validation

**Zod Schema (utils/validators.ts):**

```typescript
import { z } from 'zod';

export const createScanSchema = z.object({
  targetUrl: z.string()
    .url('Must be a valid URL')
    .regex(/^https?:\/\//, 'Must start with http:// or https://'),

  wordlistId: z.string().min(1, 'Wordlist is required'),

  config: z.object({
    concurrency: z.object({
      workers: z.number().min(1).max(10000),
      requestsPerSecond: z.number().min(1).max(10000),
    }),
    proxy: z.object({
      enabled: z.boolean(),
      rotationStrategy: z.enum(['PER_REQUEST', 'ON_ERROR', 'TIME_BASED']),
    }).optional(),
  }),
});

export type CreateScanFormData = z.infer<typeof createScanSchema>;
```

**Form Component (React Hook Form + Zod):**

```tsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { createScanSchema, CreateScanFormData } from '@/utils/validators';
import { useCreateScan } from '@/hooks/useScans';

export function ScanForm() {
  const createScan = useCreateScan();

  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<CreateScanFormData>({
    resolver: zodResolver(createScanSchema),
    defaultValues: {
      config: {
        concurrency: {
          workers: 50,
          requestsPerSecond: 100,
        },
      },
    },
  });

  const onSubmit = async (data: CreateScanFormData) => {
    try {
      await createScan.mutateAsync(data);
      // Success: redirect or show notification
    } catch (error) {
      // Handle error
      console.error('Failed to create scan:', error);
    }
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      <div>
        <label className="block text-sm font-medium mb-1">Target URL</label>
        <input
          {...register('targetUrl')}
          type="text"
          className="w-full border rounded px-3 py-2"
          placeholder="https://example.com"
        />
        {errors.targetUrl && (
          <p className="text-red-500 text-sm mt-1">{errors.targetUrl.message}</p>
        )}
      </div>

      <div>
        <label className="block text-sm font-medium mb-1">Concurrent Workers</label>
        <input
          {...register('config.concurrency.workers', { valueAsNumber: true })}
          type="number"
          className="w-full border rounded px-3 py-2"
        />
        {errors.config?.concurrency?.workers && (
          <p className="text-red-500 text-sm mt-1">
            {errors.config.concurrency.workers.message}
          </p>
        )}
      </div>

      <Button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Creating...' : 'Create Scan'}
      </Button>
    </form>
  );
}
```

---

## Real-Time Updates Pattern

**Complete Real-Time Dashboard:**

```tsx
import { useScans } from '@/hooks/useScans';
import { useScanProgress } from '@/hooks/useScanProgress';
import { ScanCard } from '@/components/scans/ScanCard';
import { ScanStatus } from '@/types/scan';

export function DashboardPage() {
  const { data: scans, isLoading } = useScans();

  if (isLoading) return <div>Loading scans...</div>;

  const runningScans = scans?.filter((s) => s.status === ScanStatus.RUNNING) || [];
  const completedScans = scans?.filter((s) => s.status === ScanStatus.COMPLETED) || [];

  return (
    <div className="space-y-6">
      <h1 className="text-3xl font-bold">Dashboard</h1>

      {/* Active Scans */}
      <section>
        <h2 className="text-xl font-semibold mb-4">Active Scans</h2>
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
          {runningScans.map((scan) => (
            <ScanCardWithProgress key={scan.id} scan={scan} />
          ))}
        </div>
      </section>

      {/* Completed Scans */}
      <section>
        <h2 className="text-xl font-semibold mb-4">Completed Scans</h2>
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
          {completedScans.map((scan) => (
            <ScanCard key={scan.id} scan={scan} />
          ))}
        </div>
      </section>
    </div>
  );
}

// Wrapper component that connects WebSocket progress
function ScanCardWithProgress({ scan }: { scan: Scan }) {
  useScanProgress(scan.id); // Subscribe to WebSocket updates
  return <ScanCard scan={scan} />;
}
```

---

## Testing Frontend Components

**Install Testing Dependencies:**

```bash
npm install -D vitest @testing-library/react @testing-library/user-event jsdom
```

**Example Test (ScanCard.test.tsx):**

```tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { ScanCard } from './ScanCard';
import { Scan, ScanStatus } from '@/types/scan';

const mockScan: Scan = {
  id: 1,
  targetUrl: 'https://example.com',
  status: ScanStatus.RUNNING,
  totalRequests: 1000,
  successfulRequests: 500,
  failedRequests: 10,
  progressPercent: 51.0,
};

describe('ScanCard', () => {
  it('renders scan information correctly', () => {
    render(<ScanCard scan={mockScan} onPause={vi.fn()} onResume={vi.fn()} onStop={vi.fn()} />);

    expect(screen.getByText('https://example.com')).toBeInTheDocument();
    expect(screen.getByText('RUNNING')).toBeInTheDocument();
    expect(screen.getByText('1000')).toBeInTheDocument(); // Total
    expect(screen.getByText('500')).toBeInTheDocument(); // Success
  });

  it('calls onPause when pause button clicked', async () => {
    const onPause = vi.fn();
    render(<ScanCard scan={mockScan} onPause={onPause} onResume={vi.fn()} onStop={vi.fn()} />);

    const pauseButton = screen.getByRole('button', { name: /pause/i });
    await userEvent.click(pauseButton);

    expect(onPause).toHaveBeenCalledWith(1);
  });
});
```

---

## Performance Optimization

**1. Code Splitting (Lazy Loading):**

```tsx
import { lazy, Suspense } from 'react';

const ComparisonPage = lazy(() => import('@/pages/ComparisonPage'));
const SettingsPage = lazy(() => import('@/pages/SettingsPage'));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <Routes>
        <Route path="/comparison" element={<ComparisonPage />} />
        <Route path="/settings" element={<SettingsPage />} />
      </Routes>
    </Suspense>
  );
}
```

**2. Memoization (React.memo, useMemo, useCallback):**

```tsx
import { memo, useMemo, useCallback } from 'react';

// Memoize component to prevent re-renders
export const ScanCard = memo(({ scan, onPause }: ScanCardProps) => {
  // Expensive computation
  const stats = useMemo(() => calculateStats(scan), [scan]);

  // Memoize callback to prevent child re-renders
  const handlePause = useCallback(() => {
    onPause(scan.id);
  }, [scan.id, onPause]);

  return <Card>{/* ... */}</Card>;
});
```

**3. Virtual Scrolling (Large Lists):**

```bash
npm install @tanstack/react-virtual
```

```tsx
import { useVirtualizer } from '@tanstack/react-virtual';

function ResultsList({ results }: { results: Result[] }) {
  const parentRef = useRef<HTMLDivElement>(null);

  const virtualizer = useVirtualizer({
    count: results.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 50, // Row height
  });

  return (
    <div ref={parentRef} style={{ height: '600px', overflow: 'auto' }}>
      <div style={{ height: `${virtualizer.getTotalSize()}px`, position: 'relative' }}>
        {virtualizer.getVirtualItems().map((item) => (
          <div
            key={item.key}
            style={{
              position: 'absolute',
              top: 0,
              left: 0,
              width: '100%',
              height: `${item.size}px`,
              transform: `translateY(${item.start}px)`,
            }}
          >
            <ResultRow result={results[item.index]} />
          </div>
        ))}
      </div>
    </div>
  );
}
```

---

## Common Patterns

### Error Boundary

```tsx
import { Component, ReactNode } from 'react';

interface Props {
  children: ReactNode;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

export class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="p-6 bg-red-50 border border-red-200 rounded">
          <h2 className="text-red-800 font-semibold">Something went wrong</h2>
          <p className="text-red-600">{this.state.error?.message}</p>
        </div>
      );
    }

    return this.props.children;
  }
}
```

### Loading States

```tsx
function ScanList() {
  const { data: scans, isLoading, error } = useScans();

  if (isLoading) {
    return <div>Loading scans...</div>;
  }

  if (error) {
    return <div>Error loading scans: {error.message}</div>;
  }

  if (!scans || scans.length === 0) {
    return <div>No scans found</div>;
  }

  return (
    <div>
      {scans.map((scan) => (
        <ScanCard key={scan.id} scan={scan} />
      ))}
    </div>
  );
}
```

---

## Related Pages

- [Architecture](Architecture.md) - System architecture
- [Backend Guide](Backend-Guide.md) - Backend development patterns
- [API Reference](API-Reference.md) - Complete API documentation
- [Requirements](Requirements.md) - System requirements

---

**Last Updated:** 2026-02-22
**Maintained By:** StatefulScanner Frontend Team
