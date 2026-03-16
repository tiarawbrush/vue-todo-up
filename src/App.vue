<script setup>
import { ref } from 'vue'
import TodoInput from './components/TodoInput.vue'
import TodoList from './components/TodoList.vue'

const todos=ref([])

function addtodo(text){
  todos.value.push({
    id: Date.now(),
    text,
    done: false
  })
}
  function TodoDelete(id){
    todos.value = todos.value.filter(todo => todo.id !== id)
  }
</script>

<template>
  <h1>Todo App</h1>

  <TodoInput @add="addtodo" />
  <TodoList
  :todos="todos"
  @delete="TodoDelete" />
</template>
