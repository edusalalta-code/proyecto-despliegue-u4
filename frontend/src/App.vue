<script setup>
import { ref, onMounted } from 'vue';

const rawApiUrl = import.meta.env.VITE_API_URL || 'http://localhost:3000';
const API_URL = rawApiUrl.trim().replace(/^\[|\]$/g, '').replace(/\/+$/, '');

const items = ref([]);
const nuevoTitulo = ref('');
const cargando = ref(false);

const cargarItems = async () => {
  cargando.value = true;
  try {
    const res = await fetch(`${API_URL}/api/items`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    items.value = await res.json();
  } catch (e) {
    console.error('Error cargando datos:', e);
  } finally {
    cargando.value = false;
  }
};

const agregarItem = async () => {
  if (!nuevoTitulo.value.trim()) return;
  const res = await fetch(`${API_URL}/api/items`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ titulo: nuevoTitulo.value.trim() })
  });
  if (!res.ok) {
    console.error('Error creando item:', res.status);
    return;
  }
  nuevoTitulo.value = '';
  await cargarItems();
};

const eliminarItem = async (id) => {
  const res = await fetch(`${API_URL}/api/items/${id}`, { method: 'DELETE' });
  if (!res.ok) {
    console.error('Error eliminando item:', res.status);
    return;
  }
  await cargarItems();
};

onMounted(cargarItems);
</script>

<template>
  <main style="max-width: 500px; margin: 2rem auto; font-family: sans-serif;">
    <h1>Gestor de Actividades - Producción</h1>
    <form @submit.prevent="agregarItem" style="display: flex; gap: 8px; margin-bottom: 1rem;">
      <input v-model="nuevoTitulo" placeholder="Nueva actividad..." style="flex: 1; padding: 8px;" />
      <button type="submit" style="padding: 8px 16px;">Agregar</button>
    </form>

    <p v-if="cargando">Cargando desde API...</p>
    <ul style="list-style: none; padding: 0;">
      <li v-for="item in items" :key="item._id" style="display: flex; justify-content: space-between; padding: 8px; border-bottom: 1px solid #ddd;">
        <span>{{ item.titulo }}</span>
        <button @click="eliminarItem(item._id)">Eliminar</button>
      </li>
    </ul>
  </main>
</template>