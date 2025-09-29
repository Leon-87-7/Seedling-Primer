<template>
  <div class="app-container">
    <div class="card">
      <h1 class="title">Hello, {{ name }}!</h1>
      <p class="subtitle">This is my first Vue application.</p>
      <div class="stats">
        <p class="days-count">
          I've been learning Vue for
          <span class="highlight">{{ daysLearning }}</span>
          {{ daysLearning === 1 ? 'day' : 'days' }}.
        </p>
      </div>
      <button
        class="learn-button"
        @click="incrementDays"
      >
        Add another day of learning!
      </button>
      <button
        class="learn-button"
        style="margin-top: 15px; background: #2c3e50"
        @click="resetDays"
      >
        Restart Learning Journey
      </button>
    </div>
  </div>
  <TaskManager />
</template>

<script setup>
// This is where we define our data and functions
import { ref } from 'vue';

const name = ref('Leon');
const daysLearning = ref(1);

// This function runs when the button is clicked
function incrementDays() {
  daysLearning.value++;
}
function resetDays() {
  daysLearning.value = 0;
}
</script>

<style scoped>
.app-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  font-family: 'Arial', sans-serif;
}

.card {
  background: white;
  border-radius: 20px;
  padding: 40px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  text-align: center;
  max-width: 500px;
  width: 100%;
}

.title {
  color: #2c3e50;
  font-size: 2.5rem;
  margin-bottom: 10px;
  font-weight: bold;
}

.subtitle {
  color: #7f8c8d;
  font-size: 1.2rem;
  margin-bottom: 30px;
}

.stats {
  background: #f8f9fa;
  border-radius: 10px;
  padding: 20px;
  margin: 20px 0;
}

.days-count {
  font-size: 1.3rem;
  color: #2c3e50;
  margin: 0;
}

.highlight {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 5px 15px;
  border-radius: 20px;
  font-weight: bold;
  font-size: 1.5rem;
}

.learn-button {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  padding: 15px 30px;
  font-size: 1.1rem;
  border-radius: 30px;
  cursor: pointer;
  transition:
    transform 0.2s,
    box-shadow 0.2s;
  font-weight: bold;
}

.learn-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 20px rgba(102, 126, 234, 0.3);
}

.learn-button:active {
  transform: translateY(0);
}
</style>
