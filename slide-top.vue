<template>
  <div v-if="$page > 1" class="deck-footer" aria-label="Slide footer">
    <span>NOTOPIA <i /> ĐỒ ÁN 2 · SE122.R11</span>
    <span>{{ String($page).padStart(2, '0') }} / 30</span>
  </div>
</template>
