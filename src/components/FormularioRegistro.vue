<template>
  <div class="card shadow-sm mx-auto" style="max-width: 600px;">
    <div class="card-header bg-success text-white py-3">
      <h2 class="h5 mb-0 fw-bold">
        <i class="fa-solid fa-user-plus me-2"></i>Formulario de Registro
      </h2>
    </div>
    <div class="card-body">
      <form @submit.prevent="procesarRegistro">
        <div class="mb-3">
          <label class="form-label fw-bold">Nombre:</label>
          <input 
            type="text" 
            class="form-control" 
            v-model.trim="nombre" 
            placeholder="Ingrese su nombre" 
            required
          >
        </div>

        <div class="mb-3">
          <label class="form-label fw-bold">Correo electrónico:</label>
          <input 
            type="email" 
            class="form-control" 
            v-model.trim="correo" 
            placeholder="ejemplo@dominio.com" 
            required
          >
        </div>

        <div class="mb-3">
          <label class="form-label fw-bold">Contraseña:</label>
          <input 
            type="password" 
            class="form-control" 
            v-model="password" 
            placeholder="Ingrese su contraseña" 
            required
          >
        </div>

        <div class="mb-3">
          <label class="form-label fw-bold">Repetir contraseña:</label>
          <input 
            type="password" 
            class="form-control" 
            v-model="repeatPassword" 
            placeholder="Repita su contraseña" 
            required
          >
        </div>

        <button type="submit" class="btn btn-success w-100 fw-bold">
          Enviar
        </button>
      </form>

      <div v-if="mensajeError" class="alert alert-danger mt-3 mb-0">
        {{ mensajeError }}
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'FormularioRegistro',
  data() {
    return {
      nombre: '',
      correo: '',
      password: '',
      repeatPassword: '',
      mensajeError: ''
    };
  },
  methods: {
    procesarRegistro() {
      this.mensajeError = '';

      // Validar que todos los campos estén completos
      if (!this.nombre || !this.correo || !this.password || !this.repeatPassword) {
        this.mensajeError = 'Todos los campos son obligatorios.';
        return;
      }

      const regexEmail = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      if (!regexEmail.test(this.correo)) {
        this.mensajeError = 'El formato del correo electrónico no es válido.';
        return;
      }

      if (this.password !== this.repeatPassword) {
        this.mensajeError = 'Las contraseñas no coinciden.';
        return;
      }

      alert('El registro se ha realizado correctamente');

      // Limpiar formulario tras el éxito
      this.nombre = '';
      this.correo = '';
      this.password = '';
      this.repeatPassword = '';
    }
  }
};
</script>