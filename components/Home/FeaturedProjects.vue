<template>
  <div data-aos="fade-up" data-aos-delay="100">
    <h2 class="uppercase text-xs font-semibold text-gray-400 mb-6">
      Tech Stack
    </h2>
    <div class="relative overflow-hidden">
      <div class="flex gap-4 animate-scroll hover:pause-scroll">
        <div
          v-for="(tech, id) in techStack"
          :key="id"
          class="relative flex flex-col items-center justify-center w-20 h-20 bg-gray-100 dark:bg-gray-800 rounded-lg p-4 hover:scale-105 transition-all flex-shrink-0 group"
        >
          <div class="absolute inset-0 bg-gray-400 dark:bg-gray-600 rounded-lg opacity-50 group-hover:opacity-0 transition-opacity"></div>
          <Iconify :icon="tech.icon" class="relative w-10 h-10 mb-2 text-gray-700 dark:text-gray-200 group-hover:text-primary-600 dark:group-hover:text-primary-400 transition-colors" />
          <span class="relative text-xs text-gray-600 dark:text-gray-300 group-hover:text-primary-600 dark:group-hover:text-primary-400 transition-colors">{{ tech.name }}</span>
        </div>
        <!-- Duplicate for seamless loop -->
        <div
          v-for="(tech, id) in techStack"
          :key="`dup-${id}`"
          class="relative flex flex-col items-center justify-center w-20 h-20 bg-gray-100 dark:bg-gray-800 rounded-lg p-4 hover:scale-105 transition-all flex-shrink-0 group"
        >
          <div class="absolute inset-0 bg-gray-400 dark:bg-gray-600 rounded-lg opacity-50 group-hover:opacity-0 transition-opacity"></div>
          <Iconify :icon="tech.icon" class="relative w-10 h-10 mb-2 text-gray-700 dark:text-gray-200 group-hover:text-primary-600 dark:group-hover:text-primary-400 transition-colors" />
          <span class="relative text-xs text-gray-600 dark:text-gray-300 group-hover:text-primary-600 dark:group-hover:text-primary-400 transition-colors">{{ tech.name }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { Icon as Iconify } from '@iconify/vue';

const techStack = [
  { name: "GitHub", icon: "mdi:github" },
  { name: "Vue.js", icon: "mdi:vuejs" },
  { name: "Nuxt.js", icon: "mdi:nuxt" },
  { name: "Tailwind CSS", icon: "mdi:tailwind" },
  { name: "TypeScript", icon: "mdi:language-typescript" },
  { name: "Laravel", icon: "mdi:laravel" },
];
</script>

<style scoped>
@keyframes scroll {
  0% {
    transform: translateX(0);
  }
  100% {
    transform: translateX(-50%);
  }
}

.animate-scroll {
  animation: scroll 10s linear infinite;
}

.hover\:pause-scroll:hover {
  animation-play-state: paused;
}
</style>
