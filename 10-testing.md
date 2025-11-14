# Module 10: Testing

[← Previous: Component Patterns](./09-component-patterns.md) | [Back to README](./README.md) | [Next: Performance →](./11-performance.md)

## Overview
Master component testing with React Testing Library and Vitest. Test component behavior, user interactions, and async operations. Compare with Angular's Jasmine/Karma.

---

## 1. Setup

```bash
npm install -D vitest jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event
```

**vite.config.ts:**
```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './src/test/setup.ts',
  },
});
```

**src/test/setup.ts:**
```typescript
import { expect, afterEach } from 'vitest';
import { cleanup } from '@testing-library/react';
import * as matchers from '@testing-library/jest-dom/matchers';

expect.extend(matchers);

afterEach(() => {
  cleanup();
});
```

---

## 2. Basic Component Test

```typescript
// Counter.tsx
export function Counter() {
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(c => c + 1)}>Increment</button>
    </div>
  );
}

// Counter.test.tsx
import { render, screen } from '@testing-library/react';
import { userEvent } from '@testing-library/user-event';
import { Counter } from './Counter';

describe('Counter', () => {
  it('renders initial count', () => {
    render(<Counter />);
    expect(screen.getByText('Count: 0')).toBeInTheDocument();
  });

  it('increments count on button click', async () => {
    const user = userEvent.setup();
    render(<Counter />);
    
    await user.click(screen.getByRole('button', { name: /increment/i }));
    
    expect(screen.getByText('Count: 1')).toBeInTheDocument();
  });
});
```

---

## 3. Testing User Interactions

```typescript
export function LoginForm({ onSubmit }: Props) {
  return (
    <form onSubmit={(e) => { e.preventDefault(); onSubmit(); }}>
      <input aria-label="Email" type="email" />
      <input aria-label="Password" type="password" />
      <button type="submit">Login</button>
    </form>
  );
}

// Test
it('submits form with user input', async () => {
  const handleSubmit = vi.fn();
  const user = userEvent.setup();
  
  render(<LoginForm onSubmit={handleSubmit} />);
  
  await user.type(screen.getByLabelText(/email/i), 'test@example.com');
  await user.type(screen.getByLabelText(/password/i), 'password123');
  await user.click(screen.getByRole('button', { name: /login/i }));
  
  expect(handleSubmit).toHaveBeenCalledTimes(1);
});
```

---

## 4. Testing Async Operations

```typescript
export function UserProfile({ userId }: Props) {
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(setUser)
      .finally(() => setIsLoading(false));
  }, [userId]);

  if (isLoading) return <div>Loading...</div>;
  if (!user) return <div>No user found</div>;

  return <div>{user.name}</div>;
}

// Test
import { waitFor } from '@testing-library/react';

it('displays user after loading', async () => {
  global.fetch = vi.fn(() =>
    Promise.resolve({
      json: () => Promise.resolve({ id: 1, name: 'John Doe' }),
    })
  ) as any;

  render(<UserProfile userId={1} />);
  
  expect(screen.getByText(/loading/i)).toBeInTheDocument();
  
  await waitFor(() => {
    expect(screen.getByText('John Doe')).toBeInTheDocument();
  });
  
  expect(global.fetch).toHaveBeenCalledWith('/api/users/1');
});
```

---

## 5. Mocking

### Mock Functions
```typescript
const mockFn = vi.fn();
mockFn('arg');
expect(mockFn).toHaveBeenCalledWith('arg');
```

### Mock Modules
```typescript
vi.mock('./api', () => ({
  fetchUser: vi.fn(() => Promise.resolve({ id: 1, name: 'Mock User' })),
}));
```

---

## 6. Angular vs React Testing

| Angular (Jasmine) | React (RTL + Vitest) |
|-------------------|----------------------|
| `TestBed.configureTestingModule` | `render(<Component />)` |
| `fixture.debugElement.query` | `screen.getByRole()` |
| `fixture.detectChanges()` | Automatic |
| `spyOn` | `vi.fn()` / `vi.spyOn()` |
| `fakeAsync` / `tick` | `waitFor` |

---

## Summary

**Testing Library Philosophy:** Test components like users interact with them (by role, label, text), not implementation details.

**Key APIs:**
- `render()`: Render component
- `screen.getByRole()`: Query by accessibility role
- `userEvent`: Simulate user interactions
- `waitFor()`: Wait for async changes
- `vi.fn()`: Create mock functions

**Best Practices:**
- Test behavior, not implementation
- Use accessible queries (role, label)
- Test user interactions
- Mock external dependencies

**Next:** Learn [Performance →](./11-performance.md)

---

[← Previous: Component Patterns](./09-component-patterns.md) | [Back to README](./README.md) | [Next: Performance →](./11-performance.md)
