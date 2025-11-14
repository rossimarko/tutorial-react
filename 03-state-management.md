# Module 3: State Management

[ê Previous: Components & JSX](./02-components-jsx.md) | [Back to README](./README.md) | [Next: Effects & Lifecycle í](./04-effects-lifecycle.md)

## Overview
Master `useState` and `useReducer` hooks for managing component state. Learn state normalization patterns and compare with Angular services.

---

## 1. useState Hook

`useState` manages local component state (like Angular component properties with change detection).

### Basic Usage

```typescript
import { useState } from 'react';

export function Counter() {
  // Declare state variable with initial value
  const [count, setCount] = useState(0);
  //     ^state  ^setter     ^initial value

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <button onClick={() => setCount(count - 1)}>Decrement</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```

**Angular Comparison:**

```typescript
// Angular
export class CounterComponent {
  count = 0; // Automatically tracked

  increment() { this.count++; }
  decrement() { this.count--; }
  reset() { this.count = 0; }
}

// React
export function Counter() {
  const [count, setCount] = useState(0); // Explicit state

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>+</button>
    </div>
  );
}
```

### TypeScript Types

```typescript
// Inferred type (number)
const [count, setCount] = useState(0);

// Explicit type
const [count, setCount] = useState<number>(0);

// Complex type
interface User {
  id: number;
  name: string;
  email: string;
}

const [user, setUser] = useState<User | null>(null);

// Array type
const [items, setItems] = useState<string[]>([]);

// Union type
type Status = 'idle' | 'loading' | 'success' | 'error';
const [status, setStatus] = useState<Status>('idle');
```

### Multiple State Variables

```typescript
export function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setIsLoading(true);
    setError(null);

    try {
      // API call
      await login(email, password);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Login failed');
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
      />
      {error && <p>{error}</p>}
      <button disabled={isLoading}>
        {isLoading ? 'Loading...' : 'Login'}
      </button>
    </form>
  );
}
```

---

## 2. State Updates

State updates are **asynchronous** and may be **batched** for performance.

### Functional Updates

```typescript
export function Counter() {
  const [count, setCount] = useState(0);

  // L BAD: May have stale closure issue
  const increment = () => {
    setCount(count + 1);
    setCount(count + 1); // Still uses old count! Result: +1, not +2
  };

  //  GOOD: Use functional update
  const incrementTwice = () => {
    setCount((prev) => prev + 1);
    setCount((prev) => prev + 1); // Uses updated value. Result: +2
  };

  //  GOOD: For async operations
  const incrementAsync = async () => {
    await someAsyncOperation();
    setCount((prev) => prev + 1); // Always gets latest value
  };

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={incrementTwice}>+2</button>
    </div>
  );
}
```

**Rule of thumb:** Use functional updates when new state depends on previous state.

### Object State Updates

```typescript
interface User {
  name: string;
  email: string;
  age: number;
}

export function UserProfile() {
  const [user, setUser] = useState<User>({
    name: 'John',
    email: 'john@example.com',
    age: 30,
  });

  // L BAD: Mutating state directly
  const updateNameBad = () => {
    user.name = 'Jane'; // Don't mutate!
    setUser(user); // Won't trigger re-render
  };

  //  GOOD: Create new object
  const updateName = (newName: string) => {
    setUser({
      ...user, // Spread existing properties
      name: newName, // Override specific property
    });
  };

  //  GOOD: Functional update with object
  const incrementAge = () => {
    setUser((prev) => ({
      ...prev,
      age: prev.age + 1,
    }));
  };

  return (
    <div>
      <p>{user.name}, {user.age} years old</p>
      <button onClick={() => updateName('Jane')}>Change Name</button>
      <button onClick={incrementAge}>Birthday</button>
    </div>
  );
}
```

**Angular Comparison:**

```typescript
// Angular (mutable)
export class UserComponent {
  user = { name: 'John', age: 30 };

  updateName() {
    this.user.name = 'Jane'; // Mutation OK in Angular
  }
}

// React (immutable)
export function User() {
  const [user, setUser] = useState({ name: 'John', age: 30 });

  const updateName = () => {
    setUser({ ...user, name: 'Jane' }); // Must create new object
  };
}
```

### Array State Updates

```typescript
export function TodoList() {
  const [todos, setTodos] = useState<string[]>([]);

  // Add item
  const addTodo = (text: string) => {
    setTodos((prev) => [...prev, text]); // Spread + new item
    // OR: setTodos([...todos, text]);
  };

  // Remove item by index
  const removeTodo = (index: number) => {
    setTodos((prev) => prev.filter((_, i) => i !== index));
  };

  // Update item
  const updateTodo = (index: number, newText: string) => {
    setTodos((prev) =>
      prev.map((item, i) => (i === index ? newText : item))
    );
  };

  // Clear all
  const clearTodos = () => {
    setTodos([]);
  };

  return (
    <div>
      {todos.map((todo, index) => (
        <div key={index}>
          <span>{todo}</span>
          <button onClick={() => removeTodo(index)}>Delete</button>
        </div>
      ))}
      <button onClick={() => addTodo('New todo')}>Add</button>
    </div>
  );
}
```

---

## 3. useReducer Hook

For complex state logic, `useReducer` provides a Redux-like pattern (similar to NgRx in Angular).

### Basic useReducer

```typescript
import { useReducer } from 'react';

// State type
interface State {
  count: number;
  step: number;
}

// Action types
type Action =
  | { type: 'increment' }
  | { type: 'decrement' }
  | { type: 'reset' }
  | { type: 'setStep'; payload: number };

// Reducer function (pure)
function counterReducer(state: State, action: Action): State {
  switch (action.type) {
    case 'increment':
      return { ...state, count: state.count + state.step };
    case 'decrement':
      return { ...state, count: state.count - state.step };
    case 'reset':
      return { ...state, count: 0 };
    case 'setStep':
      return { ...state, step: action.payload };
    default:
      return state;
  }
}

export function Counter() {
  const [state, dispatch] = useReducer(counterReducer, {
    count: 0,
    step: 1,
  });

  return (
    <div>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>

      <input
        type="number"
        value={state.step}
        onChange={(e) =>
          dispatch({ type: 'setStep', payload: Number(e.target.value) })
        }
      />
    </div>
  );
}
```

**When to use useReducer:**
- Multiple related state values
- Complex state update logic
- Next state depends on previous state
- Need to pass dispatch down (instead of callbacks)

### Real-World Example: Form State

```typescript
interface FormState {
  values: {
    name: string;
    email: string;
    password: string;
  };
  errors: {
    name?: string;
    email?: string;
    password?: string;
  };
  isSubmitting: boolean;
  isSubmitted: boolean;
}

type FormAction =
  | { type: 'SET_FIELD'; field: keyof FormState['values']; value: string }
  | { type: 'SET_ERROR'; field: keyof FormState['errors']; error: string }
  | { type: 'CLEAR_ERROR'; field: keyof FormState['errors'] }
  | { type: 'SUBMIT_START' }
  | { type: 'SUBMIT_SUCCESS' }
  | { type: 'SUBMIT_ERROR'; errors: FormState['errors'] }
  | { type: 'RESET' };

const initialState: FormState = {
  values: { name: '', email: '', password: '' },
  errors: {},
  isSubmitting: false,
  isSubmitted: false,
};

function formReducer(state: FormState, action: FormAction): FormState {
  switch (action.type) {
    case 'SET_FIELD':
      return {
        ...state,
        values: { ...state.values, [action.field]: action.value },
      };
    case 'SET_ERROR':
      return {
        ...state,
        errors: { ...state.errors, [action.field]: action.error },
      };
    case 'CLEAR_ERROR':
      const { [action.field]: _, ...restErrors } = state.errors;
      return { ...state, errors: restErrors };
    case 'SUBMIT_START':
      return { ...state, isSubmitting: true };
    case 'SUBMIT_SUCCESS':
      return { ...initialState, isSubmitted: true };
    case 'SUBMIT_ERROR':
      return { ...state, isSubmitting: false, errors: action.errors };
    case 'RESET':
      return initialState;
    default:
      return state;
  }
}

export function RegistrationForm() {
  const [state, dispatch] = useReducer(formReducer, initialState);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    dispatch({ type: 'SUBMIT_START' });

    try {
      await register(state.values);
      dispatch({ type: 'SUBMIT_SUCCESS' });
    } catch (error) {
      dispatch({
        type: 'SUBMIT_ERROR',
        errors: { name: 'Registration failed' },
      });
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={state.values.name}
        onChange={(e) =>
          dispatch({ type: 'SET_FIELD', field: 'name', value: e.target.value })
        }
      />
      {state.errors.name && <span>{state.errors.name}</span>}

      <button disabled={state.isSubmitting}>
        {state.isSubmitting ? 'Submitting...' : 'Submit'}
      </button>
    </form>
  );
}
```

---

## 4. State Lifting

Share state between components by lifting it to common parent (like Angular services but component-scoped).

```typescript
// Parent component holds shared state
export function ParentComponent() {
  const [selectedId, setSelectedId] = useState<number | null>(null);
  const [items] = useState([
    { id: 1, name: 'Item 1' },
    { id: 2, name: 'Item 2' },
  ]);

  const selectedItem = items.find((item) => item.id === selectedId);

  return (
    <div>
      {/* Pass state and setter to children */}
      <ItemList items={items} onSelect={setSelectedId} />
      <ItemDetail item={selectedItem} />
    </div>
  );
}

interface ItemListProps {
  items: Array<{ id: number; name: string }>;
  onSelect: (id: number) => void;
}

function ItemList({ items, onSelect }: ItemListProps) {
  return (
    <ul>
      {items.map((item) => (
        <li key={item.id}>
          <button onClick={() => onSelect(item.id)}>{item.name}</button>
        </li>
      ))}
    </ul>
  );
}

interface ItemDetailProps {
  item?: { id: number; name: string };
}

function ItemDetail({ item }: ItemDetailProps) {
  if (!item) return <p>Select an item</p>;
  return <div>Details: {item.name}</div>;
}
```

**Angular Comparison:**

```typescript
// Angular: Use service for shared state
@Injectable()
export class ItemService {
  private selectedIdSubject = new BehaviorSubject<number | null>(null);
  selectedId$ = this.selectedIdSubject.asObservable();

  setSelectedId(id: number) {
    this.selectedIdSubject.next(id);
  }
}

// React: Lift state to parent or use Context (covered in Module 5)
```

---

## 5. State Normalization

Structure complex state efficiently (like database normalization).

### Problem: Nested Data

```typescript
// L BAD: Deeply nested, hard to update
interface BadState {
  posts: Array<{
    id: number;
    title: string;
    author: {
      id: number;
      name: string;
    };
    comments: Array<{
      id: number;
      text: string;
      author: {
        id: number;
        name: string;
      };
    }>;
  }>;
}

// Updating a comment requires complex nested updates
```

### Solution: Normalized State

```typescript
//  GOOD: Flat structure with IDs as references
interface NormalizedState {
  posts: {
    byId: Record<number, Post>;
    allIds: number[];
  };
  comments: {
    byId: Record<number, Comment>;
    allIds: number[];
  };
  users: {
    byId: Record<number, User>;
    allIds: number[];
  };
}

interface Post {
  id: number;
  title: string;
  authorId: number;
  commentIds: number[];
}

interface Comment {
  id: number;
  text: string;
  authorId: number;
}

interface User {
  id: number;
  name: string;
}

// Easy updates
function updateComment(state: NormalizedState, commentId: number, text: string) {
  return {
    ...state,
    comments: {
      ...state.comments,
      byId: {
        ...state.comments.byId,
        [commentId]: {
          ...state.comments.byId[commentId],
          text,
        },
      },
    },
  };
}
```

---

## 6. Derived State

Calculate values from state instead of storing duplicates.

```typescript
export function ShoppingCart() {
  const [items, setItems] = useState([
    { id: 1, name: 'Product 1', price: 10, quantity: 2 },
    { id: 2, name: 'Product 2', price: 20, quantity: 1 },
  ]);

  // L BAD: Storing derived state
  // const [total, setTotal] = useState(0);
  // useEffect(() => {
  //   setTotal(items.reduce((sum, item) => sum + item.price * item.quantity, 0));
  // }, [items]);

  //  GOOD: Calculate on render (cheap operation)
  const total = items.reduce(
    (sum, item) => sum + item.price * item.quantity,
    0
  );
  const itemCount = items.reduce((count, item) => count + item.quantity, 0);

  return (
    <div>
      <p>Items: {itemCount}</p>
      <p>Total: ${total}</p>
    </div>
  );
}
```

**Rule:** Don't store what you can calculate.

---

## 7. State Best Practices

###  DO

```typescript
// Keep state minimal
const [user, setUser] = useState<User | null>(null);

// Use multiple state variables for unrelated data
const [name, setName] = useState('');
const [age, setAge] = useState(0);

// Functional updates for dependent state
setCount((prev) => prev + 1);

// Immutable updates
setUser({ ...user, name: 'New name' });

// Derive values instead of storing
const fullName = `${firstName} ${lastName}`;
```

### L DON'T

```typescript
// Don't mutate state
user.name = 'New name'; // Bad!
setUser(user); // Won't re-render

// Don't store derived state
const [total, setTotal] = useState(0); // Calculate instead

// Don't use state for values that don't trigger re-renders
const [cache] = useState({}); // Use useRef instead

// Don't initialize state with props without intention
const [value] = useState(props.initialValue); // Only runs once!
```

---

## 8. Custom State Hook

Encapsulate state logic in reusable hooks (like Angular services).

### Example: useLocalStorage

```typescript
import { useState, useEffect } from 'react';

function useLocalStorage<T>(key: string, initialValue: T) {
  // Get from localStorage or use initial value
  const [value, setValue] = useState<T>(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch {
      return initialValue;
    }
  });

  // Update localStorage when value changes
  useEffect(() => {
    try {
      window.localStorage.setItem(key, JSON.stringify(value));
    } catch (error) {
      console.error('Error saving to localStorage:', error);
    }
  }, [key, value]);

  return [value, setValue] as const;
}

// Usage
export function ThemeToggle() {
  const [theme, setTheme] = useLocalStorage<'light' | 'dark'>('theme', 'light');

  return (
    <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
      Current theme: {theme}
    </button>
  );
}
```

---

## Summary

| Concept | React | Angular Equivalent |
|---------|-------|-------------------|
| **Local state** | `useState` | Component properties |
| **Complex state** | `useReducer` | NgRx store |
| **Shared state** | Lift state / Context | Services + RxJS |
| **Derived values** | Calculate on render | Computed properties |
| **Immutability** | Required | Optional |
| **Change detection** | Automatic on setState | Zone.js / OnPush |

**Key Rules:**
1. State updates are immutable
2. Use functional updates when new state depends on old
3. Don't store derived values
4. Lift state to share between components
5. useReducer for complex logic

**Next:** Learn [Effects & Lifecycle í](./04-effects-lifecycle.md)

---

[ê Previous: Components & JSX](./02-components-jsx.md) | [Back to README](./README.md) | [Next: Effects & Lifecycle í](./04-effects-lifecycle.md)
