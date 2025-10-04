<template>
  <div class="navigation-header-item">
    <router-link :to="props.path">{{ props.name }}</router-link>
  </div>
</template>

<script lang="ts" setup>
import { defineProps } from "vue";

const props = defineProps<{
  name: string;
  path: string;
}>();
</script>

<style scoped>
.navigation-header-item a {
  padding: 12px 16px;
  text-decoration: none;
  background-color: #1b1f23;
  font-size: 16px;
  font-weight: 500;
  border-radius: 8px;
  color: #fff;
  transition: 0.2s ease-in-out;
  pointer-events: auto;
  position: relative;
}

.navigation-header-item a:hover {
  transform: scale(1.2);
}

.navigation-header-item a.router-link-exact-active {
  background-color: #24292e;
  box-shadow: 0 1px 3px rgba(10, 13, 39, 0.25);
}
</style>
