<!-- App.vue -->
<template>
  <div
    id="app"
    class="container"
  >
    <div class="row">
      <div class="col-md-12">
        <h1>Personas</h1>
      </div>
    </div>
    <div class="row">
      <div class="col-md-12">
        <formulario-persona @add-persona="agregarPersona" />
        <tabla-personas
          :personas="personas"
          @delete-persona="eliminarPersona"
          @actualizar-persona="actualizarPersona"
        />
      </div>
    </div>
  </div>
</template>

<script setup>
import TablaPersonas from '@/components/TablaPersonas.vue'
import FormularioPersona from '@/components/FormularioPersona.vue'
import { ref } from 'vue';

const personas = ref([]);

const agregarPersona = (persona) => {
  let id = 0;
  if (personas.value.length > 0) {
    id = personas.value[personas.value.length - 1].id + 1;
  }
  personas.value = [...personas.value, { ...persona, id }];
};

const eliminarPersona = (id) => {
  try {
    personas.value = personas.value.filter(u => u.id !== id);
  } catch (error) {
    console.error(error);
  }
};

const actualizarPersona = (id, personaActualizada) => {
  try {
    personas.value = personas.value.map(persona =>
      persona.id === id ? personaActualizada : persona
    );
  } catch (error) {
    console.error(error);
  }
};
</script>

<style>
</style>