# Module 13: Practical Exercises

[← Previous: Error Handling](./12-error-handling-security.md) | [Back to README](./README.md) | [Next: Quick Reference →](./14-quick-reference.md)

## Overview
Five hands-on exercises with progressive difficulty. Each includes starter code, requirements, and Angular comparisons.

---

## Exercise 1: Counter with TypeScript

### Requirements
- Counter component with increment/decrement
- TypeScript interfaces for props
- useState hook usage
- Reset functionality

### Starter Code

```typescript
// Counter.tsx
interface CounterProps {
  initialValue?: number;
  step?: number;
}

export function Counter({ initialValue = 0, step = 1 }: CounterProps) {
  // TODO: Implement counter logic

  return (
    <div>
      <h2>Count: {/* display count */}</h2>
      <button /* onClick increment */>+{step}</button>
      <button /* onClick decrement */>-{step}</button>
      <button /* onClick reset */>Reset</button>
    </div>
  );
}
```

### Solution

```typescript
interface CounterProps {
  initialValue?: number;
  step?: number;
}

export function Counter({ initialValue = 0, step = 1 }: CounterProps) {
  const [count, setCount] = useState(initialValue);

  const increment = () => setCount((c) => c + step);
  const decrement = () => setCount((c) => c - step);
  const reset = () => setCount(initialValue);

  return (
    <div>
      <h2>Count: {count}</h2>
      <button onClick={increment}>+{step}</button>
      <button onClick={decrement}>-{step}</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}

// Usage
<Counter initialValue={10} step={5} />
```

### Angular Comparison

```typescript
// Angular
@Component({
  selector: 'app-counter',
  template: `
    <h2>Count: {{ count }}</h2>
    <button (click)="increment()">+{{ step }}</button>
    <button (click)="decrement()">-{{ step }}</button>
    <button (click)="reset()">Reset</button>
  `,
})
export class CounterComponent {
  @Input() initialValue = 0;
  @Input() step = 1;
  count = this.initialValue;

  increment() { this.count += this.step; }
  decrement() { this.count -= this.step; }
  reset() { this.count = this.initialValue; }
}
```

---

## Exercise 2: Todo List (CRUD)

### Requirements
- Add, toggle, delete todos
- TypeScript interface for Todo type
- Controlled input for new todos
- List rendering with proper keys
- **Bonus:** Local storage persistence, filter by status

### Starter Code

```typescript
interface Todo {
  id: number;
  text: string;
  completed: boolean;
}

export function TodoList() {
  // TODO: Implement state and handlers

  return (
    <div>
      <h2>Todo List</h2>
      <form /* onSubmit */>
        <input /* value, onChange */ placeholder="Add todo" />
        <button type="submit">Add</button>
      </form>

      <ul>
        {/* Map todos */}
      </ul>
    </div>
  );
}
```

### Solution

```typescript
interface Todo {
  id: number;
  text: string;
  completed: boolean;
}

type FilterType = 'all' | 'active' | 'completed';

export function TodoList() {
  const [todos, setTodos] = useState<Todo[]>([]);
  const [inputValue, setInputValue] = useState('');
  const [filter, setFilter] = useState<FilterType>('all');

  // Load from localStorage on mount
  useEffect(() => {
    const saved = localStorage.getItem('todos');
    if (saved) {
      setTodos(JSON.parse(saved));
    }
  }, []);

  // Save to localStorage when todos change
  useEffect(() => {
    localStorage.setItem('todos', JSON.stringify(todos));
  }, [todos]);

  const addTodo = (e: React.FormEvent) => {
    e.preventDefault();
    if (!inputValue.trim()) return;

    const newTodo: Todo = {
      id: Date.now(),
      text: inputValue,
      completed: false,
    };

    setTodos((prev) => [...prev, newTodo]);
    setInputValue('');
  };

  const toggleTodo = (id: number) => {
    setTodos((prev) =>
      prev.map((todo) =>
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
      )
    );
  };

  const deleteTodo = (id: number) => {
    setTodos((prev) => prev.filter((todo) => todo.id !== id));
  };

  const filteredTodos = todos.filter((todo) => {
    if (filter === 'active') return !todo.completed;
    if (filter === 'completed') return todo.completed;
    return true;
  });

  return (
    <div>
      <h2>Todo List ({todos.length} items)</h2>

      <form onSubmit={addTodo}>
        <input
          value={inputValue}
          onChange={(e) => setInputValue(e.target.value)}
          placeholder="Add todo"
        />
        <button type="submit">Add</button>
      </form>

      <div>
        <button onClick={() => setFilter('all')}>All</button>
        <button onClick={() => setFilter('active')}>Active</button>
        <button onClick={() => setFilter('completed')}>Completed</button>
      </div>

      <ul>
        {filteredTodos.map((todo) => (
          <li key={todo.id}>
            <input
              type="checkbox"
              checked={todo.completed}
              onChange={() => toggleTodo(todo.id)}
            />
            <span style={{ textDecoration: todo.completed ? 'line-through' : 'none' }}>
              {todo.text}
            </span>
            <button onClick={() => deleteTodo(todo.id)}>Delete</button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### Angular Comparison

```typescript
// Angular: Two-way binding with [(ngModel)]
<input [(ngModel)]="inputValue" />

// React: Controlled component
<input value={inputValue} onChange={(e) => setInputValue(e.target.value)} />
```

---

## Exercise 3: User Profile API Fetcher

### Requirements
- Fetch user data from JSONPlaceholder API
- Loading, error, success states
- useEffect with cleanup
- Error boundary wrapper
- **Bonus:** Debounced search, request cancellation

### Starter Code

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  phone: string;
}

export function UserProfile({ userId }: { userId: number }) {
  // TODO: Implement data fetching

  return <div>{/* Display user data */}</div>;
}
```

### Solution

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  phone: string;
}

export function UserProfile({ userId }: { userId: number }) {
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    const abortController = new AbortController();

    const fetchUser = async () => {
      setIsLoading(true);
      setError(null);

      try {
        const response = await fetch(
          `https://jsonplaceholder.typicode.com/users/${userId}`,
          { signal: abortController.signal }
        );

        if (!response.ok) {
          throw new Error('Failed to fetch user');
        }

        const data = await response.json();
        setUser(data);
      } catch (err) {
        if (err instanceof Error && err.name !== 'AbortError') {
          setError(err);
        }
      } finally {
        setIsLoading(false);
      }
    };

    fetchUser();

    return () => {
      abortController.abort();
    };
  }, [userId]);

  if (isLoading) return <div>Loading user...</div>;
  if (error) return <div role="alert">Error: {error.message}</div>;
  if (!user) return <div>No user found</div>;

  return (
    <div>
      <h2>{user.name}</h2>
      <p>Email: {user.email}</p>
      <p>Phone: {user.phone}</p>
    </div>
  );
}

// With Error Boundary
<ErrorBoundary>
  <UserProfile userId={1} />
</ErrorBoundary>
```

### Bonus: Debounced Search

```typescript
function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}

export function UserSearch() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 500);

  useEffect(() => {
    if (debouncedQuery) {
      // Search API call
      searchUsers(debouncedQuery);
    }
  }, [debouncedQuery]);

  return <input value={query} onChange={(e) => setQuery(e.target.value)} />;
}
```

### Angular Comparison

```typescript
// Angular HttpClient
this.http.get<User>(`/api/users/${userId}`)
  .subscribe({
    next: (data) => this.user = data,
    error: (err) => this.error = err,
  });

// React fetch + useEffect
useEffect(() => {
  fetch(`/api/users/${userId}`)
    .then(res => res.json())
    .then(setUser)
    .catch(setError);
}, [userId]);
```

---

## Exercise 4: Theme Switcher with Context

### Requirements
- Dark/light theme toggle
- Context API for theme state
- Custom useTheme hook
- Apply theme to multiple components
- **Bonus:** Persist theme preference, system preference detection

### Solution

```typescript
// ThemeContext.tsx
import { createContext, useContext, useState, useEffect } from 'react';

type Theme = 'light' | 'dark';

interface ThemeContextType {
  theme: Theme;
  toggleTheme: () => void;
}

const ThemeContext = createContext<ThemeContextType | null>(null);

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<Theme>(() => {
    // Load from localStorage or system preference
    const saved = localStorage.getItem('theme') as Theme;
    if (saved) return saved;

    return window.matchMedia('(prefers-color-scheme: dark)').matches
      ? 'dark'
      : 'light';
  });

  useEffect(() => {
    // Apply theme to document
    document.documentElement.setAttribute('data-theme', theme);
    localStorage.setItem('theme', theme);
  }, [theme]);

  const toggleTheme = () => {
    setTheme((prev) => (prev === 'light' ? 'dark' : 'light'));
  };

  const value = { theme, toggleTheme };

  return (
    <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
}

// App.tsx
export function App() {
  return (
    <ThemeProvider>
      <Header />
      <Main />
      <Footer />
    </ThemeProvider>
  );
}

// Header.tsx
export function Header() {
  const { theme, toggleTheme } = useTheme();

  return (
    <header>
      <h1>My App</h1>
      <button onClick={toggleTheme}>
        Switch to {theme === 'light' ? 'dark' : 'light'} mode
      </button>
    </header>
  );
}

// styles.css
[data-theme='light'] {
  --bg-color: #ffffff;
  --text-color: #000000;
}

[data-theme='dark'] {
  --bg-color: #1a1a1a;
  --text-color: #ffffff;
}

body {
  background-color: var(--bg-color);
  color: var(--text-color);
}
```

### Angular Comparison

```typescript
// Angular Service
@Injectable({ providedIn: 'root' })
export class ThemeService {
  private themeSubject = new BehaviorSubject<'light' | 'dark'>('light');
  theme$ = this.themeSubject.asObservable();

  toggleTheme() {
    const newTheme = this.themeSubject.value === 'light' ? 'dark' : 'light';
    this.themeSubject.next(newTheme);
  }
}

// React Context
const ThemeContext = createContext<ThemeContextType>(null);
export function useTheme() { return useContext(ThemeContext); }
```

---

## Exercise 5: Blog App (Full Integration)

### Requirements
- React Router (home, post list, post detail, create)
- Post list with pagination
- Form with React Hook Form
- Protected routes (basic auth)
- Optimistic updates
- **Bonus:** Comments section, search functionality, draft saving

### Project Structure

```
src/
├── components/
│   ├── layout/
│   │   ├── Header.tsx
│   │   └── Footer.tsx
│   ├── posts/
│   │   ├── PostCard.tsx
│   │   ├── PostList.tsx
│   │   ├── PostForm.tsx
│   │   └── PostDetail.tsx
│   └── common/
│       ├── Button.tsx
│       └── LoadingSpinner.tsx
├── hooks/
│   ├── usePosts.ts
│   └── useAuth.ts
├── contexts/
│   └── AuthContext.tsx
├── pages/
│   ├── HomePage.tsx
│   ├── PostsPage.tsx
│   ├── PostDetailPage.tsx
│   └── CreatePostPage.tsx
├── types/
│   └── index.ts
└── utils/
    └── api.ts
```

### Solution Highlights

```typescript
// types/index.ts
export interface Post {
  id: number;
  title: string;
  body: string;
  userId: number;
}

// hooks/usePosts.ts
export function usePosts(page: number) {
  return useQuery({
    queryKey: ['posts', page],
    queryFn: () => fetchPosts(page),
  });
}

// pages/PostsPage.tsx
export function PostsPage() {
  const [page, setPage] = useState(1);
  const { data, isLoading } = usePosts(page);

  if (isLoading) return <LoadingSpinner />;

  return (
    <div>
      <h1>Blog Posts</h1>
      <PostList posts={data?.posts || []} />
      <Pagination
        currentPage={page}
        totalPages={data?.totalPages || 1}
        onPageChange={setPage}
      />
    </div>
  );
}

// pages/CreatePostPage.tsx
export function CreatePostPage() {
  const navigate = useNavigate();
  const mutation = useMutation({
    mutationFn: createPost,
    onSuccess: (post) => {
      navigate(`/posts/${post.id}`);
    },
  });

  const { register, handleSubmit, formState: { errors } } = useForm<PostFormData>({
    resolver: zodResolver(postSchema),
  });

  return (
    <form onSubmit={handleSubmit((data) => mutation.mutate(data))}>
      <input {...register('title')} placeholder="Title" />
      {errors.title && <span>{errors.title.message}</span>}

      <textarea {...register('body')} placeholder="Content" />
      {errors.body && <span>{errors.body.message}</span>}

      <button type="submit" disabled={mutation.isPending}>
        {mutation.isPending ? 'Creating...' : 'Create Post'}
      </button>
    </form>
  );
}

// App.tsx with protected routes
export function App() {
  return (
    <AuthProvider>
      <Routes>
        <Route path="/" element={<HomePage />} />
        <Route path="/posts" element={<PostsPage />} />
        <Route path="/posts/:id" element={<PostDetailPage />} />
        <Route
          path="/posts/create"
          element={
            <ProtectedRoute>
              <CreatePostPage />
            </ProtectedRoute>
          }
        />
      </Routes>
    </AuthProvider>
  );
}
```

---

## Summary

**Exercise Progression:**
1. **Counter**: Basic state and events
2. **Todo List**: CRUD operations, localStorage
3. **User Fetcher**: API calls, async handling
4. **Theme Switcher**: Context API, custom hooks
5. **Blog App**: Full integration with routing, forms, auth

**Key Skills Practiced:**
- State management (useState, useReducer)
- Effects and cleanup (useEffect)
- Context API for global state
- Data fetching and error handling
- Form validation
- Routing and navigation
- Performance optimization

**Next:** Review [Quick Reference →](./14-quick-reference.md)

---

[← Previous: Error Handling](./12-error-handling-security.md) | [Back to README](./README.md) | [Next: Quick Reference →](./14-quick-reference.md)
