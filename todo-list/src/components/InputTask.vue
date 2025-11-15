<script>
export default {
  name: "InputTask",
  data(){
    return {
      taskName: "",
    }
  },
  methods:{
    addTaskData() {
      if (!this.taskName.trim())
        return;

      this.$emit("addTaskData", {
        name: this.taskName,
      });

      this.taskName = "";
    }
  }
}
</script>

<template>
  <div class="input-container">
    <input v-model="taskName" @keydown.enter="addTaskData" class="input-container__input" type="text" placeholder="Add new task">
    <button @click="addTaskData" class="input-container__button" type="button">Add</button>
  </div>
</template>

<style src="../assets/css/InputTask.css"></style>