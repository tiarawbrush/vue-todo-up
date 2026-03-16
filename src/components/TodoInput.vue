<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add'])

const text = ref("")

function submit(){
  if(text.value.trim()){
    emit('add', text.value)
    text.value = ""
  }
}

</script>

<template>
  <input v-model="text" placeholder="Isi Todo List">
  <button @click="submit">Add</button>

</template>
