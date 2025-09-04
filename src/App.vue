<template>
  <div class="app">
    <h1>Todo App Avançado</h1>

    <TaskForm @add-task="addTask" />
    <TaskFilter :filter="filter" @update-filter="filter = $event" />

    <div class="stats">
      Tarefas pendentes: {{ pendingCount }}
    </div>

    <div class="task-list">
      <TaskCard
        v-for="task in filteredTasks"
        :key="task.id"
        :task="task"
        @toggle-complete="toggleComplete"
        @delete-task="deleteTask"
      />
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted, watch } from 'vue';
import TaskForm from './components/TaskForm.vue';
import TaskCard from './components/TaskCard.vue';
import TaskFilter from './components/TaskFilter.vue';

export default {
  components: { TaskForm, TaskCard, TaskFilter },
  setup() {
    const tasks = ref([]);
    const filter = ref('all');

    // Carregar do localStorage
    onMounted(() => {
      const stored = localStorage.getItem('tasks');
      if (stored) tasks.value = JSON.parse(stored);
    });

    watch(tasks, (newTasks) => {
      localStorage.setItem('tasks', JSON.stringify(newTasks));
    }, { deep: true });

    const addTask = (title) => {
      tasks.value.push({ id: Date.now(), title, completed: false });
    };

    const toggleComplete = (id) => {
      const task = tasks.value.find(t => t.id === id);
      task.completed = !task.completed;
    };

    const deleteTask = (id) => {
      tasks.value = tasks.value.filter(t => t.id !== id);
    };

    const filteredTasks = computed(() => {
      if (filter.value === 'pending') return tasks.value.filter(t => !t.completed);
      if (filter.value === 'completed') return tasks.value.filter(t => t.completed);
      return tasks.value;
    });

    const pendingCount = computed(() => tasks.value.filter(t => !t.completed).length);

    return { tasks, filter, addTask, toggleComplete, deleteTask, filteredTasks, pendingCount };
  }
};
</script>

<style>
body { margin: 0; font-family: 'Segoe UI', sans-serif; background: #f3f4f6; }
.app {
  max-width: 600px;
  margin: 50px auto;
  padding: 30px;
  background: #ffffff;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
}
h1 { text-align: center; margin-bottom: 20px; color: #4f46e5; }
.task-list { margin-top: 10px; }
.stats { margin-bottom: 20px; font-weight: bold; color: #111827; text-align: center; }
</style>
