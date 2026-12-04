<script setup lang="ts">
import { ref } from 'vue';

const newItem = ref<string>('');
const items = ref<{ id: number; name: string }[]>([]);

const addItem = () => {
  if (newItem.value.trim()) {
    items.value.push({ id: Date.now(), name: newItem.value.trim() });
    newItem.value = '';
  }
};

function deleteItem() {
  items.value.pop();
}

function clearList() {
  items.value = [];
}

function deleteItemById(id: number) {
  items.value = items.value.filter(item => item.id !== id);
}
</script>

<template>
  <div class="shopping-list">
    <h1>Shopping List</h1>
    <input v-model="newItem" @keyup.enter="addItem" placeholder="Ajouter un article" />
    <button @click="addItem">Ajouter</button>
    <button @click="deleteItem">Supprimer le dernier article</button>
    <ul>
      <li v-for="item in items" :key="item.id">
        {{ item.name }}
        <button @click="deleteItemById(item.id)">Supprimer</button>
      </li>
    </ul>
    <button @click="clearList">Effacer la liste</button>
  </div>
</template>