<template>
  <div>
    <!-- Header / Navbar con fondo gris muy claro -->
    <nav class="navbar navbar-expand-lg navbar-light bg-light border-bottom mb-4">
      <div class="container-fluid px-4">
        <!-- Título de la Aplicación -->
        <a class="navbar-brand fw-normal" href="#" @click.prevent="pestanaActiva = 'calificaciones'">
          Programación Front End
        </a>

        <!-- Botón Hamburguesa para móviles -->
        <button 
          class="navbar-toggler" 
          type="button" 
          data-bs-toggle="collapse" 
          data-bs-target="#navbarContent" 
          aria-controls="navbarContent" 
          aria-expanded="false" 
          aria-label="Toggle navigation"
        >
          <span class="navbar-toggler-icon"></span>
        </button>

        <!-- Contenido del Navbar -->
        <div class="collapse navbar-collapse" id="navbarContent">
          <!-- Enlaces de Pestañas -->
          <ul class="navbar-nav me-auto mb-2 mb-lg-0">
            <li class="nav-item">
              <a 
                href="#"
                class="nav-link" 
                :class="pestanaActiva === 'calificaciones' ? 'active text-dark' : 'text-muted'" 
                @click.prevent="pestanaActiva = 'calificaciones'"
              >
                Cálculo de calificaciones
              </a>
            </li>
            <li class="nav-item">
              <a 
                href="#"
                class="nav-link" 
                :class="pestanaActiva === 'registro' ? 'active text-dark' : 'text-muted'" 
                @click.prevent="pestanaActiva = 'registro'"
              >
                Formulario de Registro
              </a>
            </li>
            <li class="nav-item">
              <span class="nav-link disabled text-black-50">En construcción</span>
            </li>
          </ul>

          <!-- Buscador con botón verde -->
          <form class="d-flex" @submit.prevent>
            <input 
              class="form-control me-2" 
              type="search" 
              placeholder="Search" 
              aria-label="Search"
            >
            <button class="btn btn-outline-success" type="submit">
              Busqueda
            </button>
          </form>
        </div>
      </div>
    </nav>

    <!-- Contenido de la Aplicación -->
    <main class="container py-2">
      <!-- Pestaña 1: Cálculo de Calificaciones -->
      <div v-if="pestanaActiva === 'calificaciones'">
        <CalculoCalificaciones />
      </div>

      <!-- Pestaña 2: Formulario de Registro -->
      <div v-else-if="pestanaActiva === 'registro'">
        <FormularioRegistro />
      </div>
    </main>
  </div>
</template>

<script>
import CalculoCalificaciones from './components/CalculoCalificaciones.vue';
import FormularioRegistro from './components/FormularioRegistro.vue';

export default {
  name: 'App',
  components: {
    CalculoCalificaciones,
    FormularioRegistro
  },
  data() {
    return {
      pestanaActiva: 'calificaciones' // Pestaña visible al iniciar
    };
  }
};
</script>