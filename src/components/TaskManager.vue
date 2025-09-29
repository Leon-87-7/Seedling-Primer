<template>
  <div class="task-manager">
    <h2>Task Manager (Vue vs React Demo)</h2>

    <!-- Input for new tasks -->
    <div class="task-input">
      <input
        v-model="newTaskText"
        @keyup.enter="addTask"
        placeholder="Add a new task..."
        :disabled="isLoading"
      />
      <select v-model="selectedPriority">
        <option
          disabled
          value=""
        >
          Select Priority
        </option>
        <option value="low">Low</option>
        <option value="medium">Medium</option>
        <option value="high">High</option>
      </select>

      <button
        @click="addTask"
        :disabled="!canAddTask"
      >
        {{ isLoading ? 'Adding...' : 'Add Task' }}
      </button>
    </div>

    <!-- Task Statistics (computed properties demo) -->
    <div class="task-stats">
      <p>Total: {{ totalTasks }}</p>
      <p>Completed: {{ completedTasks }}</p>
      <p>Remaining: {{ remainingTasks }}</p>
      <p>Completion Rate: {{ completionPercentage }}%</p>
    </div>

    <!-- Task List -->
    <ul class="task-list">
      <li
        v-for="task in filteredTasks"
        :key="task.id"
        :class="{ completed: task.completed }"
      >
        <input
          type="checkbox"
          v-model="task.completed"
          @change="onTaskToggle(task)"
        />
        <span class="task-text">{{ task.text }}</span>
        <span
          class="priority-badge"
          :class="`priority-${task.priority}`"
        >
          {{ task.priority}}
        </span>
        <button
          @click="deleteTask(task.id)"
          class="delete-btn"
        >
          Delete
        </button>
      </li>
    </ul>

    <!-- Filter Controls -->
    <div class="filters">
      <button
        v-for="filter in filterOptions"
        :key="filter"
        @click="currentFilter = filter"
        :class="{ active: currentFilter === filter }"
      >
        {{ filter }}
      </button>
    </div>

    <!-- Watcher Demo Output -->
    <div
      v-if="lastAction"
      class="action-log"
    >
      Last action: {{ lastAction }}
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, nextTick } from 'vue';

// ===== STATE (equivalent to useState in React) =====
const newTaskText = ref('');
const selectedPriority = ref('');
const isLoading = ref(false);
const currentFilter = ref('All');
const lastAction = ref('');

const tasks = ref([
  {
    id: 1,
    text: 'Learn Vue reactivity',
    completed: false,
    priority: 'high',
  },
  {
    id: 2,
    text: 'Compare with React patterns',
    completed: true,
    priority: 'medium',
  },
  {
    id: 3,
    text: 'Build a real app',
    completed: false,
    priority: 'low',
  },
]);

// ===== COMPUTED PROPERTIES (like useMemo in React) =====
const totalTasks = computed(() => tasks.value.length);
const completedTasks = computed(
  () => tasks.value.filter((t) => t.completed).length
);
const remainingTasks = computed(
  () => totalTasks.value - completedTasks.value
);
const completionPercentage = computed(() =>
  totalTasks.value === 0
    ? 0
    : Math.round((completedTasks.value / totalTasks.value) * 100)
);

const canAddTask = computed(
  () => newTaskText.value.trim().length > 0 && selectedPriority.value !== '' && !isLoading.value
);

const filterOptions = ['All', 'Active', 'Completed'];

const filteredTasks = computed(() => {
  switch (currentFilter.value) {
    case 'Active':
      return tasks.value.filter((task) => !task.completed);
    case 'Completed':
      return tasks.value.filter((task) => task.completed);
    default:
      return tasks.value;
  }
});

// ===== FUNCTIONS (like regular functions in React) =====
async function addTask() {
  if (!canAddTask.value) return;

  isLoading.value = true;

  // Simulate API call delay
  await new Promise((resolve) => setTimeout(resolve, 500));

  tasks.value.push({
    id: Date.now(),
    text: newTaskText.value.trim(),
    priority: selectedPriority.value || 'medium',
    completed: false,
  });

  newTaskText.value = '';
  selectedPriority.value = '';
  isLoading.value = false;
  lastAction.value = `Added task at ${new Date().toLocaleTimeString()}`;
}

function deleteTask(id) {
  const taskIndex = tasks.value.findIndex((task) => task.id === id);
  if (taskIndex > -1) {
    const deletedTask = tasks.value[taskIndex];
    tasks.value.splice(taskIndex, 1);
    lastAction.value = `Deleted "${deletedTask.text}" at ${new Date().toLocaleTimeString()}`;
  }
}

function onTaskToggle(task) {
  const status = task.completed ? 'completed' : 'uncompleted';
  lastAction.value = `Marked "${task.text}" as ${status} at ${new Date().toLocaleTimeString()}`;
}

// ===== WATCHERS (like useEffect in React) =====
watch(totalTasks, (newCount, oldCount) => {
  console.log(`Task count changed from ${oldCount} to ${newCount}`);
});

// Watch for completed tasks changes
watch(completedTasks, (newCount) => {
  if (newCount === totalTasks.value && totalTasks.value > 0) {
    nextTick(() => {
      alert('🎉 All tasks completed!');
    });
  }
});

// Watch currentFilter and log the change
watch(currentFilter, (newFilter, oldFilter) => {
  console.log(`Filter changed from ${oldFilter} to ${newFilter}`);
});
</script>

<style scoped>
.task-manager {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
}

.task-input {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  align-items: center;
}

.task-input select {
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background: white;
}

.task-input input {
  flex: 1;
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
}

.task-input button {
  padding: 8px 16px;
  background: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.task-input button:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.task-stats {
  background: #f8f9fa;
  padding: 15px;
  border-radius: 4px;
  margin-bottom: 20px;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  gap: 10px;
}

.task-stats p {
  margin: 0;
  font-weight: bold;
}

.task-list {
  list-style: none;
  padding: 0;
  margin-bottom: 20px;
}

.task-list li {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px;
  border: 1px solid #eee;
  margin-bottom: 5px;
  border-radius: 4px;
}

.task-list li.completed {
  opacity: 0.6;
  text-decoration: line-through;
}

.task-text {
  flex: 1;
}

.priority-badge {
  padding: 2px 8px;
  border-radius: 12px;
  font-size: 10px;
  font-weight: bold;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.priority-high {
  background: #dc3545;
  color: white;
}

.priority-medium {
  background: #ffc107;
  color: #212529;
}

.priority-low {
  background: #28a745;
  color: white;
}

.delete-btn {
  background: #dc3545;
  color: white;
  border: none;
  padding: 4px 8px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
}

.filters {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.filters button {
  padding: 8px 16px;
  border: 1px solid #ddd;
  background: white;
  border-radius: 4px;
  cursor: pointer;
}

.filters button.active {
  background: #007bff;
  color: white;
  border-color: #007bff;
}

.action-log {
  background: #e7f3ff;
  padding: 10px;
  border-radius: 4px;
  font-size: 14px;
  color: #0066cc;
}
</style>
