<template>
  <button
    :class="classes"
    @click="handleClick"
    @mouseover="handleMouseOver"
    @mouseout="handleMouseOut"
  >
    <d-icon v-if="props?.leftIcon" :name="props.leftIcon" :color="iconColor" />
    <div>{{ props.label }}</div>
    <d-icon
      v-if="props?.rightIcon"
      :name="props.rightIcon"
      :color="iconColor"
    />
  </button>
</template>

<script lang="ts" setup>
import { defineProps, defineEmits, computed, ref } from "vue";
import DIcon from "@/components/UI/DIcon/DIcon.vue";

const buttonHovered = ref(false);

const props = defineProps<{
  label: string;
  type?: string;
  leftIcon?: string;
  rightIcon?: string;
}>();

const emit = defineEmits<{
  (event: "click"): void;
}>();

const handleMouseOver = () => {
  buttonHovered.value = true;
};

const handleMouseOut = () => {
  buttonHovered.value = false;
};

const classes = computed(() => {
  return {
    "d-button": true,
    ...(props.type ? { [props.type as string]: true } : {}),
  };
});

const iconColor = computed(() => {
  if (buttonHovered.value && props.type !== "outline") return "#fff";
  if (props.type === "outline") return "#fff";
  return "#090909";
});

const handleClick = (event: MouseEvent) => {
  event.preventDefault();
  emit("click");
};
</script>

<style scoped>
button.d-button {
  user-select: none;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  gap: 8px;
  padding: 14px 12px;
  font-size: 15px;
  font-weight: 600;
  line-height: 15px;
  border-radius: 4px;
  color: #090909;
  box-shadow: 0 2px 3px rgba(10, 13, 39, 0.4);
  background-color: #fff;
  border: none;
  cursor: pointer;
  transition: color 0.2s ease-in-out, background-color 0.3s ease-in-out;
  pointer-events: auto;
  position: relative;
  overflow: hidden;
  z-index: 0;
}

button.d-button:hover {
  color: #fff;
  background-color: #4167b8;
}

button.d-button.outline {
  background-color: transparent;
  border: solid 1px rgb(255, 255, 255);
  color: #fff;
}

button.d-button.outline:hover {
  background-color: rgba(255, 255, 255, 0.1);
}
</style>
