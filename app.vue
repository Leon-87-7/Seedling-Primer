<template>
  <div class="app">
    <!-- Original simple component (React useState equivalent) -->
    <section class="intro">
      <h1>Hello, {{ name }}!</h1>
      <p>Welcome to your Vue.js journey (coming from React)!</p>
      <p>You've been learning Vue for {{ daysLearning }} days.</p>
      <button @click="incrementDays">Add another day of learning!</button>
    </section>

    <hr />

    <!-- Advanced component demonstrating Vue concepts -->
    <section class="demo">
      <h2>Vue vs React: Side-by-Side Comparison</h2>
      <div class="comparison-note">
        <p><strong>🧠 React Developer Notes:</strong></p>
        <ul>
          <li><code>ref()</code> ≈ <code>useState()</code></li>
          <li><code>computed()</code> ≈ <code>useMemo()</code></li>
          <li><code>watch()</code> ≈ <code>useEffect()</code></li>
          <li><code>v-model</code> ≈ <code>value + onChange</code></li>
          <li><code>@click</code> ≈ <code>onClick</code></li>
        </ul>
      </div>
      <TaskManager />
    </section>

    <hr />

    <!-- Advanced Vue vs React comparison -->
    <section class="advanced-demo">
      <ReactVsVueDemo />
    </section>
  </div>
</template>

<script setup>
// Import Vue's composition API functions (like React hooks)
import { ref } from 'vue'
// Import our custom component
import TaskManager from './src/components/TaskManager.vue'
import ReactVsVueDemo from './src/components/ReactVsVueDemo.vue'

// State management (Vue's equivalent to React's useState)
const name = ref('Leon')
const daysLearning = ref(1)

// Event handlers (same as React function components)
function incrementDays() {
  // Key difference: Vue uses .value for ref updates
  // React would use: setDaysLearning(prev => prev + 1)
  daysLearning.value++
}
</script>

<style>
.app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

.intro {
  text-align: center;
  margin-bottom: 40px;
}

.intro button {
  background: #42b883;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 16px;
  margin-top: 10px;
}

.intro button:hover {
  background: #369870;
}

hr {
  margin: 40px 0;
  border: none;
  border-top: 2px solid #eee;
}

.demo {
  margin-top: 40px;
}

.comparison-note {
  background: #f0f8ff;
  border-left: 4px solid #42b883;
  padding: 20px;
  margin-bottom: 30px;
  border-radius: 0 6px 6px 0;
}

.comparison-note ul {
  margin: 10px 0 0 0;
}

.comparison-note li {
  margin-bottom: 5px;
  font-family: 'Monaco', 'Menlo', 'Ubuntu Mono', monospace;
}
</style>
