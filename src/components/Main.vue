<!-- src/components/MainLayout.vue -->
<script setup>
const { clickCount: aantal } = defineProps({
  clickCount: {
    type: Number,
    required: true,
  },
});
</script>

<template>
  <main class="site-main">
    <!-- Onder de sections laten we zien hoe vaak er geklikt is -->
    <section class="info-section">
      <h3>Interactie</h3>
      <p>
        De knop in de header is
        <strong>{{ aantal }}</strong>
        keer aangeklikt.
      </p>
    </section>
  </main>
</template>

<style scoped>
.site-main {
  flex: 1;
  padding: 2rem;
  max-width: 960px;
  margin: 0 auto;
}

.site-main section + section {
  margin-top: 2rem;
}

.site-main h2 {
  margin-bottom: 0.5rem;
}

.info-section {
  margin-top: 3rem;
  padding-top: 1.5rem;
  border-top: 1px solid #ddd;
}
</style>