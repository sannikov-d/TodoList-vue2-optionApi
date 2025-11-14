<script>
export default {
  name: "TaskItem",
  data(){
    return{
      description: "Два раза кликнете по тексту, что бы ввести описание задачи",
      isEdit: false,
    }
  },
  props: {
    task:{
      type: Object,
      required: true
    }
  },
  methods: {
    edit(isEditParam){
      this.isEdit = isEditParam;
    },
  }
}
</script>

<template>
  <div @dblclick="edit(true)" class="tasks-list__item">
    <h4 class="item__header">{{ task.name }}</h4>
    <p class="item__description" :class="{'item__description--edit': isEdit}">
      {{ description }}
    </p>
    <input v-model="description" @keydown.esc="edit(false)" class="item__input" :class="{'item__description--edit': !isEdit}" type="text">
  </div>
</template>

<style scoped>
.tasks-list__item{
  background: #dbdbdb;
  border-radius: 5px;
  padding: 15px 15px;
  margin: 2px 0;
  width: 100%;
  box-sizing: border-box;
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
</style>