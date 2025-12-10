<!-- App.vue -->
<script setup>
import ComidaMenu from './components/ComidaMenu.vue'
</script>

<template>
  <a href="#" class="saltarInicio">Volver</a>
  <header>
    <h1>Lo Justo - Sabor y Calidad</h1>
  </header>
  
  <main>
    <ComidaMenu />
  </main>
</template>

<style scoped>
header {
  line-height: 1.5;
  margin-bottom: 2rem;
  text-align: center;
}

.saltarInicio {
  display: inline-block;
  margin: 1rem;
  font-size: 1.2rem;
  font-weight: 900;
  text-decoration: none;
  color: #c0392b;
  transition: all 0.3s ease;
}

.saltarInicio:hover {
  font-size: 1.4rem;
}

/* Responsive adjustments */
@media (min-width: 768px) {
  .saltarInicio {
    position: absolute;
    top: 20px;
    right: 20px;
  }
}
</style>
