<script>
export default {
  name: "TaskItem",
  data(){
    return{
      isEdit: false,
      isShowButtons: false,
    }
  },
  props: {
    task:{
      type: Object,
      required: true
    }
  },
  computed: {
    descriptionProxy: {
      get(){
        return this.task.description;
      },
      set(value){
        this.$emit('updateDescription', this.task.id, value);
      }
    }
  },
  methods: {
    edit(isEditParam){
      if (this.task.isCompleted)
        return;

      this.isEdit = isEditParam;
    },
    handleDoneButtonClick(){
      this.$emit('onDoneClick', this.task.id);
    }
  }
}
</script>

<template>
  <div
      @dblclick="edit(true)"
      @mouseover="isShowButtons = true"
      @mouseout="isShowButtons = false"
      class="tasks-list__item">
    <h4 class="item__header">{{ task.name }}</h4>
    <p class="item__description" :class="{'item__description--edit': isEdit}">
      {{ task.description || "Кликнете два раза чтобы изменить описание" }}
    </p>
    <input
        v-model="descriptionProxy"
        @keydown.enter="edit(false)"
        class="item__input"
        :class="{'item__description--edit': !isEdit}" type="text">
    <button
        v-show="isShowButtons && !task.isCompleted"
        @click="handleDoneButtonClick"
        class="item__done-btn">+</button>
  </div>
</template>

<style src="../assets/css/TaskItem.css"></style>