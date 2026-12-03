<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  label: string
  hint?: string
  src?: string
}>()

const imageUrl = computed(() => {
  if (!props.src) return undefined
  return /^(https?:|data:|blob:)/.test(props.src)
    ? props.src
    : `${import.meta.env.BASE_URL}${props.src.replace(/^\//, '')}`
})
</script>

<template>
  <figure class="capture-frame" :class="{ 'has-image': src }">
    <img v-if="src" :src="imageUrl" :alt="label" />
    <template v-else>
      <div class="capture-window"><i /><i /><i /></div>
      <div class="capture-body">
        <span class="capture-icon" aria-hidden="true">＋</span>
        <span class="capture-kicker">YOUR SCREENSHOT HERE</span>
        <strong>{{ label }}</strong>
        <p v-if="hint">{{ hint }}</p>
      </div>
    </template>
    <figcaption v-if="src">{{ label }}</figcaption>
  </figure>
</template>
