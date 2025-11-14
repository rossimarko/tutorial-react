# Module 9: Component Patterns

[← Previous: Routing](./08-routing.md) | [Back to README](./README.md) | [Next: Testing →](./10-testing.md)

## Overview
Master advanced component patterns: composition over inheritance, Higher-Order Components (HOCs), render props, compound components, and custom hooks for reusable logic.

---

## 1. Composition Over Inheritance

React favors composition. Build complex components by combining simpler ones.

```typescript
// ✅ GOOD: Composition
export function Dialog({ title, children }: Props) {
  return (
    <div className="dialog">
      <h2>{title}</h2>
      <div className="dialog-body">{children}</div>
    </div>
  );
}

export function ConfirmDialog() {
  return (
    <Dialog title="Confirm Action">
      <p>Are you sure?</p>
      <button>Yes</button>
      <button>No</button>
    </Dialog>
  );
}

// ❌ BAD: Inheritance (not used in React)
class BaseDialog extends Component { /* ... */ }
class ConfirmDialog extends BaseDialog { /* ... */ }
```

---

## 2. Higher-Order Components (HOCs)

A function that takes a component and returns a new component with additional props/behavior.

```typescript
// HOC: Add loading state
function withLoading<P extends object>(
  Component: React.ComponentType<P>
) {
  return function WithLoadingComponent(
    props: P & { isLoading: boolean }
  ) {
    const { isLoading, ...rest } = props;

    if (isLoading) {
      return <div>Loading...</div>;
    }

    return <Component {...(rest as P)} />;
  };
}

// Usage
const UserListWithLoading = withLoading(UserList);
<UserListWithLoading users={users} isLoading={isLoading} />
```

### Auth HOC

```typescript
function withAuth<P extends object>(Component: React.ComponentType<P>) {
  return function WithAuthComponent(props: P) {
    const { user } = useAuth();

    if (!user) {
      return <Navigate to="/login" />;
    }

    return <Component {...props} user={user} />;
  };
}

const ProtectedDashboard = withAuth(Dashboard);
```

---

## 3. Render Props

Pass a function as a prop to share logic.

```typescript
interface MouseTrackerProps {
  render: (mouse: { x: number; y: number }) => React.ReactNode;
}

export function MouseTracker({ render }: MouseTrackerProps) {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  useEffect(() => {
    const handleMove = (e: MouseEvent) => {
      setPosition({ x: e.clientX, y: e.clientY });
    };

    window.addEventListener('mousemove', handleMove);
    return () => window.removeEventListener('mousemove', handleMove);
  }, []);

  return <>{render(position)}</>;
}

// Usage
<MouseTracker
  render={({ x, y }) => (
    <div>Mouse position: {x}, {y}</div>
  )}
/>
```

**Modern Alternative: Custom Hook**

```typescript
function useMousePosition() {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  useEffect(() => {
    const handleMove = (e: MouseEvent) => {
      setPosition({ x: e.clientX, y: e.clientY });
    };

    window.addEventListener('mousemove', handleMove);
    return () => window.removeEventListener('mousemove', handleMove);
  }, []);

  return position;
}

// Usage (cleaner)
export function App() {
  const { x, y } = useMousePosition();
  return <div>Mouse: {x}, {y}</div>;
}
```

---

## 4. Compound Components

Components that work together to form a complete UI.

```typescript
interface TabsContextType {
  activeTab: string;
  setActiveTab: (id: string) => void;
}

const TabsContext = createContext<TabsContextType | null>(null);

function Tabs({ children, defaultTab }: Props) {
  const [activeTab, setActiveTab] = useState(defaultTab);

  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      {children}
    </TabsContext.Provider>
  );
}

function TabList({ children }: Props) {
  return <div role="tablist">{children}</div>;
}

function Tab({ id, children }: Props) {
  const context = useContext(TabsContext);
  const isActive = context?.activeTab === id;

  return (
    <button
      role="tab"
      aria-selected={isActive}
      onClick={() => context?.setActiveTab(id)}
    >
      {children}
    </button>
  );
}

function TabPanels({ children }: Props) {
  return <div>{children}</div>;
}

function TabPanel({ id, children }: Props) {
  const context = useContext(TabsContext);
  if (context?.activeTab !== id) return null;
  return <div role="tabpanel">{children}</div>;
}

// Compose compound components
Tabs.List = TabList;
Tabs.Tab = Tab;
Tabs.Panels = TabPanels;
Tabs.Panel = TabPanel;

// Usage
<Tabs defaultTab="profile">
  <Tabs.List>
    <Tabs.Tab id="profile">Profile</Tabs.Tab>
    <Tabs.Tab id="settings">Settings</Tabs.Tab>
  </Tabs.List>
  <Tabs.Panels>
    <Tabs.Panel id="profile"><ProfileContent /></Tabs.Panel>
    <Tabs.Panel id="settings"><SettingsContent /></Tabs.Panel>
  </Tabs.Panels>
</Tabs>
```

---

## 5. Custom Hooks (Best Practice)

Extract and reuse stateful logic.

### useToggle

```typescript
export function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);

  const toggle = () => setValue((v) => !v);
  const setTrue = () => setValue(true);
  const setFalse = () => setValue(false);

  return { value, toggle, setTrue, setFalse } as const;
}

// Usage
const { value: isOpen, toggle, setFalse } = useToggle();
```

### useFetch (Complete)

```typescript
export function useFetch<T>(url: string) {
  const [data, setData] = useState<T | null>(null);
  const [error, setError] = useState<Error | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    const controller = new AbortController();

    fetch(url, { signal: controller.signal })
      .then((res) => res.json())
      .then(setData)
      .catch(setError)
      .finally(() => setIsLoading(false));

    return () => controller.abort();
  }, [url]);

  return { data, error, isLoading };
}
```

---

## Summary

**Patterns:**
- **Composition**: Combine simple components
- **HOC**: Wrap components to add behavior
- **Render Props**: Pass render function
- **Compound Components**: Related components working together
- **Custom Hooks**: Extract reusable logic (preferred)

**Modern Approach:** Custom hooks are preferred over HOCs and render props for most use cases.

**Next:** Learn [Testing →](./10-testing.md)

---

[← Previous: Routing](./08-routing.md) | [Back to README](./README.md) | [Next: Testing →](./10-testing.md)
