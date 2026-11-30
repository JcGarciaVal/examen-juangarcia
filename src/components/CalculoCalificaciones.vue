<template>
  <div class="card shadow-sm mx-auto" style="max-width: 600px;">
    <div class="card-header bg-primary text-white py-3">
      <h2 class="h5 mb-0 fw-bold">
        <i class="fa-solid fa-graduation-cap me-2"></i>Cálculo de Calificaciones
      </h2>
    </div>
    <div class="card-body">
      <form @submit.prevent="calcularPromedio">
        <div class="mb-3">
          <label class="form-label fw-bold">Nota 1 (35%):</label>
          <input 
            type="number" 
            class="form-control" 
            v-model.number="nota1" 
            placeholder="Ingrese nota entre 10 y 70" 
            min="10" 
            max="70"
            required
          >
        </div>
        <div class="mb-3">
          <label class="form-label fw-bold">Nota 2 (35%):</label>
          <input 
            type="number" 
            class="form-control" 
            v-model.number="nota2" 
            placeholder="Ingrese nota entre 10 y 70" 
            min="10" 
            max="70"
            required
          >
        </div>

        <div class="mb-3">
          <label class="form-label fw-bold">Nota 3 (30%):</label>
          <input 
            type="number" 
            class="form-control" 
            v-model.number="nota3" 
            placeholder="Ingrese nota entre 10 y 70" 
            min="10" 
            max="70"
            required
          >
        </div>

        <div class="mb-3">
          <label class="form-label fw-bold">Asistencia (%):</label>
          <input 
            type="number" 
            class="form-control" 
            v-model.number="asistencia" 
            placeholder="Ingrese asistencia entre 0 y 100" 
            min="0" 
            max="100"
            required
          >
        </div>

        <button type="submit" class="btn btn-primary w-100 fw-bold">
          Calcular Promedio
        </button>
      </form>

      <div v-if="mensajeError" class="alert alert-danger mt-3 mb-0">
        {{ mensajeError }}
      </div>

      <div 
        v-if="resultado" 
        class="mt-4 p-3 border rounded" 
        :class="resultado.aprobado ? 'bg-success-subtle border-success' : 'bg-danger-subtle border-danger'"
      >
        <h5 class="h6 fw-bold">Resultado:</h5>
        <p class="mb-1">Promedio Ponderado: <strong>{{ resultado.promedio.toFixed(1) }}</strong></p>
        <p class="mb-1">Asistencia: <strong>{{ asistencia }}%</strong></p>
        <div class="mt-2 fw-bold" :class="resultado.aprobado ? 'text-success' : 'text-danger'">
          Estado: {{ resultado.aprobado ? 'APROBADO' : 'REPROBADO' }}
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CalculoCalificaciones',
  data() {
    return {
      nota1: null,
      nota2: null,
      nota3: null,
      asistencia: null,
      mensajeError: '',
      resultado: null
    };
  },
  methods: {
    calcularPromedio() {
      this.mensajeError = '';
      this.resultado = null;

      if (this.nota1 < 10 || this.nota1 > 70 ||
          this.nota2 < 10 || this.nota2 > 70 ||
          this.nota3 < 10 || this.nota3 > 70) {
        this.mensajeError = 'Las notas deben estar comprendidas entre 10 y 70.';
        return;
      }

      if (this.asistencia < 0 || this.asistencia > 100) {
        this.mensajeError = 'La asistencia debe estar comprendida entre 0% y 100%.';
        return;
      }

      const promedio = (this.nota1 * 0.35) + (this.nota2 * 0.35) + (this.nota3 * 0.30);

      const aprobado = promedio >= 40 && this.asistencia >= 80;

      this.resultado = {
        promedio: promedio,
        aprobado: aprobado
      };
    }
  }
};
</script>