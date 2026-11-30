<template>
  <div v-if="$nav.currentSlideNo > 1" class="deck-footer">
    <span>NOTOPIA <i /> DEVELOPMENT PROGRESS</span>
    <span>{{ String($nav.currentSlideNo).padStart(2, '0') }} / 30</span>
  </div>
</template>
