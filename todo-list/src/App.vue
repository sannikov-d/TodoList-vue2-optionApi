<script>
import InputTask from "@/components/InputTask.vue";
import TaskItem from "@/components/TaskItem.vue";

export default {
  data() {
    return {
      tasks: [],
      tabs: [
        {
          name: "Все",
          isSelected: true,
        },
        {
          name: "Завершенные",
          isSelected: false,
        }
      ]
    }
  },
  components: {
    InputTask,
    TaskItem,
  },
  computed: {
    filteredTasks() {
      const selectedTab = this.tabs.find(tab => tab.isSelected);

      if (!selectedTab) return this.tasks;

      switch (selectedTab.name) {
        case "Все":
          return this.tasks;
        case "Завершенные":
          return this.tasks.filter(task => task.isCompleted);
        default:
          return this.tasks;
      }
    }
  },
  methods: {
    addTask(taskData) {
      const index = this.tasks.length;
      this.tasks.push({
        id: index,
        name: taskData.name,
        description: "",
        isCompleted: false
      });
    },
    updateDescription(id, description) {
      const taskData = this.tasks.find(task => task.id === id);
      if (taskData) {
        taskData.description = description;
      }
    },
    selectTab(tabName) {
      this.tabs.forEach(tab => {
        tab.isSelected = false
      })
      const tab = this.tabs.find(tab => tab.name === tabName);
      tab.isSelected = true;

    },
    completeTask(id) {
      const taskData = this.tasks.find(task => task.id === id);
      taskData.isCompleted = true;
    },
  }
}
</script>

<template>
  <div id="app">
    <div class="panel">
      <h3 class="panel__title">To-Do List</h3>
      <InputTask @addTaskData="addTask"/>
      <div class="tabs">
        <div
            v-for="tab in tabs"
            :key="tab.name"
            class="tabs__item"
            @click="selectTab(tab.name)"
            :class="{'tabs__item--active': tab.isSelected}">
          {{ tab.name }}
        </div>
      </div>
      <div class="tasks-list">
        <TaskItem
            v-for="task in filteredTasks.slice().reverse()"
            :key="task.id"
            :task="task"
            @updateDescription="updateDescription"
            @onDoneClick="completeTask"
            :class="{'tasks-list__item--done': task.isCompleted}"
        />
      </div>
    </div>
  </div>
</template>

<style src="./assets/css/App.css"></style>
