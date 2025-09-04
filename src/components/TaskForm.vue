<template>
  <form @submit.prevent="submitTask" class="task-form">
    <input v-model="title" placeholder="Nova tarefa..." />
    <button type="submit">Adicionar</button>
  </form>
</template>

<script>
import { ref } from 'vue';

export default {
  emits: ['add-task'],
  setup(_, { emit }) {
    const title = ref('');

    const submitTask = () => {
      if (!title.value.trim()) return;
      emit('add-task', title.value.trim());
      title.value = '';
    };

    return { title, submitTask };
  }
};
</script>

<style>
.task-form {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}
.task-form input {
  flex: 1;
  padding: 10px;
  border-radius: 6px;
  border: 1px solid #ccc;
  font-size: 16px;
}
.task-form button {
  padding: 10px 20px;
  background: #4f46e5;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
  transition: background 0.2s;
}
.task-form button:hover {
  background: #3730a3;
}
</style>
