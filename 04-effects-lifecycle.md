# Module 4: Effects & Lifecycle

[ê Previous: State Management](./03-state-management.md) | [Back to README](./README.md) | [Next: Advanced Hooks í](./05-advanced-hooks.md)

## Overview
Master `useEffect` for side effects, understand dependency arrays, implement cleanup functions, and learn lifecycle equivalents from Angular.

---

## 1. useEffect Basics

`useEffect` runs side effects after render (like Angular lifecycle hooks). Used for data fetching, subscriptions, DOM manipulation, timers.

### Basic Syntax

```typescript
import { useEffect } from 'react';

export function Example() {
  useEffect(() => {
    // Effect code runs after render
    console.log('Component rendered or updated');
  });

  return <div>Hello</div>;
}
```

**Execution timing:**
1. Component renders
2. React updates DOM
3. Browser paints screen
4. `useEffect` runs

---

## 2. Dependency Arrays

Control when effects run using the dependency array (second argument).

### Three Patterns

```typescript
export function EffectPatterns() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');

  // 1. No dependency array: Runs after EVERY render
  useEffect(() => {
    console.log('Runs on every render');
  }); // † Rarely used

  // 2. Empty array: Runs ONCE after mount (like ngOnInit)
  useEffect(() => {
    console.log('Runs only once on mount');
  }, []); //  Common pattern

  // 3. With dependencies: Runs when dependencies change
  useEffect(() => {
    console.log('Runs when count changes:', count);
  }, [count]); //  Most common

  // Multiple dependencies
  useEffect(() => {
    console.log('Runs when count OR name changes');
  }, [count, name]);

  return <div>{count} - {name}</div>;
}
```

**Angular Comparison:**

```typescript
// Angular
export class MyComponent implements OnInit, OnChanges {
  @Input() userId!: number;

  ngOnInit() {
    // Runs once on init
    this.loadData();
  }

  ngOnChanges(changes: SimpleChanges) {
    // Runs when inputs change
    if (changes['userId']) {
      this.loadUser(this.userId);
    }
  }
}

// React
export function MyComponent({ userId }: { userId: number }) {
  // ngOnInit equivalent
  useEffect(() => {
    loadData();
  }, []);

  // ngOnChanges equivalent
  useEffect(() => {
    loadUser(userId);
  }, [userId]);
}
```

---

## 3. Cleanup Functions

Return a cleanup function to prevent memory leaks (like Angular's `ngOnDestroy`).

### Basic Cleanup

```typescript
export function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    // Setup: Start interval
    const intervalId = setInterval(() => {
      setSeconds((prev) => prev + 1);
    }, 1000);

    // Cleanup: Clear interval when component unmounts or re-runs
    return () => {
      clearInterval(intervalId);
      console.log('Cleanup: Interval cleared');
    };
  }, []); // Empty array = cleanup only on unmount

  return <div>Seconds: {seconds}</div>;
}
```

**When cleanup runs:**
- Before component unmounts
- Before effect re-runs (if dependencies changed)

**Angular Comparison:**

```typescript
// Angular
export class TimerComponent implements OnDestroy {
  intervalId?: number;

  ngOnInit() {
    this.intervalId = window.setInterval(() => {
      this.seconds++;
    }, 1000);
  }

  ngOnDestroy() {
    if (this.intervalId) {
      clearInterval(this.intervalId);
    }
  }
}

// React
export function Timer() {
  useEffect(() => {
    const id = setInterval(() => setSeconds((s) => s + 1), 1000);
    return () => clearInterval(id); // Cleanup
  }, []);
}
```

### Event Listener Cleanup

```typescript
export function WindowSize() {
  const [size, setSize] = useState({
    width: window.innerWidth,
    height: window.innerHeight,
  });

  useEffect(() => {
    const handleResize = () => {
      setSize({
        width: window.innerWidth,
        height: window.innerHeight,
      });
    };

    // Add listener
    window.addEventListener('resize', handleResize);

    // Cleanup: Remove listener
    return () => {
      window.removeEventListener('resize', handleResize);
    };
  }, []); // Empty array = add/remove only once

  return (
    <div>
      {size.width} x {size.height}
    </div>
  );
}
```

### Subscription Cleanup

```typescript
export function UserStatus({ userId }: { userId: number }) {
  const [status, setStatus] = useState<string>('offline');

  useEffect(() => {
    // Subscribe to user status
    const unsubscribe = subscribeToUserStatus(userId, (newStatus) => {
      setStatus(newStatus);
    });

    // Cleanup: Unsubscribe
    return () => {
      unsubscribe();
    };
  }, [userId]); // Re-subscribe when userId changes

  return <div>Status: {status}</div>;
}
```

---

## 4. Common Patterns

### Data Fetching on Mount

```typescript
interface User {
  id: number;
  name: string;
}

export function UserProfile({ userId }: { userId: number }) {
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    // Reset state when userId changes
    setIsLoading(true);
    setError(null);

    fetch(`/api/users/${userId}`)
      .then((res) => {
        if (!res.ok) throw new Error('Failed to fetch');
        return res.json();
      })
      .then((data) => {
        setUser(data);
        setIsLoading(false);
      })
      .catch((err) => {
        setError(err);
        setIsLoading(false);
      });
  }, [userId]); // Re-fetch when userId changes

  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;
  if (!user) return null;

  return <div>{user.name}</div>;
}
```

### Data Fetching with Cleanup (AbortController)

```typescript
export function UserProfile({ userId }: { userId: number }) {
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    // Create abort controller
    const abortController = new AbortController();

    const fetchUser = async () => {
      setIsLoading(true);
      try {
        const res = await fetch(`/api/users/${userId}`, {
          signal: abortController.signal, // Pass abort signal
        });
        const data = await res.json();
        setUser(data);
      } catch (error) {
        // Ignore abort errors
        if (error instanceof Error && error.name !== 'AbortError') {
          console.error(error);
        }
      } finally {
        setIsLoading(false);
      }
    };

    fetchUser();

    // Cleanup: Abort fetch if userId changes or component unmounts
    return () => {
      abortController.abort();
    };
  }, [userId]);

  return isLoading ? <div>Loading...</div> : <div>{user?.name}</div>;
}
```

### Document Title Update

```typescript
export function PageTitle({ title }: { title: string }) {
  useEffect(() => {
    const previousTitle = document.title;
    document.title = title;

    // Restore previous title on unmount
    return () => {
      document.title = previousTitle;
    };
  }, [title]);

  return null;
}

// Usage
<PageTitle title="User Profile - My App" />
```

### Local Storage Sync

```typescript
export function useLocalStorageState<T>(key: string, defaultValue: T) {
  const [value, setValue] = useState<T>(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : defaultValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue] as const;
}

// Usage
export function Settings() {
  const [theme, setTheme] = useLocalStorageState('theme', 'light');
  return <button onClick={() => setTheme('dark')}>Theme: {theme}</button>;
}
```

---

## 5. Effect Dependencies Rules

###  Include All Dependencies

```typescript
export function SearchResults({ query, category }: Props) {
  const [results, setResults] = useState([]);

  //  GOOD: All dependencies listed
  useEffect(() => {
    fetchResults(query, category).then(setResults);
  }, [query, category]);

  // L BAD: Missing dependencies
  useEffect(() => {
    fetchResults(query, category).then(setResults);
  }, [query]); // † category changes ignored!
}
```

**Rule:** Include all values from component scope used inside effect.

### Functions as Dependencies

```typescript
export function Search() {
  const [query, setQuery] = useState('');

  // L BAD: Function recreated on every render
  const fetchData = () => {
    fetch(`/api/search?q=${query}`);
  };

  useEffect(() => {
    fetchData();
  }, [fetchData]); // † Runs every render!

  //  GOOD: Move function inside effect
  useEffect(() => {
    const fetchData = () => {
      fetch(`/api/search?q=${query}`);
    };
    fetchData();
  }, [query]); // Only re-runs when query changes

  //  GOOD: Use useCallback (covered in Module 5)
  const fetchData = useCallback(() => {
    fetch(`/api/search?q=${query}`);
  }, [query]);

  useEffect(() => {
    fetchData();
  }, [fetchData]); // Stable reference
}
```

### Object and Array Dependencies

```typescript
// L BAD: Object recreated every render
export function UserCard() {
  const [user, setUser] = useState({ id: 1, name: 'John' });

  useEffect(() => {
    // Runs every render because user is new object each time
    console.log('User changed:', user);
  }, [user]);
}

//  GOOD: Depend on specific properties
export function UserCard() {
  const [user, setUser] = useState({ id: 1, name: 'John' });

  useEffect(() => {
    console.log('User ID changed');
  }, [user.id]); // Only re-runs if id changes

  // OR use useMemo to stabilize reference (Module 5)
}
```

---

## 6. Multiple Effects

Separate concerns into different effects for better readability.

```typescript
export function UserDashboard({ userId }: { userId: number }) {
  const [user, setUser] = useState<User | null>(null);
  const [posts, setPosts] = useState<Post[]>([]);

  // Effect 1: Fetch user
  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then((res) => res.json())
      .then(setUser);
  }, [userId]);

  // Effect 2: Fetch posts (separate concern)
  useEffect(() => {
    fetch(`/api/users/${userId}/posts`)
      .then((res) => res.json())
      .then(setPosts);
  }, [userId]);

  // Effect 3: Update document title
  useEffect(() => {
    if (user) {
      document.title = `${user.name}'s Dashboard`;
    }
  }, [user]);

  // Effect 4: Setup analytics
  useEffect(() => {
    analytics.track('Dashboard viewed', { userId });

    return () => {
      analytics.track('Dashboard left', { userId });
    };
  }, [userId]);

  return (
    <div>
      <h1>{user?.name}</h1>
      {posts.map((post) => (
        <div key={post.id}>{post.title}</div>
      ))}
    </div>
  );
}
```

---

## 7. Lifecycle Comparison Table

| Angular Lifecycle | React Hook Equivalent |
|-------------------|----------------------|
| `ngOnInit()` | `useEffect(() => {}, [])` |
| `ngOnDestroy()` | `useEffect(() => { return () => {} }, [])` |
| `ngOnChanges()` | `useEffect(() => {}, [dep1, dep2])` |
| `ngAfterViewInit()` | `useEffect(() => {}, [])` + refs |
| `ngDoCheck()` | `useEffect()` (no deps) |

### Complete Example

```typescript
// Angular
export class UserComponent implements OnInit, OnChanges, OnDestroy {
  @Input() userId!: number;
  user?: User;
  subscription?: Subscription;

  ngOnInit() {
    console.log('Component initialized');
  }

  ngOnChanges(changes: SimpleChanges) {
    if (changes['userId']) {
      this.loadUser();
    }
  }

  loadUser() {
    this.subscription = this.userService.getUser(this.userId).subscribe(
      (user) => (this.user = user)
    );
  }

  ngOnDestroy() {
    this.subscription?.unsubscribe();
  }
}

// React Equivalent
export function UserComponent({ userId }: { userId: number }) {
  const [user, setUser] = useState<User>();

  // ngOnInit + ngOnChanges + ngOnDestroy combined
  useEffect(() => {
    console.log('Component initialized or userId changed');

    const subscription = userService.getUser(userId).subscribe(setUser);

    return () => {
      subscription.unsubscribe(); // ngOnDestroy
    };
  }, [userId]); // Runs on mount and when userId changes

  return <div>{user?.name}</div>;
}
```

---

## 8. Common Pitfalls

### Infinite Loop

```typescript
// L BAD: Infinite loop
export function BadExample() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    setCount(count + 1); // Updates count
  }, [count]); // Triggers effect again í infinite loop!

  return <div>{count}</div>;
}

//  GOOD: Remove dependency or use different logic
export function GoodExample() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const timer = setTimeout(() => setCount((c) => c + 1), 1000);
    return () => clearTimeout(timer);
  }, []); // Runs once, uses functional update

  return <div>{count}</div>;
}
```

### Stale Closure

```typescript
// L BAD: Stale closure
export function StaleExample() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const timer = setInterval(() => {
      console.log(count); // Always logs 0 (stale value)
      setCount(count + 1); // Always sets to 1
    }, 1000);

    return () => clearInterval(timer);
  }, []); // Empty array = count is captured once

  return <div>{count}</div>;
}

//  GOOD: Use functional update
export function FreshExample() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const timer = setInterval(() => {
      setCount((prevCount) => {
        console.log(prevCount); // Fresh value
        return prevCount + 1;
      });
    }, 1000);

    return () => clearInterval(timer);
  }, []); // Functional update doesn't need count in deps

  return <div>{count}</div>;
}
```

### Race Conditions

```typescript
// L BAD: Race condition
export function UserProfile({ userId }: { userId: number }) {
  const [user, setUser] = useState<User | null>(null);

  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then((res) => res.json())
      .then(setUser); // May set wrong user if userId changed
  }, [userId]);

  return <div>{user?.name}</div>;
}

//  GOOD: Use cleanup to ignore stale responses
export function UserProfile({ userId }: { userId: number }) {
  const [user, setUser] = useState<User | null>(null);

  useEffect(() => {
    let isCurrent = true; // Flag to track if effect is still relevant

    fetch(`/api/users/${userId}`)
      .then((res) => res.json())
      .then((data) => {
        if (isCurrent) {
          setUser(data); // Only update if still current
        }
      });

    return () => {
      isCurrent = false; // Mark as stale on cleanup
    };
  }, [userId]);

  return <div>{user?.name}</div>;
}
```

---

## 9. Custom Effect Hooks

Encapsulate effect logic in reusable hooks.

### useDocumentTitle

```typescript
export function useDocumentTitle(title: string) {
  useEffect(() => {
    const prevTitle = document.title;
    document.title = title;
    return () => {
      document.title = prevTitle;
    };
  }, [title]);
}

// Usage
export function UserPage({ userName }: { userName: string }) {
  useDocumentTitle(`${userName} - Profile`);
  return <div>Content</div>;
}
```

### useInterval

```typescript
export function useInterval(callback: () => void, delay: number | null) {
  useEffect(() => {
    if (delay === null) return;

    const id = setInterval(callback, delay);
    return () => clearInterval(id);
  }, [callback, delay]);
}

// Usage
export function Clock() {
  const [time, setTime] = useState(new Date());
  useInterval(() => setTime(new Date()), 1000);
  return <div>{time.toLocaleTimeString()}</div>;
}
```

### useDebounce

```typescript
export function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}

// Usage
export function Search() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 500);

  useEffect(() => {
    if (debouncedQuery) {
      // API call only after 500ms of no typing
      searchAPI(debouncedQuery);
    }
  }, [debouncedQuery]);

  return <input value={query} onChange={(e) => setQuery(e.target.value)} />;
}
```

---

## Summary

**Key Concepts:**
- `useEffect` runs side effects after render
- Dependency array controls when effect runs
- Return cleanup function to prevent memory leaks
- Separate concerns into multiple effects
- Always include all dependencies (use ESLint rule)

**Common Use Cases:**
- Data fetching
- Subscriptions
- Event listeners
- Timers/intervals
- DOM manipulation
- Third-party library integration

**Angular í React:**
- `ngOnInit` í `useEffect(() => {}, [])`
- `ngOnDestroy` í Return cleanup function
- `ngOnChanges` í `useEffect(() => {}, [dep])`

**Next:** Learn [Advanced Hooks í](./05-advanced-hooks.md)

---

[ê Previous: State Management](./03-state-management.md) | [Back to README](./README.md) | [Next: Advanced Hooks í](./05-advanced-hooks.md)
