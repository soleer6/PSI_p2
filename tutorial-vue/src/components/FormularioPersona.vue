<!-- src/components/FormularioPersona.vue -->
<template>
  <div id="formulario-persona">
    <form @submit.prevent="enviarFormulario">
      <div class="row mb-3">
        <div class="col-md-4">
          <label>Nombre</label>
          <input
            ref="nombre"
            v-model="persona.nombre"
            type="text"
            class="form-control"
            data-cy="name"
            :class="{ 'is-invalid': procesando && nombreInvalido }"
            @focus="resetEstado"
            @keypress="resetEstado"
          >
        </div>
        <div class="col-md-4">
          <label>Apellido</label>
          <input
            v-model="persona.apellido"
            type="text"
            class="form-control"
            data-cy="surname"
            :class="{ 'is-invalid': procesando && apellidoInvalido }"
            @focus="resetEstado"
          >
        </div>
        <div class="col-md-4">
          <label>Email</label>
          <input
            v-model="persona.email"
            type="email"
            class="form-control"
            data-cy="email"
            :class="{ 'is-invalid': procesando && emailInvalido }"
            @focus="resetEstado"
          >
        </div>
      </div>
      <div class="row mb-3">
        <div class="col-md-4">
          <button
            class="btn btn-success"
            data-cy="add-button"
          >
            Añadir persona
          </button>
        </div>
      </div>
      <div class="row">
        <div class="col-md-12">
          <div
            v-if="error && procesando"
            class="alert alert-danger"
            role="alert"
          >
            Debes rellenar todos los campos!
          </div>
          <div
            v-if="correcto"
            class="alert alert-success"
            role="alert"
          >
            La persona ha sido agregada correctamente!
          </div>
        </div>
      </div>
    </form>
  </div>
</template>

<script setup>
import { ref, computed, getCurrentInstance, onMounted } from 'vue';

defineOptions({
  name: 'FormularioPersona',
});

const emit = defineEmits(['add-persona']);
const instance = getCurrentInstance();
const nombre = ref(null);

const persona = ref({
  nombre: '',
  apellido: '',
  email: '',
});

const procesando = ref(false);
const correcto = ref(false);
const error = ref(false);

const nombreInvalido = computed(() => persona.value.nombre.length < 1);
const apellidoInvalido = computed(() => persona.value.apellido.length < 1);
const emailInvalido = computed(() => persona.value.email.length < 1);

const resetEstado = () => {
  correcto.value = false;
  error.value = false;
};

const enviarFormulario = () => {
  procesando.value = true;
  resetEstado();  // <-- El enunciado llama resetEstado() aquí
  
  if (nombreInvalido.value || apellidoInvalido.value || emailInvalido.value) {
    error.value = true;
    return;
  }
  
  emit('add-persona', persona.value);
  
  persona.value = {
    nombre: '',
    apellido: '',
    email: '',
  };
  
  error.value = false;
  correcto.value = true;
  procesando.value = false;
};

onMounted(() => {
  const input = instance.refs.nombre;
  input?.focus();
});
</script>

<style scoped>
form {
  margin-bottom: 2rem;
}
</style>