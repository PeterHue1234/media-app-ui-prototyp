<script setup>
defineProps({
  title: String,
  subtitle: String,
  cards: Array
})
</script>

<template>
  <div class="page-header">
    <h1 class="page-title">{{ title }}</h1>
    <p class="page-subtitle">{{ subtitle }}</p>
  </div>

  <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px;">
    <div v-for="card in cards" :key="card.title" class="card">
      <h3 style="margin-top: 0;">{{ card.title }}</h3>
      <p style="color: #64748b;">{{ card.text }}</p>
    </div>
  </div>
</template>