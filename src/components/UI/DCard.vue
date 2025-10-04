<script lang="ts" setup>
import { computed, defineProps } from "vue";

const props = defineProps({
  color: {
    type: String,
    default: "#1b1f23",
  },
  borderRadius: {
    type: Number,
    default: 16,
  },
});

const style = computed(() => ({
  backgroundColor: props.color,
  borderRadius: `${props.borderRadius}px`,
}));
</script>
<template>
  <div class="d-card" :style="style">
    <slot></slot>
  </div>
</template>

<style scoped>
.d-card {
  padding: 24px;
  box-shadow: 0 2px 3px rgba(10, 13, 39, 0.25);
  pointer-events: auto;
}
</style>
