# Module 12: Error Handling & Security

[← Previous: Performance](./11-performance.md) | [Back to README](./README.md) | [Next: Exercises →](./13-exercises.md)

## Overview
Implement Error Boundaries, handle errors gracefully, prevent XSS attacks, validate user input, and implement security best practices.

---

## 1. Error Boundaries

Catch JavaScript errors in component tree and display fallback UI.

```typescript
import { Component, ErrorInfo, ReactNode } from 'react';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
}

interface State {
  hasError: boolean;
  error?: Error;
}

export class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    console.error('Error caught by boundary:', error, errorInfo);
    // Send to error reporting service
    // logErrorToService(error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || (
        <div role="alert">
          <h2>Something went wrong</h2>
          <details>
            <summary>Error details</summary>
            <pre>{this.state.error?.message}</pre>
          </details>
          <button onClick={() => this.setState({ hasError: false })}>
            Try again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}

// Usage
<ErrorBoundary>
  <App />
</ErrorBoundary>
```

---

## 2. Async Error Handling

Error boundaries only catch errors in render, not in async code or event handlers.

```typescript
export function AsyncComponent() {
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    fetchData()
      .catch(err => setError(err));
  }, []);

  const handleClick = async () => {
    try {
      await performAction();
    } catch (err) {
      setError(err instanceof Error ? err : new Error('Unknown error'));
    }
  };

  if (error) {
    return <div>Error: {error.message}</div>;
  }

  return <button onClick={handleClick}>Click</button>;
}
```

---

## 3. XSS Prevention

React escapes values by default, but be careful with dangerous patterns.

```typescript
// ✅ SAFE: React escapes by default
export function SafeComponent({ userInput }: { userInput: string }) {
  return <div>{userInput}</div>; // Automatically escaped
}

// ❌ DANGEROUS: dangerouslySetInnerHTML
export function DangerousComponent({ html }: { html: string }) {
  return <div dangerouslySetInnerHTML={{ __html: html }} />; // XSS risk!
}

// ✅ SAFE: Sanitize HTML before rendering
import DOMPurify from 'dompurify';

export function SafeHTMLComponent({ html }: { html: string }) {
  const sanitized = DOMPurify.sanitize(html);
  return <div dangerouslySetInnerHTML={{ __html: sanitized }} />;
}
```

---

## 4. Input Validation

Always validate and sanitize user input.

```typescript
import { z } from 'zod';

const emailSchema = z.string().email();
const urlSchema = z.string().url();

export function validateEmail(email: string): boolean {
  try {
    emailSchema.parse(email);
    return true;
  } catch {
    return false;
  }
}

// Use in form
export function SignupForm() {
  const [email, setEmail] = useState('');
  const [error, setError] = useState('');

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    
    if (!validateEmail(email)) {
      setError('Invalid email address');
      return;
    }

    // Safe to submit
  };

  return <form onSubmit={handleSubmit}>{/* ... */}</form>;
}
```

---

## 5. Authentication Security

```typescript
// Store tokens securely
// ❌ BAD: localStorage is vulnerable to XSS
localStorage.setItem('token', token);

// ✅ BETTER: HttpOnly cookies (set by server)
// Can't be accessed by JavaScript

// ✅ GOOD: Session storage (cleared on tab close)
sessionStorage.setItem('token', token);

// Protected API requests
export async function fetchProtectedData() {
  const token = sessionStorage.getItem('token');
  
  const response = await fetch('/api/protected', {
    headers: {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json',
    },
    credentials: 'include', // Include cookies
  });

  if (response.status === 401) {
    // Redirect to login
    window.location.href = '/login';
    throw new Error('Unauthorized');
  }

  return response.json();
}
```

---

## 6. CSRF Protection

```typescript
// Include CSRF token in requests
export async function postData(data: any) {
  const csrfToken = document.querySelector('meta[name="csrf-token"]')?.getAttribute('content');

  const response = await fetch('/api/data', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-CSRF-Token': csrfToken || '',
    },
    body: JSON.stringify(data),
  });

  return response.json();
}
```

---

## 7. Content Security Policy

Add CSP headers to prevent XSS and other attacks.

```html
<!-- index.html -->
<meta 
  http-equiv="Content-Security-Policy" 
  content="default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';"
/>
```

---

## 8. Security Best Practices

1. **Escape user input** (React does this by default)
2. **Sanitize HTML** if using dangerouslySetInnerHTML
3. **Validate all input** on both client and server
4. **Use HTTPS** in production
5. **HttpOnly cookies** for tokens
6. **CSRF tokens** for state-changing requests
7. **Content Security Policy** headers
8. **Avoid eval()** and inline scripts
9. **Keep dependencies updated**
10. **Regular security audits** (`npm audit`)

---

## 9. Error Logging Services

Integrate error tracking for production.

```typescript
// Example with Sentry
import * as Sentry from '@sentry/react';

Sentry.init({
  dsn: 'YOUR_SENTRY_DSN',
  environment: import.meta.env.MODE,
  integrations: [new Sentry.BrowserTracing()],
  tracesSampleRate: 1.0,
});

// In Error Boundary
componentDidCatch(error: Error, errorInfo: ErrorInfo) {
  Sentry.captureException(error, { contexts: { react: { errorInfo } } });
}
```

---

## Summary

**Error Handling:**
- Error Boundaries for render errors
- Try-catch for async errors
- Graceful error display

**Security:**
- XSS prevention (escape, sanitize)
- Input validation (client + server)
- Authentication (HttpOnly cookies)
- CSRF protection
- CSP headers
- HTTPS only

**Next:** Practice with [Exercises →](./13-exercises.md)

---

[← Previous: Performance](./11-performance.md) | [Back to README](./README.md) | [Next: Exercises →](./13-exercises.md)
