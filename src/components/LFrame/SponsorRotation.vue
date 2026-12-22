<script setup lang="ts">
import tolkinLogo from '@/assets/tolkin-logo-bone.png'
</script>

<template>
  <div class="logo-slot w-full h-full">
    <img :src="tolkinLogo" class="sponsor-logo" alt="Tolkin" />
  </div>
</template>

<style lang="css" scoped>
.logo-slot {
  display: grid;
  grid-template-rows: 100%;
  grid-template-columns: 100%;
  overflow: hidden;
  /* Vertical padding cut 18px -> 13px to match the 10px-shorter footer, so the logo's
     content box (footer height - 2*padding) is unchanged and the mark renders the same size. */
  padding: 13px 24px;
}

.sponsor-logo {
  grid-area: 1 / 1;
  width: 100%;
  height: 100%;
  object-fit: contain;
}
</style>
