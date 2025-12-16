<!-- src/App.vue -->
<script setup>
import { ref } from 'vue';
import Header from '@/components/Header.vue';
import Main from '@/components/Main.vue';
import Footer from '@/components/Footer.vue';


// State die we via het event laten veranderen
const teller = ref(0);

// Deze functie reageert op het event van SiteHeader
function handleToggleInfo() {
  teller.value++;
}
</script>

<template>
  <div id="app">
    <!-- We luisteren naar het event "toggle-info" -->
    <Header @toggle-info="handleToggleInfo" />

    <!-- We geven de state door als prop aan MainLayout -->
    <Main
      :clickCount="teller"
    />

    <Footer />
  </div>
</template>

<style>
#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}
</style>