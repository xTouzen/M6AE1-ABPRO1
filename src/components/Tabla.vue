<script setup>
import { computed, ref } from 'vue';

    const name = ref('');
    const email = ref('');
    const age = ref('');

    const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

    const registros = ref([]);
    //Validaciones
    const validarCorreo = computed(() => {
        if (!email.value) {
            return 'El correo es requerido';
        } else if (!regex.test(email.value)) {
            return 'El correo no es válido';
        }
        return '';
        
    })

    const validarEdad = computed(() => {
        if (!age.value) return 'La edad es requerida';
        if (isNaN(age.value) || age.value <= 0) return 'La edad debe ser un número positivo';
        return '';
    })

    const camposCompletos = computed(() => {
        return (
            name.value.trim().length > 0 &&
            email.value.trim().length > 0 &&
            age.value.trim().length > 0 &&
            validarCorreo.value === '' &&
            validarEdad.value === ''
        );

    })


    function almacenar() {
        if (camposCompletos.value) {
            registros.value.push({
                nombre: name.value,
                correo: email.value,
                edad: age.value
            });
            limpiarCampos();
    }}
    function limpiarCampos() {
        name.value = '';
        email.value = '';
        age.value = null;
    }

</script>

<template>
<form @submit.prevent="almacenar">
  <div class="mb-3">
    <label for="name" class="form-label">Nombre</label>
    <input 
    type="text" 
    class="form-control" 
    id="InputText" 
    v-model.trim="name"
    placeholder="Nombre">
  </div>

  <div class="mb-3">
    <label for="email" class="form-label">Correo</label>
    <input 
    type="email" 
    class="form-control" 
    id="InputEmail" 
    v-model.trim="email"
    placeholder="nombre@dominio.com">
    <p v-if="validarCorreo" class="text-danger">{{ validarCorreo }}</p>
  </div>

    <div class="mb-3">
    <label for="age" class="form-label">Edad</label>
    <input 
    type="text" 
    class="form-control" 
    id="inputText"
    v-model.trim="age"
    placeholder="Edad">
    <p v-if="validarEdad" class="text-danger">{{ validarEdad }}</p>
  </div>
  
  <button type="submit" class="btn btn-primary" :disabled="!camposCompletos">Almacenar</button>
</form>

<table class="table">
  <thead>
    <tr>
      <th scope="col">Nombre</th>
      <th scope="col">Correo</th>
      <th scope="col">Edad</th>
    </tr>
  </thead>
  <tbody>
    <tr v-for="(usuario, index) in registros" :key="index">
      <td> {{ usuario.nombre }} </td>
      <td> {{ usuario.correo }} </td>
      <td> {{ usuario.edad }} </td>
    </tr>
  </tbody>
</table>
<button @click="registros = []" class="btn btn-primary">Limpiar</button>
</template>

<style scoped>

</style>
