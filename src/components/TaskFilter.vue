<template>
  <div class="filter">
    <button :class="{ active: filter==='all' }" @click="$emit('update-filter','all')">Todas</button>
    <button :class="{ active: filter==='pending' }" @click="$emit('update-filter','pending')">Pendentes</button>
    <button :class="{ active: filter==='completed' }" @click="$emit('update-filter','completed')">Concluídas</button>
  </div>
</template>

<script>
export default {
  props: ['filter'],
  emits: ['update-filter']
};
</script>

<style>
.filter {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}
.filter button {
  padding: 8px 16px;
  border-radius: 6px;
  border: none;
  background: #e5e7eb;
  cursor: pointer;
  font-weight: bold;
  transition: background 0.2s;
}
.filter button.active { background: #4f46e5; color: white; }
.filter button:hover { background: #6366f1; color: white; }
</style>
