<script setup>
import TodoItem from "./TodoItem.vue"

const props = defineProps({
  todos:Array
})

const emit = defineEmits(["delete"])
</script>

<template>
  <ul>
    <TodoItem
      v-for="todo in todos"
      :key="todo.id"
      :todo="todo"
      @delete="emit('delete',$event)"
    />
  </ul>
</template>
