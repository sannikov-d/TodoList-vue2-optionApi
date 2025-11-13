<template>
  <div id="app">
    <div class="panel">
      <h3 class="panel__title">To-Do List</h3>
      <div class="input-container">
        <input class="input-container__input" type="text" placeholder="Add new task">
        <button class="input-container__button" type="button">Add</button>
      </div>
      <div class="tabs">
        <div class="tabs__item tabs__item--active">All</div>
        <div class="tabs__item">Active</div>
        <div class="tabs__item">Completed</div>
      </div>
    </div>
  </div>
</template>

<script>
export default {

}
</script>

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
  min-width: 600px;
  height: 400px;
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
</style>
