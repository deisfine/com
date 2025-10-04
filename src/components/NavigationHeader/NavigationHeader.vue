<template>
  <div class="navigation-header">
    <nav>
      <navigation-header-item
        v-for="item in navigationItems"
        :key="item.name"
        :name="item.name"
        :path="item.path"
      />
    </nav>
  </div>
</template>

<script lang="ts" setup>
import NavigationHeaderItem from "./NavigationHeaderItem.vue";
import { navigationItems } from "@/constants/navigationItems";
</script>

<style scoped>
.navigation-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 72px;
  padding: 0 24px;
  z-index: 1;
  background: #1b1f23;
  border-radius: 16px;
  box-shadow: 0 1px 3px rgba(10, 13, 39, 0.25);
}

nav {
  display: flex;
  gap: 16px;
}
</style>
