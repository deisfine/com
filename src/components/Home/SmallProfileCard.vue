<script lang="ts" setup>
import { defineProps } from "vue";
import DCard from "@/components/UI/DCard.vue";
import DButton from "@/components/UI/DButton.vue";

const props = defineProps<{
  data: {
    title: string;
    selfie: string;
    text: string;
  };
}>();
</script>

<template>
  <d-card>
    <div class="small-profile-card">
      <img :src="props.data.selfie" alt="" />
      <div class="small-profile-card-content">
        <div class="small-profile-card-title-container">
          <span class="pulse-dot" aria-hidden="true"></span>
          <h1>
            {{ props.data.title }}
          </h1>
        </div>
        <p>{{ props.data.text }}</p>
      </div>
      <div class="small-profile-card-buttons">
        <d-button
          label="Contact Me"
          left-icon="Contact"
          @click=" 
            () => {
              console.log('click');
            }
          "
        />
        <d-button label="Explore Works" type="outline" left-icon="Case" />
      </div>
    </div>
  </d-card>
</template>

<style scoped>
.small-profile-card {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  height: 100%;
  gap: 24px;
}

.small-profile-card img {
  max-width: 100%;
  border-radius: 8px;
  object-fit: cover;
  width: 100%;
  height: auto;
}

.small-profile-card-content {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.small-profile-card-title-container {
  display: flex;
  align-items: center;
  gap: 10px;
}

.small-profile-card-buttons {
  display: flex;
  gap: 16px;
  width: 100%;
}

.small-profile-card-buttons d-button {
  flex-grow: 1;
}

.pulse-dot {
  --size: 10px; /* можно переопределить */
  --color: #10b981; /* можно переопределить (пример: зелёный) */

  display: inline-block;
  width: var(--size);
  height: var(--size);
  border-radius: 50%;
  background: var(--color);
  box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.7);
  transform-origin: center;
  animation: pulse 1.6s cubic-bezier(0.4, 0, 0.2, 1) infinite;
}

@keyframes pulse {
  0% {
    transform: scale(1);
    box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.7);
  }
  60% {
    transform: scale(1.2);
    box-shadow: 0 0 0 8px rgba(16, 185, 129, 0);
  }
  100% {
    transform: scale(1);
    box-shadow: 0 0 0 0 rgba(16, 185, 129, 0);
  }
}

/* respect user preference */
@media (prefers-reduced-motion: reduce) {
  .pulse-dot {
    animation: none;
  }
}
</style>
