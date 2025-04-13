## 🔁 Vue Composition API vs React Hooks — Feature Equivalents

| Vue API        | React Equivalent     | Explanation |
|----------------|----------------------|-------------|
| **`ref()`**    | `useRef()` or `useState()` | `ref()` in Vue tracks a **single primitive or object** reactively. In React, use:  <br> - `useRef()` for **non-rerendering mutable values** (e.g., DOM refs or timers)  <br> - `useState()` for **reactive state that causes rerenders** |
| **`reactive()`** | `useState()` (with object) | Vue makes an entire object reactive via Proxy. In React, you use `useState()` and update state immutably:  <br>```js const [form, setForm] = useState({ name: '', age: 0 }) ``` |
| **`computed()`** | `useMemo()`           | `computed()` is used for **derived values** that update reactively. In React, you use `useMemo()` to memoize derived values based on dependencies. |
| **`watch()`**   | `useEffect()`         | `watch()` watches reactive values and runs a side effect. In React, `useEffect()` is used with dependencies to watch for changes.  <br> Vue's `watch(() => state.x, ...)` is like `useEffect(() => {...}, [x])`. |
| **`onMounted()`** | `useEffect(() => {...}, [])` | Vue’s `onMounted()` runs once after the component is mounted. In React, useEffect with an empty dependency array replicates this behavior. |

---

### 🔍 Code Comparison Examples

#### `ref` vs `useState` / `useRef`
**Vue:**
```ts
const count = ref(0)
```

**React:**
```js
const [count, setCount] = useState(0)
// OR
const countRef = useRef(0) // if you don't want re-renders
```

---

#### `computed` vs `useMemo`
**Vue:**
```ts
const double = computed(() => count.value * 2)
```

**React:**
```js
const double = useMemo(() => count * 2, [count])
// [count] means only re-run the useMemo function if count changes.
// [] double will always return the value from the first render
```

---

#### `watch` vs `useEffect`
**Vue:**
```ts
watch(() => user.value.name, (newVal) => {
  console.log('Name changed:', newVal)
})
```

**React:**
```js
useEffect(() => {
  console.log('Name changed:', user.name)
}, [user.name])
// [user.name] means only run this effect when user.name changes
```

---

#### `onMounted` vs `useEffect`
**Vue:**
```ts
onMounted(() => {
  console.log('Component mounted')
})
```

**React:**
```js
useEffect(() => {
  console.log('Component mounted')
}, [])
// let [] empty means runs once when the component loads
```

---

### 🧠 Summary

| Vue | React |
|-----|-------|
| `ref()` | `useRef()` / `useState()` |
| `reactive()` | `useState()` with object |
| `computed()` | `useMemo()` |
| `watch()` | `useEffect()` |
| `onMounted()` | `useEffect(() => {}, [])` |
