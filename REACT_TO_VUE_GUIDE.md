# React to Vue.js: Complete Developer Guide

## Executive Summary for React Developers

Vue.js will feel **familiar yet different**. You'll recognize the patterns but need to adjust your mental model:

- **Philosophy**: Vue embraces **mutable reactivity** vs React's **immutable updates**
- **Templates**: Vue uses **HTML-like templates** vs React's **JSX**
- **Components**: Vue's **Single File Components** vs React's **separate files**
- **State**: Vue's **ref/reactive** vs React's **useState**
- **Effects**: Vue's **watchers** vs React's **useEffect**

---

## Side-by-Side Comparison Table

| Concept | React | Vue 3 (Composition API) |
|---------|--------|---------------------------|
| **Component Definition** | `function MyComponent()` | `<script setup>` |
| **State** | `useState(initialValue)` | `ref(initialValue)` |
| **Derived State** | `useMemo(() => computation)` | `computed(() => computation)` |
| **Side Effects** | `useEffect(() => {}, [deps])` | `watch(source, callback)` |
| **Event Handling** | `onClick={handler}` | `@click="handler"` |
| **Conditional Rendering** | `{condition && <div>content</div>}` | `<div v-if="condition">content</div>` |
| **List Rendering** | `{items.map(item => <li key={item.id}>{item.name}</li>)}` | `<li v-for="item in items" :key="item.id">{{ item.name }}</li>` |
| **Two-way Binding** | `value={state} onChange={setState}` | `v-model="state"` |
| **Component Props** | `function MyComponent({ title, onClick })` | `defineProps(['title', 'onClick'])` |
| **Emit Events** | `onClick()` (call prop function) | `emit('click')` |
| **CSS Styling** | CSS-in-JS or separate CSS files | `<style scoped>` in SFC |

---

## Mental Model Shifts

### 1. **Reactivity Philosophy**

**React (Immutable Updates):**
```jsx
const [count, setCount] = useState(0);
const increment = () => setCount(prev => prev + 1);
```

**Vue (Mutable Reactivity):**
```vue
<script setup>
const count = ref(0);
const increment = () => count.value++;
</script>
```

**Key Insight**: Vue tracks changes automatically through proxies. You **directly mutate** the `.value` property.

### 2. **Component Structure**

**React:**
```jsx
// MyComponent.jsx
import { useState, useMemo } from 'react';
import './MyComponent.css';

function MyComponent({ initialCount = 0 }) {
  const [count, setCount] = useState(initialCount);
  const doubleCount = useMemo(() => count * 2, [count]);

  return (
    <div className="my-component">
      <p>Count: {count}</p>
      <p>Double: {doubleCount}</p>
      <button onClick={() => setCount(prev => prev + 1)}>
        Increment
      </button>
    </div>
  );
}

export default MyComponent;
```

**Vue:**
```vue
<!-- MyComponent.vue -->
<template>
  <div class="my-component">
    <p>Count: {{ count }}</p>
    <p>Double: {{ doubleCount }}</p>
    <button @click="count++">Increment</button>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

const props = defineProps({
  initialCount: { type: Number, default: 0 }
});

const count = ref(props.initialCount);
const doubleCount = computed(() => count.value * 2);
</script>

<style scoped>
.my-component {
  padding: 20px;
  border: 1px solid #ccc;
}
</style>
```

### 3. **Props and Events**

**React:**
```jsx
// Parent Component
function Parent() {
  const [message, setMessage] = useState('');

  return (
    <ChildComponent
      title="Hello"
      onMessageChange={setMessage}
    />
  );
}

// Child Component
function ChildComponent({ title, onMessageChange }) {
  return (
    <div>
      <h1>{title}</h1>
      <input onChange={(e) => onMessageChange(e.target.value)} />
    </div>
  );
}
```

**Vue:**
```vue
<!-- Parent.vue -->
<template>
  <ChildComponent
    title="Hello"
    @message-change="handleMessageChange"
  />
</template>

<script setup>
import { ref } from 'vue';
import ChildComponent from './ChildComponent.vue';

const message = ref('');

function handleMessageChange(newMessage) {
  message.value = newMessage;
}
</script>

<!-- ChildComponent.vue -->
<template>
  <div>
    <h1>{{ title }}</h1>
    <input @input="$emit('message-change', $event.target.value)" />
  </div>
</template>

<script setup>
defineProps(['title']);
defineEmits(['message-change']);
</script>
```

---

## Advanced Patterns Comparison

### 1. **Custom Hooks vs Composables**

**React Custom Hook:**
```jsx
function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);

  const increment = useCallback(() => setCount(prev => prev + 1), []);
  const decrement = useCallback(() => setCount(prev => prev - 1), []);
  const reset = useCallback(() => setCount(initialValue), [initialValue]);

  return { count, increment, decrement, reset };
}

// Usage
function MyComponent() {
  const { count, increment, decrement, reset } = useCounter(5);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}
```

**Vue Composable:**
```vue
<!-- composables/useCounter.js -->
<script>
import { ref } from 'vue';

export function useCounter(initialValue = 0) {
  const count = ref(initialValue);

  const increment = () => count.value++;
  const decrement = () => count.value--;
  const reset = () => count.value = initialValue;

  return { count, increment, decrement, reset };
}
</script>

<!-- MyComponent.vue -->
<template>
  <div>
    <p>Count: {{ count }}</p>
    <button @click="increment">+</button>
    <button @click="decrement">-</button>
    <button @click="reset">Reset</button>
  </div>
</template>

<script setup>
import { useCounter } from '@/composables/useCounter';

const { count, increment, decrement, reset } = useCounter(5);
</script>
```

### 2. **Effect Management**

**React useEffect:**
```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    if (!userId) return;

    setLoading(true);
    fetchUser(userId)
      .then(setUser)
      .finally(() => setLoading(false));
  }, [userId]);

  useEffect(() => {
    const interval = setInterval(() => {
      console.log('Current user:', user?.name);
    }, 1000);

    return () => clearInterval(interval);
  }, [user]);

  return <div>{loading ? 'Loading...' : user?.name}</div>;
}
```

**Vue watchers:**
```vue
<template>
  <div>{{ loading ? 'Loading...' : user?.name }}</div>
</template>

<script setup>
import { ref, watch, onUnmounted } from 'vue';

const props = defineProps(['userId']);
const user = ref(null);
const loading = ref(false);

// Watch for userId changes
watch(() => props.userId, async (newUserId) => {
  if (!newUserId) return;

  loading.value = true;
  try {
    user.value = await fetchUser(newUserId);
  } finally {
    loading.value = false;
  }
}, { immediate: true });

// Watch for user changes
const interval = setInterval(() => {
  console.log('Current user:', user.value?.name);
}, 1000);

onUnmounted(() => {
  clearInterval(interval);
});
</script>
```

---

## Development Workflow Differences

### 1. **Project Structure**

**React:**
```
src/
  components/
    Header.jsx
    Header.css
    Footer.jsx
    Footer.css
  hooks/
    useAuth.js
    useApi.js
  pages/
    Home.jsx
    About.jsx
```

**Vue:**
```
src/
  components/
    Header.vue        # Template + Script + Style in one file
    Footer.vue
  composables/
    useAuth.js
    useApi.js
  pages/
    Home.vue
    About.vue
```

### 2. **State Management**

**React (Context + useReducer):**
```jsx
const AuthContext = createContext();

function AuthProvider({ children }) {
  const [state, dispatch] = useReducer(authReducer, initialState);

  return (
    <AuthContext.Provider value={{ state, dispatch }}>
      {children}
    </AuthContext.Provider>
  );
}

function useAuth() {
  const context = useContext(AuthContext);
  if (!context) throw new Error('useAuth must be used within AuthProvider');
  return context;
}
```

**Vue (Pinia - Vue's official store):**
```js
// stores/auth.js
import { defineStore } from 'pinia';

export const useAuthStore = defineStore('auth', () => {
  const user = ref(null);
  const isAuthenticated = computed(() => !!user.value);

  function login(credentials) {
    // login logic
  }

  function logout() {
    user.value = null;
  }

  return { user, isAuthenticated, login, logout };
});

// In component
const auth = useAuthStore();
```

---

## Quick Migration Checklist

### **Syntax Translations**

- [ ] `className` → `class`
- [ ] `onClick` → `@click`
- [ ] `{expression}` → `{{ expression }}`
- [ ] `{condition && <div>}` → `<div v-if="condition">`
- [ ] `style={{}}` → `:style="{}"`
- [ ] `useState()` → `ref()`
- [ ] `useMemo()` → `computed()`
- [ ] `useEffect()` → `watch()`

### **Mental Model Shifts**

- [ ] **Stop thinking immutably** - Vue embraces mutations
- [ ] **Use `.value`** for accessing ref contents in JavaScript
- [ ] **Templates over JSX** - learn directive syntax
- [ ] **Single File Components** - everything in one `.vue` file
- [ ] **Automatic dependency tracking** - no manual dependency arrays

### **New Concepts to Learn**

- [ ] **Directives**: `v-if`, `v-for`, `v-model`, `v-show`
- [ ] **Event modifiers**: `@click.prevent`, `@keyup.enter`
- [ ] **Scoped slots**: Vue's advanced content projection
- [ ] **Provide/Inject**: Vue's context alternative
- [ ] **Transition components**: Built-in animations

---

## Common Pitfalls for React Developers

### 1. **Forgetting `.value` in JavaScript**
```vue
<script setup>
const count = ref(0);

// Wrong - This won't be reactive
console.log(count);

// Correct - Access the value
console.log(count.value);
</script>
```

### 2. **Using `.value` in templates**
```vue
<template>
  <!-- Wrong - Don't use .value in templates -->
  <p>{{ count.value }}</p>

  <!-- Correct - Vue auto-unwraps refs -->
  <p>{{ count }}</p>
</template>
```

### 3. **Not understanding reactivity**
```vue
<script setup>
const user = ref({ name: 'John', age: 30 });

// Wrong - Breaks reactivity
let userName = user.value.name;

// Correct - Use computed for derived values
const userName = computed(() => user.value.name);
</script>
```

### 4. **Overusing watchers**
```vue
<script setup>
const firstName = ref('');
const lastName = ref('');

// React thinking - using watchers like useEffect
const fullName = ref('');
watch([firstName, lastName], ([first, last]) => {
  fullName.value = `${first} ${last}`;
});

// Vue thinking - use computed
const fullName = computed(() => `${firstName.value} ${lastName.value}`);
</script>
```

---

## Next Steps for Mastery

1. **Practice the TaskManager component** I created for you
2. **Build a form** with validation using Vue patterns
3. **Create composables** to replace your React custom hooks
4. **Learn Vue Router** (similar to React Router)
5. **Explore Pinia** for state management
6. **Try Nuxt.js** (Vue's Next.js equivalent - which you're already using!)

Your React knowledge is a **huge advantage**. You understand component architecture, state management, and modern JavaScript. Vue will feel like a natural evolution rather than a complete paradigm shift.

The key is embracing Vue's **reactive philosophy** and **template-driven approach** while leveraging your existing frontend expertise.