<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  label: string
  hint?: string
  src?: string
  poster?: string
}>()

function assetUrl(path?: string) {
  if (!path) return undefined
  return /^(https?:|data:|blob:)/.test(path)
    ? path
    : `${import.meta.env.BASE_URL}${path.replace(/^\//, '')}`
}

const videoUrl = computed(() => assetUrl(props.src))
const posterUrl = computed(() => assetUrl(props.poster))
</script>

<template>
  <figure class="demo-frame">
    <SlidevVideo
      v-if="videoUrl"
      controls
      preload="metadata"
      autoreset="slide"
      :poster="posterUrl"
      :print-poster="posterUrl"
      class="demo-player"
    >
      <source :src="videoUrl" type="video/mp4" />
    </SlidevVideo>
    <img v-else-if="posterUrl" :src="posterUrl" :alt="label" class="demo-poster" />
    <div v-else class="demo-placeholder">
      <span class="demo-play" aria-hidden="true">▶</span>
      <span class="capture-kicker">RECORDED DEMONSTRATION</span>
      <strong>{{ label }}</strong>
      <p v-if="hint">{{ hint }}</p>
    </div>
    <figcaption>{{ label }}</figcaption>
  </figure>
</template>
