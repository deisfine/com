<template>
  <component
    :is="iconComponent"
    class="d-icon"
    :color="props.color"
    :size="props.size"
  />
</template>

<script lang="ts" setup>
import { computed, defineProps } from "vue";
import * as DIcons from "@/components/UI/DIcon/Icons/index";

const props = defineProps<{
  name: string;
  color?: string;
  size?: number;
}>();

const iconComponent = computed(() => {
  const key = `${props.name}Icon` as keyof typeof DIcons;
  return DIcons[key] || null;
});
</script>
