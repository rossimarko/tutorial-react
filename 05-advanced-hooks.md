# Module 5: Advanced Hooks

[ê Previous: Effects & Lifecycle](./04-effects-lifecycle.md) | [Back to README](./README.md) | [Next: Forms & Validation í](./06-forms-validation.md)

## Overview
Master performance optimization hooks (`useMemo`, `useCallback`, `React.memo`), DOM access (`useRef`, `forwardRef`), and global state management (`Context API`). Compare with Angular services and ViewChild.

---

## 1. React.memo (Component Memoization)

Prevents unnecessary re-renders when props haven't changed (similar to Angular's `OnPush` strategy).

### Basic Usage

```typescript
interface UserCardProps {
  name: string;
  email: string;
}

// L Without memo: Re-renders every time parent renders
export function UserCard({ name, email }: UserCardProps) {
  console.log('Rendering UserCard');
  return (
    <div>
      <h3>{name}</h3>
      <p>{email}</p>
    </div>
  );
}

//  With memo: Only re-renders if name or email change
export const UserCard = React.memo(function UserCard({
  name,
  email,
}: UserCardProps) {
  console.log('Rendering UserCard');
  return (
    <div>
      <h3>{name}</h3>
      <p>{email}</p>
    </div>
  );
});
```

### Custom Comparison

```typescript
interface ProductProps {
  product: {
    id: number;
    name: string;
    price: number;
    metadata: { /* large object */ };
  };
}

// Custom comparison function (like Angular's trackBy)
export const Product = React.memo(
  function Product({ product }: ProductProps) {
    return <div>{product.name}: ${product.price}</div>;
  },
  (prevProps, nextProps) => {
    // Return true if props are equal (skip re-render)
    return (
      prevProps.product.id === nextProps.product.id &&
      prevProps.product.price === nextProps.product.price
    );
  }
);
```

**Angular Comparison:**

```typescript
// Angular OnPush
@Component({
  selector: 'app-user-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class UserCardComponent {
  @Input() name!: string;
  @Input() email!: string;
}

// React memo
export const UserCard = React.memo(({ name, email }: Props) => {
  return <div>{name} - {email}</div>;
});
```

---

## 2. useMemo (Value Memoization)

Cache expensive calculations between renders. Only recalculate when dependencies change.

### Basic Usage

```typescript
export function ProductList({ products }: { products: Product[] }) {
  // L Without useMemo: Expensive calculation runs on every render
  const sortedProducts = products
    .filter((p) => p.inStock)
    .sort((a, b) => b.rating - a.rating);

  //  With useMemo: Only recalculates when products change
  const sortedProducts = useMemo(() => {
    console.log('Sorting products...');
    return products
      .filter((p) => p.inStock)
      .sort((a, b) => b.rating - a.rating);
  }, [products]); // Dependency array

  return (
    <ul>
      {sortedProducts.map((p) => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  );
}
```

### When to Use useMemo

```typescript
export function Dashboard({ data }: { data: number[] }) {
  //  GOOD: Expensive calculation
  const statistics = useMemo(() => {
    return {
      sum: data.reduce((a, b) => a + b, 0),
      avg: data.reduce((a, b) => a + b, 0) / data.length,
      max: Math.max(...data),
      min: Math.min(...data),
    };
  }, [data]);

  // L BAD: Simple calculation (premature optimization)
  const double = useMemo(() => count * 2, [count]); // Overkill!

  //  GOOD: Stabilize object reference for dependency
  const config = useMemo(
    () => ({ theme: 'dark', locale: 'en' }),
    []
  );

  useEffect(() => {
    // Won't re-run unnecessarily because config is stable
    applyConfig(config);
  }, [config]);

  return <div>{statistics.avg}</div>;
}
```

**Rule:** Use `useMemo` for:
1. Expensive computations
2. Stabilizing object/array references
3. Avoiding child component re-renders

---

## 3. useCallback (Function Memoization)

Memoize function references to prevent child re-renders and stabilize effect dependencies.

### Basic Usage

```typescript
export function TodoList() {
  const [todos, setTodos] = useState<Todo[]>([]);

  // L BAD: New function every render í child re-renders
  const handleDelete = (id: number) => {
    setTodos((prev) => prev.filter((t) => t.id !== id));
  };

  //  GOOD: Stable function reference
  const handleDelete = useCallback((id: number) => {
    setTodos((prev) => prev.filter((t) => t.id !== id));
  }, []); // No dependencies because we use functional update

  return (
    <ul>
      {todos.map((todo) => (
        <TodoItem
          key={todo.id}
          todo={todo}
          onDelete={handleDelete} // Same reference
        />
      ))}
    </ul>
  );
}

// Memoized child component
const TodoItem = React.memo(({ todo, onDelete }: Props) => {
  return (
    <li>
      {todo.text}
      <button onClick={() => onDelete(todo.id)}>Delete</button>
    </li>
  );
});
```

### With Dependencies

```typescript
export function SearchForm({ category }: { category: string }) {
  const [query, setQuery] = useState('');

  // Function depends on category
  const handleSearch = useCallback(() => {
    searchAPI(query, category);
  }, [query, category]); // Recreate when query or category changes

  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <SearchButton onSearch={handleSearch} />
    </div>
  );
}
```

### useMemo vs useCallback

```typescript
// These are equivalent:

const memoizedValue = useMemo(() => computeValue(a, b), [a, b]);

const memoizedFn = useCallback((x) => doSomething(x, a, b), [a, b]);
// Same as:
const memoizedFn = useMemo(() => (x) => doSomething(x, a, b), [a, b]);

// Rule of thumb:
// useMemo: Memoize calculated VALUE
// useCallback: Memoize FUNCTION reference
```

---

## 4. useRef (Mutable References)

Access DOM elements and persist values across renders without triggering re-renders (like Angular's `ViewChild` and instance variables).

### DOM Access

```typescript
export function InputFocus() {
  const inputRef = useRef<HTMLInputElement>(null);

  const handleFocus = () => {
    inputRef.current?.focus(); // Access DOM element
    inputRef.current?.select();
  };

  useEffect(() => {
    // Auto-focus on mount
    inputRef.current?.focus();
  }, []);

  return (
    <div>
      <input ref={inputRef} type="text" />
      <button onClick={handleFocus}>Focus Input</button>
    </div>
  );
}
```

**Angular Comparison:**

```typescript
// Angular ViewChild
export class InputComponent {
  @ViewChild('myInput') inputRef!: ElementRef<HTMLInputElement>;

  focusInput() {
    this.inputRef.nativeElement.focus();
  }
}

// React useRef
export function InputComponent() {
  const inputRef = useRef<HTMLInputElement>(null);

  const focusInput = () => {
    inputRef.current?.focus();
  };

  return <input ref={inputRef} />;
}
```

### Mutable Instance Variable

```typescript
export function Timer() {
  const [seconds, setSeconds] = useState(0);
  const intervalIdRef = useRef<number | null>(null);

  const start = () => {
    if (intervalIdRef.current !== null) return; // Already running

    intervalIdRef.current = window.setInterval(() => {
      setSeconds((s) => s + 1);
    }, 1000);
  };

  const stop = () => {
    if (intervalIdRef.current !== null) {
      clearInterval(intervalIdRef.current);
      intervalIdRef.current = null;
    }
  };

  useEffect(() => {
    return () => stop(); // Cleanup on unmount
  }, []);

  return (
    <div>
      <p>Seconds: {seconds}</p>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </div>
  );
}
```

### Previous Value Tracking

```typescript
export function usePrevious<T>(value: T): T | undefined {
  const ref = useRef<T>();

  useEffect(() => {
    ref.current = value; // Update ref after render
  }, [value]);

  return ref.current; // Return previous value
}

// Usage
export function Counter() {
  const [count, setCount] = useState(0);
  const prevCount = usePrevious(count);

  return (
    <div>
      <p>Current: {count}</p>
      <p>Previous: {prevCount}</p>
      <button onClick={() => setCount((c) => c + 1)}>Increment</button>
    </div>
  );
}
```

**Key Difference: useRef vs useState**

```typescript
// useState: Triggers re-render
const [count, setCount] = useState(0);
setCount(1); // Component re-renders

// useRef: No re-render
const countRef = useRef(0);
countRef.current = 1; // No re-render!
```

---

## 5. forwardRef (Ref Forwarding)

Pass refs through custom components to access child DOM elements.

### Basic Example

```typescript
interface InputProps {
  label: string;
  type?: string;
}

// L Without forwardRef: Can't access input element
export function Input({ label, type = 'text' }: InputProps) {
  return (
    <div>
      <label>{label}</label>
      <input type={type} />
    </div>
  );
}

//  With forwardRef: Expose input element
export const Input = forwardRef<HTMLInputElement, InputProps>(
  function Input({ label, type = 'text' }, ref) {
    return (
      <div>
        <label>{label}</label>
        <input ref={ref} type={type} />
      </div>
    );
  }
);

// Usage
export function Form() {
  const inputRef = useRef<HTMLInputElement>(null);

  const handleFocus = () => {
    inputRef.current?.focus();
  };

  return (
    <div>
      <Input ref={inputRef} label="Email" type="email" />
      <button onClick={handleFocus}>Focus Email</button>
    </div>
  );
}
```

### Combined with useImperativeHandle

Expose custom methods from child component.

```typescript
interface VideoPlayerRef {
  play: () => void;
  pause: () => void;
  seek: (time: number) => void;
}

interface VideoPlayerProps {
  src: string;
}

export const VideoPlayer = forwardRef<VideoPlayerRef, VideoPlayerProps>(
  function VideoPlayer({ src }, ref) {
    const videoRef = useRef<HTMLVideoElement>(null);

    // Expose custom API to parent
    useImperativeHandle(ref, () => ({
      play() {
        videoRef.current?.play();
      },
      pause() {
        videoRef.current?.pause();
      },
      seek(time: number) {
        if (videoRef.current) {
          videoRef.current.currentTime = time;
        }
      },
    }));

    return <video ref={videoRef} src={src} />;
  }
);

// Usage
export function PlayerControls() {
  const playerRef = useRef<VideoPlayerRef>(null);

  return (
    <div>
      <VideoPlayer ref={playerRef} src="/video.mp4" />
      <button onClick={() => playerRef.current?.play()}>Play</button>
      <button onClick={() => playerRef.current?.pause()}>Pause</button>
      <button onClick={() => playerRef.current?.seek(10)}>Skip to 10s</button>
    </div>
  );
}
```

---

## 6. Context API (Global State)

Share state across component tree without prop drilling (similar to Angular services with Dependency Injection).

### Basic Context

```typescript
import { createContext, useContext, useState } from 'react';

// 1. Create context with type
interface ThemeContextType {
  theme: 'light' | 'dark';
  toggleTheme: () => void;
}

const ThemeContext = createContext<ThemeContextType | null>(null);

// 2. Create provider component
export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');

  const toggleTheme = () => {
    setTheme((prev) => (prev === 'light' ? 'dark' : 'light'));
  };

  const value = { theme, toggleTheme };

  return (
    <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>
  );
}

// 3. Create custom hook for consuming context
export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
}

// 4. Usage in app
export function App() {
  return (
    <ThemeProvider>
      <Header />
      <Main />
      <Footer />
    </ThemeProvider>
  );
}

// 5. Consume context in any component
export function Header() {
  const { theme, toggleTheme } = useTheme();

  return (
    <header className={theme}>
      <button onClick={toggleTheme}>
        Switch to {theme === 'light' ? 'dark' : 'light'} mode
      </button>
    </header>
  );
}
```

**Angular Comparison:**

```typescript
// Angular Service
@Injectable({ providedIn: 'root' })
export class ThemeService {
  private themeSubject = new BehaviorSubject<'light' | 'dark'>('light');
  theme$ = this.themeSubject.asObservable();

  toggleTheme() {
    const current = this.themeSubject.value;
    this.themeSubject.next(current === 'light' ? 'dark' : 'light');
  }
}

// React Context
const ThemeContext = createContext<ThemeContextType>(null);

export function useTheme() {
  return useContext(ThemeContext);
}
```

### Real-World Example: Auth Context

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

interface AuthContextType {
  user: User | null;
  isLoading: boolean;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
}

const AuthContext = createContext<AuthContextType | null>(null);

export function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  // Check auth on mount
  useEffect(() => {
    checkAuth()
      .then(setUser)
      .catch(() => setUser(null))
      .finally(() => setIsLoading(false));
  }, []);

  const login = async (email: string, password: string) => {
    setIsLoading(true);
    try {
      const userData = await loginAPI(email, password);
      setUser(userData);
    } finally {
      setIsLoading(false);
    }
  };

  const logout = () => {
    logoutAPI();
    setUser(null);
  };

  const value = { user, isLoading, login, logout };

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within AuthProvider');
  }
  return context;
}

// Usage
export function Profile() {
  const { user, logout } = useAuth();

  if (!user) return <div>Not logged in</div>;

  return (
    <div>
      <h1>{user.name}</h1>
      <button onClick={logout}>Logout</button>
    </div>
  );
}
```

### Multiple Contexts

```typescript
export function App() {
  return (
    <AuthProvider>
      <ThemeProvider>
        <LocaleProvider>
          <Router>
            <Routes />
          </Router>
        </LocaleProvider>
      </ThemeProvider>
    </AuthProvider>
  );
}

// Or use a composed provider
export function AppProviders({ children }: { children: React.ReactNode }) {
  return (
    <AuthProvider>
      <ThemeProvider>
        <LocaleProvider>{children}</LocaleProvider>
      </ThemeProvider>
    </AuthProvider>
  );
}

export function App() {
  return (
    <AppProviders>
      <Router>
        <Routes />
      </Router>
    </AppProviders>
  );
}
```

### Context Performance Optimization

```typescript
// L BAD: All consumers re-render on any context change
const AppContext = createContext({ user, theme, settings, ... });

//  GOOD: Split into separate contexts
const UserContext = createContext(user);
const ThemeContext = createContext(theme);
const SettingsContext = createContext(settings);

//  GOOD: Memoize context value
export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState('light');

  const value = useMemo(
    () => ({ theme, setTheme }), // Stable reference unless theme changes
    [theme]
  );

  return (
    <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>
  );
}
```

---

## 7. When to Use Each Hook

| Hook | Use Case | Angular Equivalent |
|------|----------|-------------------|
| `React.memo` | Prevent re-renders | `ChangeDetectionStrategy.OnPush` |
| `useMemo` | Cache expensive calculations | Computed properties / pipes |
| `useCallback` | Stable function references | Method binding |
| `useRef` | DOM access, mutable values | `ViewChild`, instance variables |
| `forwardRef` | Expose child DOM/methods | Template ref variables |
| `Context` | Global state | Services with DI |

---

## Summary

**Performance:**
- `React.memo`: Memoize component
- `useMemo`: Memoize value
- `useCallback`: Memoize function

**Refs:**
- `useRef`: Access DOM or persist values
- `forwardRef`: Pass refs through components
- `useImperativeHandle`: Expose custom API

**State:**
- `Context API`: Share state globally without props

**Best Practices:**
- Don't optimize prematurely
- Use React DevTools Profiler to find bottlenecks
- Context is not a replacement for state management libraries

**Next:** Learn [Forms & Validation í](./06-forms-validation.md)

---

[ê Previous: Effects & Lifecycle](./04-effects-lifecycle.md) | [Back to README](./README.md) | [Next: Forms & Validation í](./06-forms-validation.md)
