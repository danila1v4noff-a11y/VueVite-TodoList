<template>
  <div class="task-card">
    <h3 class="task-title">{{ task.title }}</h3>
    <p class="task-text">{{ task.text }}</p>
    <div class="task-id">ID: {{ task.id }}</div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  task: {
    id: number
    title: string
    text: string
  }
}>()
</script>

<style scoped>
.task-card {
  background: #ffffff;
  border: 2px solid #000000;
  border-radius: 4px;
  padding: 20px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  position: relative;
}

.task-title {
  color: #000000;
  margin-bottom: 10px;
  font-size: 1.3rem;
  font-weight: 600;
}

.task-text {
  color: #333333;
  line-height: 1.5;
  margin-bottom: 10px;
}

.task-id {
  position: absolute;
  top: 10px;
  right: 10px;
  background: #f0f0f0;
  color: #666666;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 0.8rem;
  font-weight: bold;
}
</style>