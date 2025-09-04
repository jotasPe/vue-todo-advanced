<template>
  <div class="task-card">
    <input type="checkbox" v-model="task.completed" @change="$emit('toggle-complete', task.id)" />
    
    <span :class="{ completed: task.completed }" @dblclick="enableEdit">
      <template v-if="!editing">{{ task.title }}</template>
      <input v-else v-model="editableTitle" @keyup.enter="saveEdit" @blur="saveEdit" />
    </span>
    
    <button @click="$emit('delete-task', task.id)">Excluir</button>
  </div>
</template>

<script>
import { ref } from 'vue';

export default {
  props: ['task'],
  emits: ['toggle-complete', 'delete-task', 'edit-task'],
  setup(props, { emit }) {
    const editing = ref(false);
    const editableTitle = ref(props.task.title);

    const enableEdit = () => { editing.value = true; };
    const saveEdit = () => {
      if (editableTitle.value.trim()) {
        props.task.title = editableTitle.value.trim();
      }
      editing.value = false;
    };

    return { editing, editableTitle, enableEdit, saveEdit };
  }
};
</script>

<style>
.task-card {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 15px;
  border-radius: 8px;
  background: #fff;
  margin-bottom: 12px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
  transition: transform 0.2s;
}
.task-card:hover { transform: translateY(-2px); }
.task-card input[type="checkbox"] { width: 20px; height: 20px; cursor: pointer; }
.task-card span { flex: 1; font-size: 16px; cursor: pointer; }
.task-card span.completed { text-decoration: line-through; color: #888; }
.task-card span input { width: 100%; padding: 5px; font-size: 16px; border-radius: 4px; border: 1px solid #ccc; }
.task-card button {
  padding: 5px 10px;
  border-radius: 6px;
  border: none;
  background: #ef4444;
  color: white;
  cursor: pointer;
  font-weight: bold;
  transition: background 0.2s;
}
.task-card button:hover { background: #b91c1c; }
</style>
