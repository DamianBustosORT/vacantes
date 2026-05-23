<script setup>
import { onMounted, ref, computed } from "vue";
const vacantes = ref([]);
const isLoading = ref(false);
const isError = ref(false);
const busqueda = ref(" ");
const modalidadSelecionada = ref("")

onMounted(() => {
  getVacantes();
}); //hace que se ejecute la función getVacantes al cargar el componente

function quitarUltimo() {
  vacantes.value.pop();
}

async function getVacantes() {
  
 try{
  vacantes.value = [];
  isLoading.value = true;
  const URL = "https://www.mockachino.com/20104146-ee41-44/vacantes";
  const respuesta = await fetch(URL);
  const datos = await respuesta.json();
  vacantes.value = datos.vacantes;

 } catch (error) {
  console.log(error);
  //enviar a un log de errores mediante api
  isError.value = true;
 }
 finally {
  isLoading.value = false;
 }
}

const modalidades = computed(() => vacantes.value.map(vacante => vacante.modalidad))

const cantidadVacantes = computed(() => vacantesFiltradas.value.length);
const vacantesFiltradas = computed(() => vacantes.value.filter(vacante => `${vacante.titulo}${vacante.empresa}`.toLowerCase().includes(busqueda.value.toLowerCase()) && vacante.modalidad === modalidadSelecionada.value));

const setModalidad = (modalidad)=> modalidadSelecionada.value = modalidad;

</script>

<template>
 <input type="text" v-model="busqueda" placeholder="Buscar vacantes por título">
<h2>{{ modalidadSelecionada }}</h2>
 <ul>
  <li v-for="modalidad in modalidades">
  <a @click="setModalidad(modalidad)">{{ modalidad }}</a>
  </li>
</ul>

<h2 v-if="cantidadVacantes > 0">Vacantes Totales Disponibles {{ cantidadVacantes }}</h2>
<h2 v-if="cantidadVacantes === 0">No hay vacantes disponibles</h2>
  <ul>
    
      <li v-for="vacante in vacantesFiltradas">
        <span>{{ vacante.titulo }} <small>{{vacante.seniority}}|{{ vacante.empresa }}</small>
        </span>
      </li>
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
