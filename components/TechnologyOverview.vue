<script setup lang="ts">
const technologies = [
  { name: 'Next.js', role: 'Web application', file: 'nextjs-logo.svg' },
  { name: 'React', role: 'User interface', file: 'react-logo.svg' },
  { name: 'BlockNote', role: 'Rich-text editor', file: 'blocknote-logo.svg' },
  { name: 'Yjs', role: 'Collaborative state', file: 'yjs-logo.svg' },
  { name: 'Hocuspocus', role: 'Collaboration server', file: 'tiptap-logo.svg' },
  { name: 'Go', role: 'Domain services', file: 'go-logo.svg' },
  { name: 'NestJS', role: 'Node services', file: 'nestjs-logo.svg' },
  { name: 'PostgreSQL', role: 'Application data', file: 'postgres-logo.svg' },
  { name: 'Meilisearch', role: 'Committed-note search', file: 'meilisearch-logo.svg' },
  { name: 'Redpanda', role: 'Kafka-compatible events', file: 'redpanda-logo.svg' },
]
const base = import.meta.env.BASE_URL
</script>

<template>
  <div class="technology-overview">
    <div v-for="technology in technologies" :key="technology.name" class="technology-tile">
      <img :src="`${base}${technology.file}`" :alt="`${technology.name} logo`" />
      <b>{{ technology.name }}</b>
      <span>{{ technology.role }}</span>
    </div>
  </div>
</template>
