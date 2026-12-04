<script setup lang="ts">
import { ref } from 'vue';
import type { Task } from '../types/task';
import TaskForm from '../components/TaskForm.vue';
import TaskItem from '../components/TaskItem.vue';

const tasks = ref<Task[]>([]);

function addTask(text: string) {
  const newTask: Task = {
    id: Date.now(),
    title: text,
    done: false
  };
  tasks.value.push(newTask);
}

function deleteTask(id: string) {
  tasks.value = tasks.value.filter(task => task.id !== id);
}

function clearList() {
  tasks.value = [];
}

function editTask(id: string, newTitle: string) {
  const task = tasks.value.find(t => t.id === id);
  if (task) {
    task.title = newTitle;
  }
}

</script>

<template>
  <div>
    <h1>Ma liste de tâches</h1>
    <TaskForm @add-task="addTask" @clear-list="clearList" />
    <ul>
        <TaskItem v-for="task in tasks" :key="task.id" :task="task" @delete-task="deleteTask" @edit-task="editTask" />
    </ul>
    <button v-if="tasks.length > 0" type="button" @click="clearList">Vider la liste</button>

  </div>
</template>