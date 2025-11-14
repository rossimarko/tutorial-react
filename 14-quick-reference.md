# Module 14: Angular → React Quick Reference

[← Previous: Exercises](./13-exercises.md) | [Back to README](./README.md)

## Overview
Comprehensive side-by-side comparisons of Angular and React patterns. Quick lookup guide for Angular developers learning React.

---

## 1. Component Definition

| Angular | React |
|---------|-------|
| `@Component` decorator | Function returning JSX |
| Class-based | Functional |
| Template/templateUrl | JSX in return statement |

```typescript
// Angular
@Component({
  selector: 'app-user-card',
  template: `<div>{{ user.name }}</div>`,
})
export class UserCardComponent {
  @Input() user!: User;
}

// React
interface UserCardProps {
  user: User;
}

export function UserCard({ user }: UserCardProps) {
  return <div>{user.name}</div>;
}
```

---

## 2. Data Binding

| Feature | Angular | React |
|---------|---------|-------|
| **Interpolation** | `{{ value }}` | `{value}` |
| **Property binding** | `[prop]="value"` | `prop={value}` |
| **Event binding** | `(click)="handler()"` | `onClick={handler}` |
| **Two-way binding** | `[(ngModel)]="value"` | `value={x} onChange={setX}` |

```typescript
// Angular Two-Way Binding
<input [(ngModel)]="name" />

// React Controlled Component
<input value={name} onChange={(e) => setName(e.target.value)} />
```

---

## 3. Props & Inputs

| Angular | React |
|---------|-------|
| `@Input()` | Props interface |
| `@Output()` EventEmitter | Callback prop |
| Required: `@Input({ required: true })` | Non-optional in interface |
| Default: `@Input() x = 5` | Default parameter `x = 5` |

```typescript
// Angular
export class ChildComponent {
  @Input() name!: string;
  @Input() age = 18;
  @Output() onUpdate = new EventEmitter<string>();

  update() {
    this.onUpdate.emit('data');
  }
}

// React
interface ChildProps {
  name: string;
  age?: number;
  onUpdate: (data: string) => void;
}

export function Child({ name, age = 18, onUpdate }: ChildProps) {
  return <button onClick={() => onUpdate('data')}>Update</button>;
}
```

---

## 4. State Management

| Angular | React |
|---------|-------|
| Component properties | `useState` |
| Change detection | Automatic on setState |
| Mutable | Immutable updates |
| `this.value = x` | `setValue(x)` |

```typescript
// Angular
export class CounterComponent {
  count = 0;

  increment() {
    this.count++; // Mutable
  }
}

// React
export function Counter() {
  const [count, setCount] = useState(0);

  const increment = () => {
    setCount((c) => c + 1); // Immutable
  };

  return <button onClick={increment}>{count}</button>;
}
```

---

## 5. Lifecycle Hooks

| Angular | React Hook Equivalent |
|---------|----------------------|
| `ngOnInit()` | `useEffect(() => {}, [])` |
| `ngOnDestroy()` | `useEffect(() => () => {}, [])` |
| `ngOnChanges()` | `useEffect(() => {}, [dep])` |
| `ngAfterViewInit()` | `useEffect(() => {}, [])` + refs |
| `ngDoCheck()` | `useEffect()` (no deps) |

```typescript
// Angular
export class MyComponent implements OnInit, OnDestroy {
  ngOnInit() {
    console.log('mounted');
  }

  ngOnDestroy() {
    console.log('unmounting');
  }
}

// React
export function MyComponent() {
  useEffect(() => {
    console.log('mounted');
    return () => console.log('unmounting');
  }, []);
}
```

---

## 6. Conditional Rendering

| Angular | React |
|---------|-------|
| `*ngIf="condition"` | `{condition && <Component />}` |
| `*ngIf="x; else y"` | `{x ? <A /> : <B />}` |
| `[ngSwitch]` | `switch` statement or object lookup |

```typescript
// Angular
<div *ngIf="isLoggedIn">Welcome</div>
<div *ngIf="user; else loading">{{ user.name }}</div>
<ng-template #loading>Loading...</ng-template>

// React
{isLoggedIn && <div>Welcome</div>}
{user ? <div>{user.name}</div> : <div>Loading...</div>}

// Early return pattern (preferred)
if (!user) return <div>Loading...</div>;
return <div>{user.name}</div>;
```

---

## 7. List Rendering

| Angular | React |
|---------|-------|
| `*ngFor="let item of items"` | `{items.map(item => ...)}` |
| `trackBy: trackByFn` | `key={item.id}` |
| Index: `let i = index` | `.map((item, i) => ...)` |

```typescript
// Angular
<div *ngFor="let user of users; trackBy: trackById; let i = index">
  {{ i }}: {{ user.name }}
</div>

trackById(index: number, user: User) {
  return user.id;
}

// React
{users.map((user, i) => (
  <div key={user.id}>
    {i}: {user.name}
  </div>
))}
```

---

## 8. Forms

| Feature | Angular | React |
|---------|---------|-------|
| **Two-way binding** | `[(ngModel)]` | `value` + `onChange` |
| **Form control** | `FormControl` | `useState` |
| **Form group** | `FormGroup` | `useForm()` (React Hook Form) |
| **Validation** | `Validators` | Zod + `@hookform/resolvers` |

```typescript
// Angular Template-Driven
<input [(ngModel)]="email" name="email" required email />

// Angular Reactive Forms
this.form = new FormGroup({
  email: new FormControl('', [Validators.required, Validators.email]),
});

// React Controlled Component
<input value={email} onChange={(e) => setEmail(e.target.value)} />

// React Hook Form
const { register } = useForm();
<input {...register('email', { required: true })} />
```

---

## 9. Services vs Hooks/Context

| Angular | React |
|---------|-------|
| `@Injectable()` service | Custom hook or Context |
| Dependency Injection | Context Provider or props |
| `BehaviorSubject` | `useState` in Context |
| `Observable` | State + callbacks |

```typescript
// Angular Service
@Injectable({ providedIn: 'root' })
export class UserService {
  private userSubject = new BehaviorSubject<User | null>(null);
  user$ = this.userSubject.asObservable();

  setUser(user: User) {
    this.userSubject.next(user);
  }
}

// React Context
const UserContext = createContext<UserContextType | null>(null);

export function UserProvider({ children }: Props) {
  const [user, setUser] = useState<User | null>(null);
  return (
    <UserContext.Provider value={{ user, setUser }}>
      {children}
    </UserContext.Provider>
  );
}

export function useUser() {
  return useContext(UserContext);
}
```

---

## 10. HTTP Requests

| Angular | React |
|---------|-------|
| `HttpClient` | `fetch` or `axios` |
| Observable | Promise |
| `subscribe()` | `.then()` or `await` |
| Interceptors | Axios interceptors or manual |

```typescript
// Angular
this.http.get<User>('/api/user/1').subscribe({
  next: (user) => this.user = user,
  error: (err) => this.error = err,
});

// React with fetch
useEffect(() => {
  fetch('/api/user/1')
    .then(res => res.json())
    .then(setUser)
    .catch(setError);
}, []);

// React with React Query (recommended)
const { data: user, error } = useQuery({
  queryKey: ['user', 1],
  queryFn: () => fetch('/api/user/1').then(res => res.json()),
});
```

---

## 11. Routing

| Feature | Angular Router | React Router |
|---------|---------------|--------------|
| **Define routes** | Routes array | `<Routes>` + `<Route>` |
| **Navigate** | `router.navigate(['/path'])` | `navigate('/path')` |
| **Link** | `<a routerLink="/path">` | `<Link to="/path">` |
| **Active link** | `routerLinkActive` | `<NavLink>` |
| **Params** | `route.params` | `useParams()` |
| **Query params** | `route.queryParams` | `useSearchParams()` |
| **Guards** | `CanActivate` | Protected Route HOC |

```typescript
// Angular Routes
const routes: Routes = [
  { path: '', component: HomeComponent },
  { path: 'users/:id', component: UserComponent },
];

// React Routes
<Routes>
  <Route path="/" element={<Home />} />
  <Route path="/users/:id" element={<User />} />
</Routes>

// Angular Navigation
constructor(private router: Router) {}
this.router.navigate(['/users', userId]);

// React Navigation
const navigate = useNavigate();
navigate(`/users/${userId}`);

// Angular Route Params
constructor(private route: ActivatedRoute) {}
this.route.params.subscribe(params => this.id = params['id']);

// React Route Params
const { id } = useParams();
```

---

## 12. Styling

| Angular | React |
|---------|-------|
| Component styles | CSS Modules or styled-components |
| `styles: ['...']` | `import './Component.module.css'` |
| `:host` selector | className on root element |
| ViewEncapsulation | CSS Modules (scoped by default) |

```typescript
// Angular
@Component({
  selector: 'app-button',
  styles: [`.button { color: blue; }`],
})

// React with CSS Modules
import styles from './Button.module.css';

export function Button() {
  return <button className={styles.button}>Click</button>;
}
```

---

## 13. Dependency Injection

| Angular | React |
|---------|-------|
| DI system | Context API or props |
| `constructor(private x: Service)` | `useContext(XContext)` |
| `providedIn: 'root'` | Top-level Provider |
| Module providers | Provider nesting |

```typescript
// Angular
@Injectable({ providedIn: 'root' })
export class AuthService { }

constructor(private auth: AuthService) { }

// React
const AuthContext = createContext<AuthService | null>(null);

<AuthProvider>
  <App />
</AuthProvider>

const auth = useContext(AuthContext);
```

---

## 14. Directives

| Angular Directive | React Equivalent |
|------------------|------------------|
| Structural directives | JSX logic |
| `*ngIf` | `{condition && <Component />}` |
| `*ngFor` | `.map()` |
| `*ngSwitch` | `switch` or ternary |
| Attribute directives | HOC or custom hooks |
| `[ngClass]` | `className={}` with logic |
| `[ngStyle]` | `style={}` object |

```typescript
// Angular
<div [ngClass]="{ active: isActive, disabled: isDisabled }">

// React
<div className={`${isActive ? 'active' : ''} ${isDisabled ? 'disabled' : ''}`}>

// Or with classnames library
<div className={classNames({ active: isActive, disabled: isDisabled })}>
```

---

## 15. Pipes vs Functions

| Angular | React |
|---------|-------|
| `{{ value \| uppercase }}` | `{value.toUpperCase()}` |
| `{{ date \| date:'short' }}` | `{format(date, 'short')}` |
| Custom pipe | Regular function |
| Pure/Impure pipes | useMemo for expensive operations |

```typescript
// Angular Pipe
{{ user.name | uppercase }}

// React Function
{user.name.toUpperCase()}

// Angular Custom Pipe
@Pipe({ name: 'excerpt' })
export class ExcerptPipe {
  transform(value: string, length: number): string {
    return value.substring(0, length) + '...';
  }
}
{{ text | excerpt:50 }}

// React Function
function excerpt(text: string, length: number) {
  return text.substring(0, length) + '...';
}
{excerpt(text, 50)}
```

---

## 16. Change Detection

| Angular | React |
|---------|-------|
| Zone.js automatic | Automatic on setState |
| `ChangeDetectionStrategy.OnPush` | `React.memo` |
| `markForCheck()` | Re-render on state change |
| Immutability recommended | Immutability required |

```typescript
// Angular OnPush
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
})

// React memo
export const MyComponent = React.memo(function MyComponent(props) {
  return <div>{props.value}</div>;
});
```

---

## 17. Testing

| Angular (Jasmine/Karma) | React (Jest/RTL) |
|-------------------------|------------------|
| `TestBed.configureTestingModule` | `render(<Component />)` |
| `fixture.debugElement.query` | `screen.getByRole()` |
| `fixture.detectChanges()` | Automatic |
| `spyOn` | `vi.fn()` / `vi.spyOn()` |
| `fakeAsync` / `tick` | `waitFor()` |

```typescript
// Angular
const fixture = TestBed.createComponent(MyComponent);
const button = fixture.debugElement.query(By.css('button'));
button.nativeElement.click();
fixture.detectChanges();

// React
render(<MyComponent />);
const button = screen.getByRole('button');
await userEvent.click(button);
```

---

## 18. Performance Optimization

| Angular | React |
|---------|-------|
| `OnPush` strategy | `React.memo` |
| `trackBy` in `*ngFor` | `key` prop |
| Lazy loading modules | `React.lazy` + `Suspense` |
| Pure pipes | `useMemo` |
| - | `useCallback` for functions |

```typescript
// Angular Lazy Loading
{
  path: 'admin',
  loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule),
}

// React Lazy Loading
const AdminPage = lazy(() => import('./pages/AdminPage'));

<Suspense fallback={<Loading />}>
  <AdminPage />
</Suspense>
```

---

## 19. Common Patterns Comparison

### Shared State

```typescript
// Angular: Service with BehaviorSubject
@Injectable({ providedIn: 'root' })
export class CartService {
  private itemsSubject = new BehaviorSubject<Item[]>([]);
  items$ = this.itemsSubject.asObservable();

  addItem(item: Item) {
    this.itemsSubject.next([...this.itemsSubject.value, item]);
  }
}

// React: Context API
const CartContext = createContext<CartContextType | null>(null);

export function CartProvider({ children }: Props) {
  const [items, setItems] = useState<Item[]>([]);

  const addItem = (item: Item) => {
    setItems((prev) => [...prev, item]);
  };

  return (
    <CartContext.Provider value={{ items, addItem }}>
      {children}
    </CartContext.Provider>
  );
}
```

### Content Projection

```typescript
// Angular
<ng-content></ng-content>
<ng-content select="[header]"></ng-content>

// React
{children}
{props.header}
```

---

## 20. Migration Checklist

### From Angular to React

- [ ] Replace `@Component` with function components
- [ ] Convert `@Input()` to props interfaces
- [ ] Convert `@Output()` to callback props
- [ ] Replace `ngOnInit` with `useEffect(() => {}, [])`
- [ ] Replace `ngOnDestroy` with cleanup functions
- [ ] Convert services to custom hooks or Context
- [ ] Replace `*ngIf` with conditional rendering
- [ ] Replace `*ngFor` with `.map()`
- [ ] Convert `[(ngModel)]` to controlled components
- [ ] Replace `HttpClient` with fetch or React Query
- [ ] Convert routing to React Router
- [ ] Update testing to React Testing Library

---

## Summary

**Key Mindset Shifts:**
1. **Declarative**: Both are declarative, but React is more JavaScript-centric
2. **Immutability**: React requires immutable updates, Angular recommends it
3. **Composition**: React favors composition over inheritance more strongly
4. **Simplicity**: React has fewer built-in features, more library choices
5. **JSX**: Templates are JavaScript expressions, not separate template language

**Remember:**
- React is a library, not a framework (like Angular)
- You choose routing, state management, and form libraries
- Community conventions matter (hooks over classes, Context over Redux for simple cases)
- TypeScript is not built-in but strongly recommended

**Recommended Stack:**
- **Build**: Vite
- **Routing**: React Router v6
- **Forms**: React Hook Form + Zod
- **Data Fetching**: TanStack Query (React Query)
- **Styling**: CSS Modules or Tailwind
- **State**: useState + Context API (simple) or Zustand/Redux (complex)
- **Testing**: Vitest + React Testing Library

---

## Helpful Resources

- [React Official Docs](https://react.dev) - Best place to start
- [TypeScript React Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)
- [React Router Docs](https://reactrouter.com)
- [TanStack Query Docs](https://tanstack.com/query/latest)
- [React Hook Form](https://react-hook-form.com/)

---

[← Previous: Exercises](./13-exercises.md) | [Back to README](./README.md)
