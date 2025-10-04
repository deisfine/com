<template>
  <DefaultView />
  <div
    id="particles-js"
    style="position: absolute; width: 100%; height: 100%; z-index: 0"
  ></div>
</template>

<script lang="ts" setup>
import { onMounted } from "vue";
import DefaultView from "./views/DefaultView.vue";

import { tsParticles } from "tsparticles-engine";
import { loadFull } from "tsparticles";

onMounted(async () => {
  await loadFull(tsParticles);

  tsParticles.load("particles-js", {
    particles: {
      number: { value: 75, density: { enable: true, value_area: 800 } },
      color: { value: "#41B883" },
      shape: { type: "circle" },
      opacity: { value: 0.1 },
      size: { value: 2, random: true },
      line_linked: {
        enable: true,
        distance: 150,
        color: "#ffffff",
        opacity: 0.1,
        width: 1,
      },
      move: { enable: true, speed: 1.5, out_mode: "out" },
    },
    interactivity: {
      detect_on: "canvas",
      events: {
        onhover: { enable: true, mode: "grab" },
        resize: true,
      },
      modes: { grab: { distance: 200, line_linked: { opacity: 0.1 } } },
    },
    retina_detect: true,
  });
});
</script>
<style>
body {
  margin: 0;
  padding: 0;
  background-color: #090909;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  appearance: none;
  text-decoration: none;
  -webkit-appearance: none;
}

svg path {
  transition: 0.2s ease-in-out;
}

h1 {
  font-size: 24px;
  font-weight: 500;
  line-height: 1;
  color: #fff;
}

p {
  font-size: 15px;
  line-height: 1.7;
  color: #fff;
  opacity: 0.95;
}

#app {
  font-family: "Inter", sans-serif;
  font-optical-sizing: auto;
  font-weight: 400;
  font-style: normal;
  color: #fff;
  min-height: 100dvh;
  display: flex;
}

#deisfine-background {
  position: absolute;
  z-index: 0;
  top: 0;
  bottom: 0;
  left: 0;
  right: 0;
}
</style>
