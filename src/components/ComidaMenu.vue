<!-- components/ComidaMenu.vue -->
<template>
  <div>
    <h2>Disfruta de nuestros mejores platillos</h2>
    <p v-if="cargando">Cargando menú...</p>
    <p v-else-if="error">Error al cargar el menú: {{ error.message }}</p>
    
    <div v-else class="menu-items">
      <div v-for="item in comidas" :key="item.id" class="menu-item">
        <img :src="item.imagen" alt="Imagen del plato" class="imagen-plato"/>
        <h3>{{ item.nombre }}</h3>
        <p>{{ item.descripcion }}</p>
        <p class="precio">Precio: ${{ item.precio.toFixed(2) }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const comidas = ref([]);
const cargando = ref(true);
const error = ref(null);

const API_URL = 'https://www.themealdb.com/api/json/v1/1/search.php?s=';

const obtenerMenu = async () => {
  try {
    const response = await fetch(API_URL);
    if (!response.ok) throw new Error(`Error HTTP: ${response.status}`);
    
    const data = await response.json();

    if (!data.meals) throw new Error("No se encontraron platos");

    comidas.value = data.meals.slice(0, 10).map((meal) => ({
      id: meal.idMeal,
      nombre: meal.strMeal,
      descripcion: meal.strInstructions.substring(0, 80) + "...",
      precio: Number((Math.random() * 10 + 5).toFixed(2)),
      imagen: meal.strMealThumb
    }));

  } catch (err) {
    error.value = err;
    console.error("Hubo un error al obtener el menú:", err);
  } finally {
    cargando.value = false;
  }
};

onMounted(() => {
  obtenerMenu();
});
</script>

<style scoped>
.menu-items {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  justify-content: center;
}

.menu-item {
  border: 1px solid #ddd;
  padding: 15px;
  border-radius: 8px;
  width: 100%;
  max-width: 250px;
  box-shadow: 2px 2px 5px rgba(0, 0, 0, 0.1);
  text-align: center;
  transition: transform 0.3s ease;
}

.menu-item:hover {
  transform: translateY(-5px);
}

.imagen-plato {
  width: 100%;
  height: 150px;
  object-fit: cover;
  border-radius: 6px;
  margin-bottom: 10px;
}

.precio {
  font-weight: bold;
  color: #e53935;
}

/* Responsive: ajustar layout en móviles */
@media (max-width: 600px) {
  .menu-items {
    gap: 15px;
  }

  .menu-item {
    max-width: 100%;
    width: 100%;
  }
}
</style>
