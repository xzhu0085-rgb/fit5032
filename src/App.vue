<template>
  <div class="contrast-fix">
    <MyName />
    <JSONLab />
  </div>
</template>

<script setup>
import MyName from './components/MyName.vue'
import JSONLab from './components/JSONLab.vue'
</script>

<style scoped>
/* make all texts inside app readable regardless of global theme */
.contrast-fix, .contrast-fix *{
  color:#111827 !important;
  opacity:1 !important;
  text-shadow:none !important;
  filter:none !important;
  mix-blend-mode:normal !important;
}
</style>
