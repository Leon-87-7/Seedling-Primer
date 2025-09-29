<template>
  <div class="demo-container">
    <h2>🔥 Advanced Vue Features (React Developer Edition)</h2>

    <!-- 1. Two-way binding vs controlled components -->
    <section class="feature-demo">
      <h3>1. Two-way Binding vs Controlled Components</h3>
      <div class="code-comparison">
        <div class="react-way">
          <h4>React Way (Controlled Component)</h4>
          <pre><code>const [text, setText] = useState('');
&lt;input
  value={text}
  onChange={(e) => setText(e.target.value)}
/></code></pre>
        </div>
        <div class="vue-way">
          <h4>Vue Way (v-model)</h4>
          <pre><code>const text = ref('');
&lt;input v-model="text" /></code></pre>
        </div>
      </div>
      <div class="live-demo">
        <input v-model="demoText" placeholder="Type something..." />
        <p>You typed: "{{ demoText }}"</p>
      </div>
    </section>

    <!-- 2. Computed properties vs useMemo -->
    <section class="feature-demo">
      <h3>2. Computed Properties vs useMemo</h3>
      <div class="code-comparison">
        <div class="react-way">
          <h4>React (useMemo)</h4>
          <pre><code>const expensiveValue = useMemo(() => {
  return items.filter(item =>
    item.name.includes(filter)
  ).length;
}, [items, filter]);</code></pre>
        </div>
        <div class="vue-way">
          <h4>Vue (computed)</h4>
          <pre><code>const expensiveValue = computed(() => {
  return items.value.filter(item =>
    item.name.includes(filter.value)
  ).length;
});</code></pre>
        </div>
      </div>
      <div class="live-demo">
        <input v-model="filter" placeholder="Filter items..." />
        <p>Items containing "{{ filter }}": {{ filteredCount }}</p>
        <p>Computation ran {{ computationCount }} times</p>
      </div>
    </section>

    <!-- 3. Conditional rendering patterns -->
    <section class="feature-demo">
      <h3>3. Conditional Rendering</h3>
      <div class="code-comparison">
        <div class="react-way">
          <h4>React (JSX Expressions)</h4>
          <pre><code>{isLoggedIn && &lt;Dashboard /&gt;}
{loading ? &lt;Spinner /&gt; : &lt;Content /&gt;}
{error && &lt;ErrorMessage /&gt;}</code></pre>
        </div>
        <div class="vue-way">
          <h4>Vue (Directives)</h4>
          <pre><code>&lt;Dashboard v-if="isLoggedIn" /&gt;
&lt;Spinner v-if="loading" /&gt;
&lt;Content v-else /&gt;
&lt;ErrorMessage v-if="error" /&gt;</code></pre>
        </div>
      </div>
      <div class="live-demo">
        <label>
          <input type="checkbox" v-model="isLoggedIn" />
          Logged In
        </label>
        <label>
          <input type="checkbox" v-model="loading" />
          Loading
        </label>
        <label>
          <input type="checkbox" v-model="hasError" />
          Has Error
        </label>

        <div class="conditional-content">
          <div v-if="hasError" class="error">❌ Error occurred!</div>
          <div v-else-if="loading" class="loading">⏳ Loading...</div>
          <div v-else-if="isLoggedIn" class="dashboard">🎉 Welcome to Dashboard!</div>
          <div v-else class="login">🔑 Please log in</div>
        </div>
      </div>
    </section>

    <!-- 4. Event handling with modifiers -->
    <section class="feature-demo">
      <h3>4. Event Handling & Modifiers</h3>
      <div class="code-comparison">
        <div class="react-way">
          <h4>React</h4>
          <pre><code>const handleSubmit = (e) => {
  e.preventDefault();
  // handle submit
};

const handleKeyPress = (e) => {
  if (e.key === 'Enter') {
    handleSubmit(e);
  }
};</code></pre>
        </div>
        <div class="vue-way">
          <h4>Vue (Event Modifiers)</h4>
          <pre><code>// Automatic preventDefault
@submit.prevent="handleSubmit"

// Listen only for Enter key
@keyup.enter="handleSubmit"</code></pre>
        </div>
      </div>
      <div class="live-demo">
        <form @submit.prevent="handleFormSubmit">
          <input
            v-model="formData.name"
            @keyup.enter="handleFormSubmit"
            placeholder="Press Enter or click Submit"
          />
          <button type="submit">Submit</button>
        </form>
        <p v-if="lastSubmission">Last submission: {{ lastSubmission }}</p>
      </div>
    </section>

    <!-- 5. Watchers vs useEffect -->
    <section class="feature-demo">
      <h3>5. Watchers vs useEffect</h3>
      <div class="code-comparison">
        <div class="react-way">
          <h4>React (useEffect)</h4>
          <pre><code>useEffect(() => {
  localStorage.setItem('count', count);
}, [count]);

useEffect(() => {
  const timer = setInterval(() => {
    setTime(new Date());
  }, 1000);
  return () => clearInterval(timer);
}, []);</code></pre>
        </div>
        <div class="vue-way">
          <h4>Vue (watch)</h4>
          <pre><code>watch(count, (newVal) => {
  localStorage.setItem('count', newVal);
});

const timer = setInterval(() => {
  time.value = new Date();
}, 1000);
onUnmounted(() => clearInterval(timer));</code></pre>
        </div>
      </div>
      <div class="live-demo">
        <button @click="watchedCount++">
          Watched Count: {{ watchedCount }}
        </button>
        <p>Current Time: {{ currentTime.toLocaleTimeString() }}</p>
        <p>Watch fired {{ watchCount }} times</p>
      </div>
    </section>

    <!-- 6. Component communication -->
    <section class="feature-demo">
      <h3>6. Component Communication</h3>
      <div class="live-demo">
        <ChildCommunicationDemo
          :count="parentCount"
          @increment="parentCount++"
          @decrement="parentCount--"
          @custom-event="handleCustomEvent"
        />
        <p>Parent count: {{ parentCount }}</p>
        <p v-if="lastCustomEvent">Last custom event: {{ lastCustomEvent }}</p>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'
import ChildCommunicationDemo from './ChildCommunicationDemo.vue'

// Demo 1: Two-way binding
const demoText = ref('')

// Demo 2: Computed properties
const items = ref([
  { name: 'Apple' },
  { name: 'Banana' },
  { name: 'Cherry' },
  { name: 'Date' },
  { name: 'Elderberry' }
])

const filter = ref('')
const computationCount = ref(0)

const filteredCount = computed(() => {
  computationCount.value++
  return items.value.filter(item =>
    item.name.toLowerCase().includes(filter.value.toLowerCase())
  ).length
})

// Demo 3: Conditional rendering
const isLoggedIn = ref(false)
const loading = ref(false)
const hasError = ref(false)

// Demo 4: Event handling
const formData = ref({ name: '' })
const lastSubmission = ref('')

function handleFormSubmit() {
  lastSubmission.value = `"${formData.value.name}" at ${new Date().toLocaleTimeString()}`
  formData.value.name = ''
}

// Demo 5: Watchers
const watchedCount = ref(0)
const watchCount = ref(0)
const currentTime = ref(new Date())

// Watch the count and save to localStorage
watch(watchedCount, (newVal) => {
  watchCount.value++
  localStorage.setItem('vueWatchedCount', newVal.toString())
}, { immediate: true })

// Time updater
let timeInterval
onMounted(() => {
  timeInterval = setInterval(() => {
    currentTime.value = new Date()
  }, 1000)

  // Load saved count
  const saved = localStorage.getItem('vueWatchedCount')
  if (saved) {
    watchedCount.value = parseInt(saved)
  }
})

onUnmounted(() => {
  if (timeInterval) {
    clearInterval(timeInterval)
  }
})

// Demo 6: Component communication
const parentCount = ref(0)
const lastCustomEvent = ref('')

function handleCustomEvent(data) {
  lastCustomEvent.value = `${data.action} with value ${data.value} at ${new Date().toLocaleTimeString()}`
}
</script>

<style scoped>
.demo-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.feature-demo {
  margin-bottom: 40px;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  overflow: hidden;
}

.feature-demo h3 {
  background: #f8f9fa;
  margin: 0;
  padding: 15px 20px;
  border-bottom: 1px solid #e0e0e0;
}

.code-comparison {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1px;
  background: #e0e0e0;
}

.react-way,
.vue-way {
  background: white;
  padding: 15px;
}

.react-way h4 {
  color: #61dafb;
  margin: 0 0 10px 0;
}

.vue-way h4 {
  color: #42b883;
  margin: 0 0 10px 0;
}

pre {
  background: #f8f8f8;
  padding: 10px;
  border-radius: 4px;
  overflow-x: auto;
  margin: 0;
  font-size: 14px;
}

.live-demo {
  padding: 20px;
  background: #fafafa;
  border-top: 1px solid #e0e0e0;
}

.live-demo input {
  padding: 8px;
  margin: 5px;
  border: 1px solid #ddd;
  border-radius: 4px;
}

.live-demo button {
  padding: 8px 16px;
  margin: 5px;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.live-demo button:hover {
  background: #369870;
}

.live-demo label {
  display: inline-block;
  margin: 5px 10px;
  cursor: pointer;
}

.conditional-content {
  margin-top: 15px;
  padding: 15px;
  border-radius: 4px;
  font-weight: bold;
}

.error {
  background: #fee;
  color: #c33;
  border: 1px solid #fcc;
}

.loading {
  background: #fff3cd;
  color: #856404;
  border: 1px solid #ffeaa7;
}

.dashboard {
  background: #d4edda;
  color: #155724;
  border: 1px solid #c3e6cb;
}

.login {
  background: #d1ecf1;
  color: #0c5460;
  border: 1px solid #bee5eb;
}

form {
  display: flex;
  gap: 10px;
  align-items: center;
}
</style>

