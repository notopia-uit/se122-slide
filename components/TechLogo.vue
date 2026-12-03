<script setup lang="ts">
defineProps<{ file: string; name: string }>()
const base = import.meta.env.BASE_URL
</script>

<template>
  <span class="tech-logo">
    <img :src="`${base}${file}`" :alt="`${name} logo`" />
    <span>{{ name }}</span>
  </span>
</template>
