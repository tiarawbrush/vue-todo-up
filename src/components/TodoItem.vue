<script setup>
const props = defineProps({
  todo:Object
})

const emit = defineEmits(["delete"])
</script>

<template>
  <li>
    {{ todo.text }}

    <button @click="emit('delete', todo.id)">
      Delete
    </button>
  </li>
</template>
