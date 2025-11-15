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

<style scoped>
.input-container{
  margin-top: 15px;
}

.input-container__input{
  background: #dddddd;
  width: 500px;
  border: none;
  padding: 10px;
  border-radius: 5px;
  outline: none;
}

.input-container__button{
  background: #4c70dc;
  border: none;
  padding: 10px 20px;
  outline: none;
  border-radius: 5px;
  color: #eeeeee;
  margin-left: 10px;
  cursor: pointer;
  transition: 0.3s;
}

.input-container__button:hover{
  background: #6184e1;
}
</style>