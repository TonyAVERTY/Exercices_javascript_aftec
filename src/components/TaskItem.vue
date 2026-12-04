<script setup lang="ts">
import type { Task } from '../types/task';
import { ref } from 'vue';

var editMode = ref<boolean>(false);

const emit = defineEmits(['delete-task']);

const props = defineProps<{
    task: Task;
}>();

function TaskChecked() {
    props.task.done = !props.task.done;
}

function deleteTask() {
    emit('delete-task', props.task.id);
}

function editTask() {
    emit('edit-task', props.task.id, props.task.title);
}

function modifyTask() {
    editMode.value = !editMode.value;
}

</script>

<template>
<li>
    <input type="checkbox" @change="TaskChecked" :checked="props.task.done" />
    <span :style="{ textDecoration: props.task.done ? 'line-through' : 'none' }">
        {{ props.task.title }}
    </span>
    <input v-if="editMode" type="text" v-model="props.task.title"/>
    <button v-if="!editMode" type="button" @click="modifyTask">Modifier</button>
    <button v-if="editMode" type="button" @click="modifyTask">Valider</button>
    <button type="button" @click="deleteTask">Supprimer</button>
</li>
</template>