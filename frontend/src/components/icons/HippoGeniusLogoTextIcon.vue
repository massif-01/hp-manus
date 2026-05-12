<template>
  <svg
    xmlns="http://www.w3.org/2000/svg"
    :width="width"
    :height="height"
    viewBox="0 0 170 38"
    fill="none"
    role="img"
    aria-label="HippoGenius"
  >
    <text
      x="0"
      y="25"
      fill="var(--logo-color)"
      class="hippogenius-logo-text"
    >HippoGenius</text>
  </svg>
</template>

<script setup lang="ts">
defineProps({
  width: {
    type: [String, Number],
    default: 170,
  },
  height: {
    type: [String, Number],
    default: 38,
  },
})
</script>

<style scoped>
.hippogenius-logo-text {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI Variable Display", "Segoe UI", Helvetica, "Apple Color Emoji", Arial, sans-serif, "Segoe UI Emoji", "Segoe UI Symbol";
  font-size: 25px;
  font-weight: 700;
  letter-spacing: 0;
}
</style>
