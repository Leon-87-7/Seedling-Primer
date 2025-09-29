<template>
  <div class="child-component">
    <h4>Child Component</h4>
    <p>Received count prop: {{ count }}</p>
    <div class="button-group">
      <button @click="$emit('increment')">Increment Parent</button>
      <button @click="$emit('decrement')">Decrement Parent</button>
    </div>
    <div class="custom-event">
      <input v-model="localValue" placeholder="Custom event data" />
      <button @click="sendCustomEvent">Send Custom Event</button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// Define props (similar to React props)
const props = defineProps(['count'])

// Define events this component can emit (similar to React callback props)
const emit = defineEmits(['increment', 'decrement', 'custom-event'])

// Local state
const localValue = ref('')

function sendCustomEvent() {
  emit('custom-event', {
    action: 'custom-action',
    value: localValue.value || 'no-value'
  })
  localValue.value = ''
}
</script>

<style scoped>
.child-component {
  border: 1px solid #ccc;
  padding: 15px;
  border-radius: 4px;
  background: white;
  margin: 10px 0;
}

.child-component h4 {
  margin: 0 0 10px 0;
  color: #333;
}

.button-group {
  margin: 10px 0;
}

.button-group button {
  margin-right: 10px;
}

.custom-event {
  margin-top: 10px;
  display: flex;
  gap: 10px;
  align-items: center;
}

.custom-event input {
  flex: 1;
  padding: 6px;
  border: 1px solid #ddd;
  border-radius: 4px;
}

button {
  padding: 6px 12px;
  background: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background: #0056b3;
}
</style>