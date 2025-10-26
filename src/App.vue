<template>
  <div class="app">
    <h1>Список Дел</h1>
    <div class="tasks-container">
      <TaskItem 
        v-for="task in tasks" 
        :key="task.id" 
        :task="task"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import TaskItem from "./components/TaskItem.vue";


const tasks = ref([
  {
    id: 1,
    title: "Погулять с бульдогом",
    text: "Найти оптимальный маршрут прогулки"
  },
  {
    id: 2,
    title: "Сходить на работу",
    text: "Выполнить приоритетные задачи #00009062 и #00008379"
  },
  {
    id: 3,
    title: "Сходить за кофе",
    text: "Купить сироп и фильтры"
  },
  {
    id: 4,
    title: "Прочитать книгу",
    text: "Закончить главу 5"
  },
  {
    id: 5,
    title: "Записаться в поликлинику",
    text: "Найти клинику где делают флюрографию без очереди"
  }
]);
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Arial', sans-serif;
  background-color: #ffffff;
  color: #000000;
  min-height: 100vh;
}

.app {
  max-width: 800px;
  margin: 0 auto;
  padding: 40px 20px;
}

h1 {
  text-align: center;
  color: #000000;
  margin-bottom: 40px;
  font-size: 2.5rem;
  font-weight: 600;
}

.tasks-container {
  display: flex;
  flex-direction: column;
  gap: 15px;
}
</style>