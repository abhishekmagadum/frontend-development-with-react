# frontend-development-with-react

## React Frontend Development: 20 Questions and Answers

### 1. What is React?

React is a JavaScript library for building user interfaces using reusable components. It uses a virtual DOM to efficiently update the UI when application state changes.

### 2. What is a component?

A component is a reusable, self-contained piece of UI. Components can be functions or classes and may accept inputs called props.

### 3. What are props?

Props are read-only values passed from a parent component to a child component. They are useful for configuring components and passing data or callback functions.

### 4. What is state?

State is component-managed data that determines how a component renders and behaves. When state changes, React re-renders the component.

### 5. What is the difference between props and state?

Props are passed into a component and are controlled by its parent, while state is managed inside a component. Props should be treated as read-only; state can be updated using state APIs.

### 6. What is JSX?

JSX is a JavaScript syntax extension that resembles HTML. It makes component markup easier to write and is compiled into JavaScript function calls, usually `React.createElement` or the automatic JSX runtime.

### 7. How do you handle events in React?

React events are handled with camel-cased event properties such as `onClick` and `onChange`. Pass a function as the handler rather than a string.

```jsx
<button onClick={() => setCount(count + 1)}>Add</button>
```

### 8. What is the `useState` hook?

`useState` creates a state variable and a function to update it:

```jsx
const [name, setName] = useState("");
```

### 9. What is the `useEffect` hook used for?

`useEffect` runs side effects after rendering, such as fetching data, setting up subscriptions, or updating browser APIs. Its dependency array controls when the effect runs.

### 10. Why are keys used in lists?

Keys help React identify which list items changed, were added, or were removed. They should be stable and unique within the list, not array indexes when items can move or change.

### 11. What is conditional rendering?

Conditional rendering chooses different UI based on conditions, often using ternary expressions or logical operators:

```jsx
{isLoggedIn && <Dashboard />}
{isLoggedIn ? <Dashboard /> : <Login />}
```

### 12. What is lifting state up?

Lifting state up means moving shared state to the nearest common parent component. Child components then receive the state and update functions through props.

### 13. What is context in React?

Context allows data to be shared across a component tree without passing props through every intermediate component. It is useful for themes, authentication, locale, and other application-wide values.

### 14. What is React Router?

React Router is a library for declarative routing in React applications. It maps URLs to components and supports navigation, nested routes, URL parameters, and route layouts.

### 15. What is controlled form input?

In a controlled input, React state is the source of truth for the input value:

```jsx
const [value, setValue] = useState("");
<input value={value} onChange={(event) => setValue(event.target.value)} />
```

### 16. What are React fragments?

A fragment groups multiple elements without adding an extra DOM node:

```jsx
<>
  <h1>Title</h1>
  <p>Content</p>
</>
```

### 17. How can React applications fetch API data?

An application commonly fetches data in `useEffect`, stores the result in state, and renders loading, error, or success UI. Cleanup or an abort mechanism may be used to prevent updates after unmounting.

### 18. What is useMemo?

`useMemo` caches the result of an expensive calculation until dependencies change. It is an optimization and should not replace a clear implementation when the calculation is inexpensive.

### 19. What is code splitting?

Code splitting divides application code into smaller bundles that load when needed. React's `lazy` and `Suspense` APIs can lazy-load components and show fallback UI while they load.

```jsx
const Settings = React.lazy(() => import("./Settings"));
```

### 20. How do you optimize React rendering?

Useful techniques include memoizing stable components or values, keeping state close to where it is used, avoiding unnecessary effects, using correct keys, paginating or virtualizing large lists, and profiling before premature optimization.