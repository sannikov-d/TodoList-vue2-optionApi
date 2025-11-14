<script>
import InputTask from "@/components/InputTask.vue";
import TaskItem from "@/components/TaskItem.vue";

export default {
  data(){
    return {
      tasks: []
    }
  },
  components:{
    InputTask,
    TaskItem,
  },
  methods:{
    addTask(taskData){
      const index = this.tasks.indexOf(taskData);
      this.tasks.push({
        id: index,
        name: taskData.name,
        description: "",
        isCompleted: false
      })
    }
  }
}
</script>

<template>
  <div id="app">
    <div class="panel">
      <h3 class="panel__title">To-Do List</h3>
      <InputTask @addTaskData="addTask"/>
      <div class="tabs">
        <div class="tabs__item tabs__item--active">All</div>
        <div class="tabs__item">Active</div>
        <div class="tabs__item">Completed</div>
      </div>
      <div class="tasks-list">
        <TaskItem v-for="task in tasks.slice().reverse()" :key="task.id" :task="task" />
      </div>
    </div>
  </div>
</template>

<style>
body{
  font-family: system-ui, sans-serif;
  background-color: #f5f6fa;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

#app{
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
}

.panel{
  display: flex;
  flex-direction: column;
  width: 600px;
  height: 600px;
  background-color: #ffffff;
  border-radius: 15px;
  padding: 35px 35px;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.3);
}

.panel__title{
  font-size: 34px;
  font-weight: bold;
  padding: 0;
  margin: 0;
}

.tabs{
  display: flex;
  justify-content: center;
  width: 100%;
  border-bottom: 1px solid #cbcbcb;
}

.tabs__item{
  padding: 10px;
  font-size: 18px;
  cursor: pointer;
  border-bottom: 3px solid rgba(0, 0, 0, 0);
}

.tabs__item:hover{
  border-bottom: 3px solid #6184e1;
}

.tabs__item--active{
  font-weight: bold;
  border-bottom: 3px solid #6184e1;
}

.tasks-list{
  display: flex;
  flex-direction: column;
  margin-top: 10px;
  overflow-y: scroll;
  flex-grow: 1;
  width: 100%;
  box-sizing: border-box;
}
</style>
