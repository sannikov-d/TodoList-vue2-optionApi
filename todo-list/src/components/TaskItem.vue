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

<style scoped>
.tasks-list__item{
  position: relative;
  background: #dbdbdb;
  border-radius: 5px;
  padding: 15px 15px;
  margin: 2px 0;
  width: 100%;
  box-sizing: border-box;
  cursor: default;
}

.tasks-list__item--done{
  background: #61e18e;
}

.item__header{
  margin: 0;
  padding: 0;
  font-size: 18px;
  color: #6184e1;
  width: 100%;
}

.item__description{
  margin: 0;
  padding: 0;
  color: #676767;
  font-size: 14px;
  line-height: 21px;
  width: 100%;
  box-sizing: border-box;
}

.item__description--edit{
  display: none;
}

.item__input{
  margin: 0;
  padding: 0;
  color: #676767;
  font-size: 14px;
  width: 100%;
  background: #c1c1c1;
  border: none;
  outline: none;
  box-sizing: border-box;
}

.item__done-btn{
  position: absolute;
  top: 0;
  right: 0;
  outline: none;
  border: none;
  width: 30px;
  height: 30px;
  background: #61e18e;
  color: #eeeeee;
  border-radius: 0 5px 0 5px;
  cursor: pointer;
}
</style>