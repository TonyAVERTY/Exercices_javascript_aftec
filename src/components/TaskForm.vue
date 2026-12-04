<script setup lang="ts">
import { ref } from 'vue';

const emit = defineEmits(['add-task', 'clear-list'])
const NewTaskText = ref('');

const props = defineProps<{
    task: Task;
}>();

function add() {
    if (NewTaskText.value.trim() !== '') {
        emit('add-task', NewTaskText.value);
        NewTaskText.value = '';
    }
}

function clearList() {
    emit('clear-list');
}

</script>

<template>
    <form @submit.prevent="add">
        <input type="text" placeholder="Ajouter une tache" v-model="NewTaskText" />
        <button type="submit">Ajouter</button>
    </form>
</template>