<script setup>
import { ref } from "vue";
const vacantes = ref([]);
const isLoading = ref(false);
const isError = ref(false);

async function getVacantes() {
  //tryCatch para manejar errores v-if="isLoading" Cargando...
  //manejar el loading
  isLoading.value = true;
  const respuesta = await fetch("https://www.mockachino.com/20104146-ee41-44/vacantes");
  const datos = await respuesta.json();
  vacantes.value = datos.vacantes;
  isLoading.value = false;
}

</script>

<template>
  <p v-if="isLoading" class="loading">cargando...</p>
<button  @click="getVacantes">Obtener Vacantes</button>
  <ul>
    
      <li v-for="vacante in vacantes">{{ vacante.titulo }}</li>
    </ul>
</template>

<style scoped>
.loading {
  background-color: green;
  color: white;
}

</style>
