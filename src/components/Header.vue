<!-- src/components/SiteHeader.vue -->
<script setup>
// We definiëren welke events deze component kan uitsturen
const emit = defineEmits(['toggle-info']);

function onButtonClick() {
  // We sturen het custom event "toggle-info" naar de parent (App.vue)
  emit('toggle-info');
}
</script>

<template>
  <header class="site-header">
    <h1>Voorbeeld_1_app</h1>

    <!-- Knop die een event naar de parent stuurt -->
    <button type="button" @click="onButtonClick">
      Toon/verberg extra info
    </button>
  </header>
</template>

<style scoped>
.site-header {
  background-color: #222;
  color: #fff;
  padding: 1rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
}

.site-header h1 {
  margin: 0;
}

.site-header nav ul {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  gap: 1rem;
}

.site-header nav a {
  color: #fff;
  text-decoration: none;
}

.site-header nav a:hover {
  text-decoration: underline;
}

button {
  background-color: #4caf50;
  color: #fff;
  border: none;
  padding: 0.5rem 1rem;
  cursor: pointer;
  border-radius: 4px;
}

button:hover {
  background-color: #45a049;
}
</style>