<template>
  <div class="default-view">
    <navigation-header />

    <Transition name="route-fade" mode="out-in">
      <router-view />
    </Transition>
  </div>
</template>

<script lang="ts" setup>
import NavigationHeader from "@/components/NavigationHeader/NavigationHeader.vue";
</script>

<style scoped>
.default-view {
  position: relative;
  z-index: 1;
  padding: 24px 40px;
  display: flex;
  flex-direction: column;
  max-width: 1460px;
  margin: 0 auto;
  width: 100%;
  gap: 24px;
  pointer-events: none;
}

.route-fade-enter-active,
.route-fade-leave-active {
  transition: all 0.5s ease;
  transform-origin: center;
}

.route-fade-enter-from,
.route-fade-leave-to {
  opacity: 0;
  transform: translateY(-20px);
}

.route-fade-leave-from,
.route-fade-enter-to {
  opacity: 1;
  transform: scale(1) rotate(0deg);
}
</style>
