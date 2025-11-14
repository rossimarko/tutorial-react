# Module 11: Performance & Code Splitting

[← Previous: Testing](./10-testing.md) | [Back to README](./README.md) | [Next: Error Handling →](./12-error-handling-security.md)

## Overview
Master performance optimization: React.lazy, Suspense, code splitting, bundle optimization, and virtual scrolling.

---

## 1. React.lazy & Suspense

Lazy load components to reduce initial bundle size.

```typescript
import { lazy, Suspense } from 'react';

// Lazy load component
const Dashboard = lazy(() => import('./pages/Dashboard'));
const Settings = lazy(() => import('./pages/Settings'));

export function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/settings" element={<Settings />} />
      </Routes>
    </Suspense>
  );
}
```

### Custom Loading Component

```typescript
function LoadingSpinner() {
  return (
    <div className="spinner">
      <div className="loader"></div>
      <p>Loading...</p>
    </div>
  );
}

<Suspense fallback={<LoadingSpinner />}>
  <LazyComponent />
</Suspense>
```

---

## 2. Code Splitting Strategies

### Route-Based Splitting

```typescript
const HomePage = lazy(() => import('./pages/HomePage'));
const AboutPage = lazy(() => import('./pages/AboutPage'));
const UserPage = lazy(() => import('./pages/UserPage'));

<Routes>
  <Route path="/" element={<Suspense fallback={<Loading />}><HomePage /></Suspense>} />
  <Route path="/about" element={<Suspense fallback={<Loading />}><AboutPage /></Suspense>} />
  <Route path="/users/:id" element={<Suspense fallback={<Loading />}><UserPage /></Suspense>} />
</Routes>
```

### Component-Based Splitting

```typescript
const HeavyChart = lazy(() => import('./components/HeavyChart'));

export function Dashboard() {
  const [showChart, setShowChart] = useState(false);

  return (
    <div>
      <button onClick={() => setShowChart(true)}>Show Chart</button>
      {showChart && (
        <Suspense fallback={<div>Loading chart...</div>}>
          <HeavyChart />
        </Suspense>
      )}
    </div>
  );
}
```

---

## 3. React.memo Optimization

```typescript
// Expensive component
const ExpensiveList = React.memo(function ExpensiveList({ items }: Props) {
  console.log('ExpensiveList rendered');
  return (
    <ul>
      {items.map(item => <li key={item.id}>{item.name}</li>)}
    </ul>
  );
});

// Only re-renders when items change, not when parent re-renders
```

---

## 4. useMemo & useCallback

```typescript
export function DataDashboard({ data }: { data: number[] }) {
  // Memoize expensive calculation
  const statistics = useMemo(() => {
    console.log('Calculating statistics');
    return {
      sum: data.reduce((a, b) => a + b, 0),
      avg: data.reduce((a, b) => a + b, 0) / data.length,
      max: Math.max(...data),
      min: Math.min(...data),
    };
  }, [data]); // Only recalculate when data changes

  // Memoize callback
  const handleFilter = useCallback((threshold: number) => {
    return data.filter(v => v > threshold);
  }, [data]);

  return <div>Avg: {statistics.avg}</div>;
}
```

---

## 5. Virtual Scrolling

For large lists, render only visible items.

```bash
npm install react-window
```

```typescript
import { FixedSizeList } from 'react-window';

interface ItemData {
  id: number;
  name: string;
}

export function VirtualizedList({ items }: { items: ItemData[] }) {
  const Row = ({ index, style }: any) => (
    <div style={style}>
      {items[index].name}
    </div>
  );

  return (
    <FixedSizeList
      height={600}
      itemCount={items.length}
      itemSize={50}
      width="100%"
    >
      {Row}
    </FixedSizeList>
  );
}
```

---

## 6. Bundle Analysis

Analyze bundle size to identify optimization opportunities.

```bash
npm install -D vite-plugin-bundle-visualizer
```

**vite.config.ts:**
```typescript
import { visualizer } from 'vite-plugin-bundle-visualizer';

export default defineConfig({
  plugins: [
    react(),
    visualizer({ open: true }),
  ],
});
```

---

## 7. Image Optimization

```typescript
// Lazy load images
<img
  src="/large-image.jpg"
  loading="lazy"
  alt="Description"
/>

// Use modern formats
<picture>
  <source srcSet="/image.avif" type="image/avif" />
  <source srcSet="/image.webp" type="image/webp" />
  <img src="/image.jpg" alt="Fallback" />
</picture>
```

---

## 8. Performance Best Practices

1. **Lazy load routes and heavy components**
2. **Use React.memo for expensive components**
3. **Memoize calculations with useMemo**
4. **Stabilize callbacks with useCallback**
5. **Virtual scrolling for large lists**
6. **Code split by route**
7. **Use React DevTools Profiler**
8. **Optimize images (lazy loading, modern formats)**
9. **Tree shake unused code**
10. **Use production build for deployment**

---

## Summary

**Code Splitting:**
- `React.lazy` + `Suspense` for lazy loading
- Route-based and component-based splitting

**Memoization:**
- `React.memo` for components
- `useMemo` for values
- `useCallback` for functions

**Large Lists:**
- Virtual scrolling with react-window

**Tools:**
- React DevTools Profiler
- Bundle analyzer

**Next:** Learn [Error Handling & Security →](./12-error-handling-security.md)

---

[← Previous: Testing](./10-testing.md) | [Back to README](./README.md) | [Next: Error Handling →](./12-error-handling-security.md)
