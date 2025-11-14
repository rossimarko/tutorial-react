# React 19+ Tutorial for Angular Developers

> A comprehensive TypeScript-first React tutorial designed for experienced Angular/.NET/SQL Server developers. Focus on functional components, modern hooks, and practical patterns.

## Prerequisites
- Angular, TypeScript, .NET, SQL Server experience
- Node.js 18+ installed
- VS Code (recommended)

## Tutorial Modules

### Getting Started
1. [**Project Setup**](./01-project-setup.md)
   - Vite + React + TypeScript
   - ESLint, Prettier, folder structure
   - tsconfig strict mode

### Core Concepts
2. [**Components & JSX**](./02-components-jsx.md)
   - Functional components vs Angular @Component
   - JSX syntax, Props, Children patterns

3. [**State Management**](./03-state-management.md)
   - useState, useReducer
   - State normalization, Angular services comparison

4. [**Effects & Lifecycle**](./04-effects-lifecycle.md)
   - useEffect, cleanup functions
   - Dependency arrays, lifecycle hook equivalents

### Advanced Topics
5. [**Advanced Hooks**](./05-advanced-hooks.md)
   - useMemo, useCallback, useRef, forwardRef
   - Context API vs Angular DI

6. [**Forms & Validation**](./06-forms-validation.md)
   - Controlled components (ngModel equivalent)
   - React Hook Form integration

7. [**Data Fetching**](./07-data-fetching.md)
   - fetch API with useEffect
   - Loading/error states, React Query

8. [**Routing**](./08-routing.md)
   - React Router v6
   - Lazy loading, Angular Router comparison

### Best Practices
9. [**Component Patterns**](./09-component-patterns.md)
   - Composition, HOCs, render props
   - Custom hooks for reusable logic

10. [**Testing**](./10-testing.md)
    - React Testing Library + Jest
    - Jasmine/Karma vs Jest/RTL

11. [**Performance & Code Splitting**](./11-performance.md)
    - React.lazy, Suspense
    - Bundle optimization, virtual scrolling

12. [**Error Handling & Security**](./12-error-handling-security.md)
    - Error Boundaries
    - XSS prevention, CSP headers

### Practice
13. [**Exercises**](./13-exercises.md)
    - 5 hands-on exercises with solutions
    - Progressive difficulty

14. [**Angular → React Quick Reference**](./14-quick-reference.md)
    - Side-by-side comparisons
    - Common patterns translation

## Learning Path

**Beginner Track** (Modules 1-4)
→ Core concepts, components, state, effects

**Intermediate Track** (Modules 5-8)
→ Advanced hooks, forms, data fetching, routing

**Advanced Track** (Modules 9-12)
→ Patterns, testing, performance, security

**Practical Application** (Modules 13-14)
→ Exercises and quick reference

## Key Differences: Angular vs React

| Aspect | Angular | React |
|--------|---------|-------|
| **Architecture** | Full framework | Library (view layer) |
| **Data Binding** | Two-way [(ngModel)] | One-way (controlled) |
| **State** | Services + RxJS | Hooks + Context |
| **Templates** | HTML + directives | JSX (JavaScript) |
| **Dependency Injection** | Built-in DI system | Context API / props |
| **CLI** | Angular CLI | Vite / CRA |
| **Learning Curve** | Steeper | Gentler |

## Coding Standards

All tutorial code follows these conventions:

```typescript
// ✅ DO: Function component with TypeScript
interface UserProps {
  name: string;
  onUpdate: (id: number) => void;
}

export const UserProfile = ({ name, onUpdate }: UserProps) => {
  const [count, setCount] = useState(0);

  return <div>{name}: {count}</div>;
};

// ❌ DON'T: React.FC (deprecated), any types
const UserProfile: React.FC<any> = (props) => { /* ... */ };
```

### Rules
- **TypeScript**: Strict mode, explicit types
- **Hooks**: Top-level only, dependency arrays
- **Naming**: PascalCase components, camelCase functions
- **Files**: ComponentName.tsx, matching exports

## Resources

- [React Official Docs](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Vite Guide](https://vitejs.dev/guide/)
- [React Router](https://reactrouter.com)

## Getting Started

```bash
# Start with Module 1
npm create vite@latest my-react-app -- --template react-ts
cd my-react-app
npm install
npm run dev
```

Then follow along with each module's exercises and examples.

---

**Tutorial Philosophy**: Concise explanations + practical examples + Angular comparisons = Fast learning for experienced developers.
