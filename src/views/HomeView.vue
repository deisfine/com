<template>
  <div class="home">
    <small-profile-card
      :data="smallProfileCardData"
      class="home-small-profile-card"
    />
    <div style="flex-basis: 70%"></div>
  </div>
</template>

<script lang="ts" setup>
import SmallProfileCard from "@/components/Home/SmallProfileCard.vue";
import selfie from "@/assets/images/Denis/denis-dumanetskiy-selfie.jpg";

const smallProfileCardData = {
  title: "Denis Dumanetskiy",
  selfie: selfie,
  text: "24 y.o. Frontend Developer & Team Lead. Run a sole proprietorship: web development & SEO services. Passionate about exploring the world through travel and cultural experiences.️",
};
</script>

<style scoped>
.home {
  display: flex;
  gap: 24px;
}

.home-small-profile-card {
  flex-basis: 30%;
}
</style>
