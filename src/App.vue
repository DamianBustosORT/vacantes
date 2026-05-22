<script setup>
import { ref } from "vue";
const vacantes = ref([]);
const isLoading = ref(false);
const isError = ref(false);

async function getVacantes() {
  
 try{
  vacantes.value = [];
  isLoading.value = true;
  const URL = "https://www.mockachino.com/20104146-ee41-44/vacantes";
  const respuesta = await fetch(URL);
  const datos = await respuesta.json();
  vacantes.value = datos.vacantes;
 } catch (error) {
  isError.value = true;
 }
 finally {
  isLoading.value = false;
 }
}

</script>

<template>
  <p v-if="isLoading && !isError" class="loading">cargando...</p>
  <div v-if="isError">
  <button @click="isError.value = false">cerrar</button>
  <p class ="hayError">Ocurrió un error al obtener las vacantes</p>
</div>
<button  @click="getVacantes" :disabled="isLoading === true?'disabled':null">Obtener Vacantes</button>
  <ul>
    
      <li v-for="vacante in vacantes">{{ vacante.titulo }}</li>
    </ul>
</template>

<style scoped>
.loading {
  background-color: green;
  color: white;
}

.hayError {
  background-color: red;
  color: white;
}
</style>
