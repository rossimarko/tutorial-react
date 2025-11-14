# Module 8: Routing

[ê Previous: Data Fetching](./07-data-fetching.md) | [Back to README](./README.md) | [Next: Component Patterns í](./09-component-patterns.md)

## Overview
Master React Router v6 for client-side routing, including route definition, navigation, parameters, lazy loading, and protected routes. Compare with Angular Router.

---

## 1. Installation & Setup

```bash
npm install react-router-dom
```

### Basic Router Setup

```typescript
// main.tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { BrowserRouter } from 'react-router-dom';
import { App } from './App';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>
);
```

### Define Routes

```typescript
// App.tsx
import { Routes, Route } from 'react-router-dom';
import { HomePage } from './pages/HomePage';
import { AboutPage } from './pages/AboutPage';
import { UserPage } from './pages/UserPage';
import { NotFoundPage } from './pages/NotFoundPage';

export function App() {
  return (
    <Routes>
      <Route path="/" element={<HomePage />} />
      <Route path="/about" element={<AboutPage />} />
      <Route path="/users/:id" element={<UserPage />} />
      <Route path="*" element={<NotFoundPage />} />
    </Routes>
  );
}
```

**Angular Comparison:**

```typescript
// Angular routing module
const routes: Routes = [
  { path: '', component: HomeComponent },
  { path: 'about', component: AboutComponent },
  { path: 'users/:id', component: UserComponent },
  { path: '**', component: NotFoundComponent },
];

// React Router
<Routes>
  <Route path="/" element={<HomePage />} />
  <Route path="/about" element={<AboutPage />} />
  <Route path="/users/:id" element={<UserPage />} />
  <Route path="*" element={<NotFoundPage />} />
</Routes>
```

---

## 2. Navigation

### Link Component

```typescript
import { Link } from 'react-router-dom';

export function Navigation() {
  return (
    <nav>
      <Link to="/">Home</Link>
      <Link to="/about">About</Link>
      <Link to="/users/123">User 123</Link>

      {/* With state */}
      <Link to="/profile" state={{ from: 'navigation' }}>
        Profile
      </Link>

      {/* Replace history */}
      <Link to="/login" replace>
        Login
      </Link>
    </nav>
  );
}
```

### NavLink (Active Styling)

```typescript
import { NavLink } from 'react-router-dom';

export function Navigation() {
  return (
    <nav>
      <NavLink
        to="/"
        className={({ isActive }) => (isActive ? 'active' : '')}
      >
        Home
      </NavLink>

      <NavLink
        to="/about"
        style={({ isActive }) => ({
          color: isActive ? 'red' : 'black',
        })}
      >
        About
      </NavLink>
    </nav>
  );
}
```

### Programmatic Navigation

```typescript
import { useNavigate } from 'react-router-dom';

export function LoginForm() {
  const navigate = useNavigate();

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    await login();

    // Navigate to home
    navigate('/');

    // Navigate with state
    navigate('/profile', { state: { fromLogin: true } });

    // Navigate back
    navigate(-1);

    // Replace current entry
    navigate('/dashboard', { replace: true });
  };

  return <form onSubmit={handleSubmit}>{/* ... */}</form>;
}
```

**Angular Comparison:**

```typescript
// Angular
constructor(private router: Router) {}

navigateToHome() {
  this.router.navigate(['/']);
  this.router.navigate(['/profile'], { state: { fromLogin: true } });
}

// React
const navigate = useNavigate();
navigate('/');
navigate('/profile', { state: { fromLogin: true } });
```

---

## 3. Route Parameters

### URL Parameters

```typescript
import { useParams } from 'react-router-dom';

// Route: /users/:userId/posts/:postId
export function PostDetail() {
  const { userId, postId } = useParams<{ userId: string; postId: string }>();

  return (
    <div>
      <h1>User: {userId}</h1>
      <p>Post: {postId}</p>
    </div>
  );
}
```

### Query Parameters

```typescript
import { useSearchParams } from 'react-router-dom';

// URL: /search?q=react&page=2
export function SearchPage() {
  const [searchParams, setSearchParams] = useSearchParams();

  const query = searchParams.get('q') || '';
  const page = Number(searchParams.get('page')) || 1;

  const handleSearch = (newQuery: string) => {
    setSearchParams({ q: newQuery, page: '1' });
  };

  const nextPage = () => {
    setSearchParams({ q: query, page: String(page + 1) });
  };

  return (
    <div>
      <p>Query: {query}, Page: {page}</p>
      <button onClick={nextPage}>Next Page</button>
    </div>
  );
}
```

### Location State

```typescript
import { useLocation, useNavigate } from 'react-router-dom';

// Navigate with state
export function SourcePage() {
  const navigate = useNavigate();

  return (
    <button onClick={() => navigate('/target', { state: { from: 'source' } })}>
      Go to Target
    </button>
  );
}

// Access state
export function TargetPage() {
  const location = useLocation();
  const from = location.state?.from;

  return <div>Came from: {from}</div>;
}
```

---

## 4. Nested Routes

### Layout Routes

```typescript
// App.tsx
import { Outlet } from 'react-router-dom';

function Layout() {
  return (
    <div>
      <header>
        <nav>{/* Navigation */}</nav>
      </header>
      <main>
        <Outlet /> {/* Child routes render here */}
      </main>
      <footer>Footer</footer>
    </div>
  );
}

export function App() {
  return (
    <Routes>
      <Route path="/" element={<Layout />}>
        <Route index element={<HomePage />} />
        <Route path="about" element={<AboutPage />} />
        <Route path="users" element={<UsersLayout />}>
          <Route index element={<UserListPage />} />
          <Route path=":id" element={<UserDetailPage />} />
        </Route>
      </Route>
    </Routes>
  );
}
```

### Index Routes

```typescript
<Routes>
  <Route path="/users" element={<UsersLayout />}>
    {/* /users shows UserListPage */}
    <Route index element={<UserListPage />} />
    {/* /users/123 shows UserDetailPage */}
    <Route path=":id" element={<UserDetailPage />} />
  </Route>
</Routes>
```

---

## 5. Lazy Loading

Code-split routes for better performance.

```typescript
import { lazy, Suspense } from 'react';
import { Routes, Route } from 'react-router-dom';

// Lazy load components
const HomePage = lazy(() => import('./pages/HomePage'));
const AboutPage = lazy(() => import('./pages/AboutPage'));
const UserPage = lazy(() => import('./pages/UserPage'));

export function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <Routes>
        <Route path="/" element={<HomePage />} />
        <Route path="/about" element={<AboutPage />} />
        <Route path="/users/:id" element={<UserPage />} />
      </Routes>
    </Suspense>
  );
}
```

**Angular Comparison:**

```typescript
// Angular lazy loading
const routes: Routes = [
  {
    path: 'users',
    loadChildren: () => import('./users/users.module').then(m => m.UsersModule),
  },
];

// React lazy loading
const UserPage = lazy(() => import('./pages/UserPage'));
<Route path="/users/:id" element={<UserPage />} />
```

---

## 6. Protected Routes

Implement route guards for authentication.

```typescript
import { Navigate, useLocation } from 'react-router-dom';
import { useAuth } from './hooks/useAuth';

interface ProtectedRouteProps {
  children: React.ReactNode;
}

export function ProtectedRoute({ children }: ProtectedRouteProps) {
  const { user, isLoading } = useAuth();
  const location = useLocation();

  if (isLoading) {
    return <div>Loading...</div>;
  }

  if (!user) {
    // Redirect to login, save attempted location
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  return <>{children}</>;
}

// Usage
<Routes>
  <Route path="/login" element={<LoginPage />} />
  <Route
    path="/dashboard"
    element={
      <ProtectedRoute>
        <DashboardPage />
      </ProtectedRoute>
    }
  />
</Routes>
```

### Role-Based Access

```typescript
interface ProtectedRouteProps {
  children: React.ReactNode;
  allowedRoles: string[];
}

export function ProtectedRoute({ children, allowedRoles }: ProtectedRouteProps) {
  const { user } = useAuth();

  if (!user) {
    return <Navigate to="/login" replace />;
  }

  if (!allowedRoles.includes(user.role)) {
    return <Navigate to="/unauthorized" replace />;
  }

  return <>{children}</>;
}

// Usage
<Route
  path="/admin"
  element={
    <ProtectedRoute allowedRoles={['admin']}>
      <AdminPage />
    </ProtectedRoute>
  }
/>
```

---

## 7. Router Hooks Summary

| Hook | Purpose | Angular Equivalent |
|------|---------|-------------------|
| `useNavigate` | Programmatic navigation | `Router.navigate()` |
| `useParams` | URL parameters | `ActivatedRoute.params` |
| `useSearchParams` | Query parameters | `ActivatedRoute.queryParams` |
| `useLocation` | Current location | `ActivatedRoute` |
| `useMatch` | Match pattern | `Router.isActive()` |

---

## 8. Advanced Patterns

### Data Loading (Loaders)

```typescript
import { useLoaderData, LoaderFunction } from 'react-router-dom';

// Loader function
export const userLoader: LoaderFunction = async ({ params }) => {
  const response = await fetch(`/api/users/${params.id}`);
  if (!response.ok) throw new Error('User not found');
  return response.json();
};

// Component
export function UserPage() {
  const user = useLoaderData() as User;
  return <div>{user.name}</div>;
}

// Route with loader
<Route
  path="/users/:id"
  element={<UserPage />}
  loader={userLoader}
  errorElement={<ErrorPage />}
/>
```

### Scroll Restoration

```typescript
import { useEffect } from 'react';
import { useLocation } from 'react-router-dom';

export function ScrollToTop() {
  const { pathname } = useLocation();

  useEffect(() => {
    window.scrollTo(0, 0);
  }, [pathname]);

  return null;
}

// Add to App
<BrowserRouter>
  <ScrollToTop />
  <Routes>{/* ... */}</Routes>
</BrowserRouter>
```

---

## Summary

**Key Concepts:**
- `BrowserRouter` for routing setup
- `Routes` + `Route` for defining routes
- `Link` / `NavLink` for navigation
- `useNavigate` for programmatic navigation
- `useParams` / `useSearchParams` for parameters
- `lazy` + `Suspense` for code splitting
- Protected routes with `Navigate`

**Angular vs React Router:**
- Similar concepts, different syntax
- React Router more component-centric
- Angular has built-in guards, React uses HOCs
- Both support lazy loading and nested routes

**Next:** Learn [Component Patterns í](./09-component-patterns.md)

---

[ê Previous: Data Fetching](./07-data-fetching.md) | [Back to README](./README.md) | [Next: Component Patterns í](./09-component-patterns.md)
