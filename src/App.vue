<script setup lang="ts">
import { ref } from 'vue'

const text = ref('Hello')

function handleClick() {
  text.value = 'Hello 👋'
}
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-500 to-purple-600 flex items-center justify-center">
    <button
      @click="handleClick"
      class="px-8 py-4 text-2xl font-semibold text-white rounded-full bg-gradient-to-r from-blue-500 to-purple-600 shadow-lg transition-all duration-300 hover:scale-105 hover:brightness-110"
    >
      {{ text }}
    </button>
  </div>
</template>