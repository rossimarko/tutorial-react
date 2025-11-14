# Module 2: Components & JSX

[ê Previous: Project Setup](./01-project-setup.md) | [Back to README](./README.md) | [Next: State Management í](./03-state-management.md)

## Overview
Master functional components, JSX syntax, props with TypeScript, and children patterns. Compare with Angular's component model.

---

## 1. Functional Components

React components are JavaScript functions that return JSX. No decorators or classes needed.

### Basic Component

```typescript
//  Modern React (function declaration)
export function Welcome() {
  return <h1>Hello, World!</h1>;
}

//  Also valid (arrow function)
export const Welcome = () => {
  return <h1>Hello, World!</h1>;
};

// L Deprecated: React.FC
export const Welcome: React.FC = () => {
  return <h1>Hello, World!</h1>;
};
```

**Angular Comparison:**

```typescript
// Angular
@Component({
  selector: 'app-welcome',
  template: '<h1>Hello, World!</h1>',
})
export class WelcomeComponent {}

// React
export function Welcome() {
  return <h1>Hello, World!</h1>;
}
```

**Why no `React.FC`?** It adds unnecessary complexity and doesn't properly type `children`.

---

## 2. JSX Fundamentals

JSX is JavaScript XML syntax that compiles to `React.createElement()` calls. It's not a string templateit's JavaScript.

### JSX vs HTML

```typescript
export function Example() {
  const user = { name: 'John', age: 30 };
  const isLoggedIn = true;

  return (
    <div>
      {/* JavaScript expressions in {} */}
      <h1>Welcome, {user.name}!</h1>
      <p>Age: {user.age * 2}</p>

      {/* Attributes use camelCase */}
      <button onClick={() => alert('Clicked')}>Click</button>
      <label htmlFor="name">Name:</label>
      <input className="input" id="name" />

      {/* Inline styles as objects */}
      <div style={{ backgroundColor: 'blue', fontSize: '16px' }}>
        Styled div
      </div>

      {/* Conditional rendering */}
      {isLoggedIn && <p>You are logged in</p>}
      {isLoggedIn ? <p>Welcome back!</p> : <p>Please log in</p>}
    </div>
  );
}
```

**Key Differences:**

| HTML | JSX |
|------|-----|
| `class="btn"` | `className="btn"` |
| `for="input"` | `htmlFor="input"` |
| `onclick="..."` | `onClick={...}` |
| `<input>` | `<input />` (self-closing) |
| `style="color: red"` | `style={{ color: 'red' }}` |

**Angular Template Comparison:**

```typescript
// Angular template
<div>
  <h1>Welcome, {{ user.name }}!</h1>
  <p *ngIf="isLoggedIn">You are logged in</p>
  <button (click)="handleClick()">Click</button>
</div>

// React JSX
<div>
  <h1>Welcome, {user.name}!</h1>
  {isLoggedIn && <p>You are logged in</p>}
  <button onClick={handleClick}>Click</button>
</div>
```

---

## 3. Props with TypeScript

Props are component inputs (like Angular's `@Input()`). Always define interfaces for type safety.

### Props Interface

```typescript
interface UserCardProps {
  name: string;
  age: number;
  email?: string; // Optional
  isActive: boolean;
  onDelete: (id: number) => void; // Callback
}

export function UserCard({ name, age, email, isActive, onDelete }: UserCardProps) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
      {email && <p>Email: {email}</p>}
      <span>{isActive ? 'Active' : 'Inactive'}</span>
      <button onClick={() => onDelete(123)}>Delete</button>
    </div>
  );
}

// Usage
<UserCard
  name="John Doe"
  age={30}
  isActive={true}
  onDelete={(id) => console.log('Delete', id)}
/>
```

**Angular Comparison:**

```typescript
// Angular
export class UserCardComponent {
  @Input() name!: string;
  @Input() age!: number;
  @Input() email?: string;
  @Input() isActive!: boolean;
  @Output() delete = new EventEmitter<number>();

  handleDelete() {
    this.delete.emit(123);
  }
}

// React
interface UserCardProps {
  name: string;
  age: number;
  email?: string;
  isActive: boolean;
  onDelete: (id: number) => void;
}

export function UserCard(props: UserCardProps) { /* ... */ }
```

### Default Props

```typescript
interface ButtonProps {
  label: string;
  variant?: 'primary' | 'secondary';
  disabled?: boolean;
}

//  Method 1: Default parameters
export function Button({
  label,
  variant = 'primary',
  disabled = false,
}: ButtonProps) {
  return <button disabled={disabled}>{label}</button>;
}

//  Method 2: Destructuring with defaults
export function Button(props: ButtonProps) {
  const { label, variant = 'primary', disabled = false } = props;
  return <button disabled={disabled}>{label}</button>;
}
```

### Props Spreading

```typescript
interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  label: string;
}

export function Input({ label, ...inputProps }: InputProps) {
  return (
    <div>
      <label>{label}</label>
      {/* Spread remaining props to input */}
      <input {...inputProps} />
    </div>
  );
}

// Usage: All HTML input props work
<Input
  label="Email"
  type="email"
  placeholder="Enter email"
  required
  maxLength={50}
/>
```

---

## 4. Children Props

`children` is a special prop for nested content (like Angular's `<ng-content>`).

### Basic Children

```typescript
interface CardProps {
  title: string;
  children: React.ReactNode; // Any renderable content
}

export function Card({ title, children }: CardProps) {
  return (
    <div className="card">
      <h3>{title}</h3>
      <div className="card-body">{children}</div>
    </div>
  );
}

// Usage
<Card title="User Info">
  <p>Name: John</p>
  <p>Age: 30</p>
  <button>Edit</button>
</Card>
```

**Angular Comparison:**

```typescript
// Angular
@Component({
  selector: 'app-card',
  template: `
    <div class="card">
      <h3>{{ title }}</h3>
      <div class="card-body">
        <ng-content></ng-content>
      </div>
    </div>
  `,
})
export class CardComponent {
  @Input() title!: string;
}

// React
interface CardProps {
  title: string;
  children: React.ReactNode;
}

export function Card({ title, children }: CardProps) {
  return (
    <div className="card">
      <h3>{title}</h3>
      <div className="card-body">{children}</div>
    </div>
  );
}
```

### Named Slots (Multiple Children)

```typescript
interface LayoutProps {
  header: React.ReactNode;
  sidebar: React.ReactNode;
  children: React.ReactNode; // Main content
}

export function Layout({ header, sidebar, children }: LayoutProps) {
  return (
    <div className="layout">
      <header>{header}</header>
      <aside>{sidebar}</aside>
      <main>{children}</main>
    </div>
  );
}

// Usage
<Layout
  header={<h1>My App</h1>}
  sidebar={<nav>Menu</nav>}
>
  <p>Main content here</p>
</Layout>
```

**Angular Named Slots:**

```typescript
// Angular
<ng-content select="[header]"></ng-content>
<ng-content select="[sidebar]"></ng-content>
<ng-content></ng-content>

// React (just use props)
<Layout header={...} sidebar={...}>...</Layout>
```

### Children Utilities

```typescript
import { Children, isValidElement } from 'react';

interface ListProps {
  children: React.ReactNode;
}

export function List({ children }: ListProps) {
  // Count children
  const count = Children.count(children);

  // Map over children
  const items = Children.map(children, (child, index) => {
    if (isValidElement(child)) {
      return <li key={index}>{child}</li>;
    }
    return null;
  });

  return (
    <div>
      <p>Total items: {count}</p>
      <ul>{items}</ul>
    </div>
  );
}
```

---

## 5. Conditional Rendering

React uses JavaScript for conditionals (no `*ngIf` directive).

### Common Patterns

```typescript
interface DashboardProps {
  user: User | null;
  isLoading: boolean;
  error: Error | null;
}

export function Dashboard({ user, isLoading, error }: DashboardProps) {
  // Early return pattern
  if (isLoading) {
    return <div>Loading...</div>;
  }

  if (error) {
    return <div>Error: {error.message}</div>;
  }

  if (!user) {
    return <div>Please log in</div>;
  }

  // Main render
  return (
    <div>
      <h1>Welcome, {user.name}</h1>

      {/* Logical AND (&&) */}
      {user.isAdmin && <button>Admin Panel</button>}

      {/* Ternary operator */}
      {user.isPremium ? (
        <span className="badge">Premium</span>
      ) : (
        <button>Upgrade</button>
      )}

      {/* Null coalescing */}
      <p>Email: {user.email ?? 'Not provided'}</p>

      {/* Optional chaining */}
      <p>City: {user.address?.city}</p>
    </div>
  );
}
```

**Angular Comparison:**

```typescript
// Angular
<div *ngIf="isLoading">Loading...</div>
<div *ngIf="error">Error: {{ error.message }}</div>
<div *ngIf="user">
  <h1>Welcome, {{ user.name }}</h1>
  <button *ngIf="user.isAdmin">Admin Panel</button>
  <span *ngIf="user.isPremium; else upgrade">Premium</span>
  <ng-template #upgrade><button>Upgrade</button></ng-template>
</div>

// React
if (isLoading) return <div>Loading...</div>;
if (error) return <div>Error: {error.message}</div>;
if (!user) return null;

return (
  <div>
    <h1>Welcome, {user.name}</h1>
    {user.isAdmin && <button>Admin Panel</button>}
    {user.isPremium ? <span>Premium</span> : <button>Upgrade</button>}
  </div>
);
```

### Switch Statement Pattern

```typescript
type Status = 'idle' | 'loading' | 'success' | 'error';

interface StatusDisplayProps {
  status: Status;
  data?: string;
  error?: Error;
}

export function StatusDisplay({ status, data, error }: StatusDisplayProps) {
  switch (status) {
    case 'idle':
      return <div>Ready to start</div>;
    case 'loading':
      return <div>Loading...</div>;
    case 'success':
      return <div>Data: {data}</div>;
    case 'error':
      return <div>Error: {error?.message}</div>;
    default:
      return null;
  }
}
```

---

## 6. List Rendering

Use `Array.map()` to render lists (like Angular's `*ngFor`).

### Basic List

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

interface UserListProps {
  users: User[];
}

export function UserList({ users }: UserListProps) {
  // Early return for empty list
  if (users.length === 0) {
    return <p>No users found</p>;
  }

  return (
    <ul>
      {users.map((user) => (
        // Key prop is required (like trackBy in Angular)
        <li key={user.id}>
          {user.name} - {user.email}
        </li>
      ))}
    </ul>
  );
}
```

**Angular Comparison:**

```typescript
// Angular
<ul>
  <li *ngFor="let user of users; trackBy: trackById">
    {{ user.name }} - {{ user.email }}
  </li>
</ul>

trackById(index: number, user: User): number {
  return user.id;
}

// React
<ul>
  {users.map((user) => (
    <li key={user.id}>
      {user.name} - {user.email}
    </li>
  ))}
</ul>
```

### Keys Importance

```typescript
// L BAD: Using index as key (anti-pattern)
{users.map((user, index) => (
  <li key={index}>{user.name}</li>
))}

//  GOOD: Using unique ID
{users.map((user) => (
  <li key={user.id}>{user.name}</li>
))}

//  GOOD: Composite key if no ID
{users.map((user) => (
  <li key={`${user.email}-${user.name}`}>{user.name}</li>
))}
```

**Why keys matter:** React uses keys to identify which items changed/added/removed. Wrong keys = bugs and performance issues.

### Complex List with Actions

```typescript
interface Product {
  id: number;
  name: string;
  price: number;
  inStock: boolean;
}

interface ProductListProps {
  products: Product[];
  onAddToCart: (id: number) => void;
  onDelete: (id: number) => void;
}

export function ProductList({ products, onAddToCart, onDelete }: ProductListProps) {
  return (
    <div>
      {products.length === 0 ? (
        <p>No products available</p>
      ) : (
        <ul>
          {products.map((product) => (
            <li key={product.id}>
              <h3>{product.name}</h3>
              <p>${product.price}</p>
              {product.inStock ? (
                <button onClick={() => onAddToCart(product.id)}>
                  Add to Cart
                </button>
              ) : (
                <span>Out of Stock</span>
              )}
              <button onClick={() => onDelete(product.id)}>Delete</button>
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

---

## 7. Event Handling

React uses camelCase event handlers with function references (not strings).

### Basic Events

```typescript
export function EventExample() {
  // Handler function
  const handleClick = () => {
    alert('Button clicked!');
  };

  const handleInput = (event: React.ChangeEvent<HTMLInputElement>) => {
    console.log('Input value:', event.target.value);
  };

  const handleSubmit = (event: React.FormEvent<HTMLFormElement>) => {
    event.preventDefault(); // Prevent page reload
    console.log('Form submitted');
  };

  return (
    <div>
      {/* Inline handler */}
      <button onClick={() => alert('Inline')}>Inline</button>

      {/* Function reference */}
      <button onClick={handleClick}>Click Me</button>

      {/* Event object */}
      <input type="text" onChange={handleInput} />

      {/* Form submission */}
      <form onSubmit={handleSubmit}>
        <button type="submit">Submit</button>
      </form>
    </div>
  );
}
```

**Angular Comparison:**

```typescript
// Angular
<button (click)="handleClick()">Click</button>
<input (input)="handleInput($event)" />
<form (submit)="handleSubmit($event)">

// React
<button onClick={handleClick}>Click</button>
<input onChange={handleInput} />
<form onSubmit={handleSubmit}>
```

### Event Types

```typescript
export function TypedEvents() {
  // Mouse events
  const handleMouseEvent = (e: React.MouseEvent<HTMLButtonElement>) => {
    console.log('Clicked at:', e.clientX, e.clientY);
  };

  // Keyboard events
  const handleKeyPress = (e: React.KeyboardEvent<HTMLInputElement>) => {
    if (e.key === 'Enter') {
      console.log('Enter pressed');
    }
  };

  // Focus events
  const handleFocus = (e: React.FocusEvent<HTMLInputElement>) => {
    console.log('Input focused');
  };

  return (
    <div>
      <button onClick={handleMouseEvent}>Click</button>
      <input onKeyDown={handleKeyPress} onFocus={handleFocus} />
    </div>
  );
}
```

### Event Handler with Parameters

```typescript
interface ItemProps {
  items: string[];
  onItemClick: (item: string, index: number) => void;
}

export function ItemList({ items, onItemClick }: ItemProps) {
  return (
    <ul>
      {items.map((item, index) => (
        <li key={index}>
          {/* Arrow function to pass parameters */}
          <button onClick={() => onItemClick(item, index)}>
            {item}
          </button>
        </li>
      ))}
    </ul>
  );
}
```

---

## 8. Component Composition

Build complex UIs by composing simple components (React's core philosophy).

### Example: Reusable Button

```typescript
// Button.tsx
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  children: React.ReactNode;
}

export function Button({
  variant = 'primary',
  size = 'md',
  children,
  className = '',
  ...rest
}: ButtonProps) {
  const baseClass = 'btn';
  const variantClass = `btn--${variant}`;
  const sizeClass = `btn--${size}`;

  return (
    <button
      className={`${baseClass} ${variantClass} ${sizeClass} ${className}`}
      {...rest}
    >
      {children}
    </button>
  );
}

// Usage
<Button variant="primary" size="lg" onClick={handleClick}>
  Save
</Button>
<Button variant="danger" disabled>
  Delete
</Button>
```

---

## 9. Fragments

Group elements without adding extra DOM nodes.

```typescript
// L BAD: Extra div
export function List() {
  return (
    <div>
      <li>Item 1</li>
      <li>Item 2</li>
    </div>
  );
}

//  GOOD: Fragment (no extra DOM node)
export function List() {
  return (
    <>
      <li>Item 1</li>
      <li>Item 2</li>
    </>
  );
}

//  GOOD: Long syntax (when key needed)
export function List({ items }: { items: string[] }) {
  return (
    <>
      {items.map((item, index) => (
        <React.Fragment key={index}>
          <dt>{item}</dt>
          <dd>Description</dd>
        </React.Fragment>
      ))}
    </>
  );
}
```

---

## Summary

| Angular | React |
|---------|-------|
| `@Component` decorator | Function returning JSX |
| `@Input()` | Props interface |
| `@Output()` EventEmitter | Callback props |
| `<ng-content>` | `children` prop |
| `*ngIf` | `{condition && <Component />}` |
| `*ngFor` | `{array.map(...)}` |
| `(click)="handler()"` | `onClick={handler}` |
| `{{ value }}` | `{value}` |
| `[attr]="value"` | `attr={value}` |

**Key Takeaways:**
- Components are functions returning JSX
- Props = inputs, children = nested content
- JSX is JavaScript (use `{}` for expressions)
- Always use keys for lists
- Type everything with TypeScript interfaces

**Next:** Learn [State Management í](./03-state-management.md)

---

[ê Previous: Project Setup](./01-project-setup.md) | [Back to README](./README.md) | [Next: State Management í](./03-state-management.md)
