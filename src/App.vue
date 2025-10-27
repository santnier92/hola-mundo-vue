<!-- 1. La plantilla (el HTML) -->
<template>
  <h1>{{ message }}</h1>
</template>

<!-- 2. La lógica (el JavaScript) -->
<script setup>
// 'ref' se usa para crear una variable "reactiva"
import { ref } from 'vue'

const message = ref('Hola, Mundo desde Vue!')
</script>

<!-- 3. Los estilos (el CSS) -->
<style scoped>
/* 'scoped' significa que este estilo solo se aplica a este componente */
h1 {
  color: #4FC08D;
}
</style>
