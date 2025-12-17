<template>
  <main class="max-w-6xl mx-auto">
    <!-- Page title -->
    <h1 class="text-xl font-bold text-gray-900 dark:text-white ">
      My Gallery
    </h1>
    <p class=" text-gray-600 mb-12 dark:text-gray-400 ">
      My Gallery showcases a curated selection of images capturing moments from my life, travels, and creative projects.
    </p>
    <section>
      <Swiper :slides-per-view="3" :space-between="16" grab-cursor="true" class="gallery-swiper" :breakpoints="{
        640: { slidesPerView: 1 },
        768: { slidesPerView: 2 },
        1024: { slidesPerView: 3 },
        1280: { slidesPerView: 3 }
      }">
       <SwiperSlide v-for="(item, id) in galleryItems" :key="id">
  <div class="relative animate-scroll  rounded-lg overflow-hidden shadow-lg hover:scale-105 transition-transform duration-300">
    <!-- Gallery Image -->
    <NuxtImg
      :src="item.image"
      alt="Gallery image"
      class="w-full h-48 object-cover"
    />

    <!-- Gray overlay -->
    <div
      class="absolute inset-0 bg-gray-900/50 dark:bg-gray-900/50 opacity-100 hover:opacity-0 transition-opacity duration-300"
    ></div>
  </div>
</SwiperSlide>


      </Swiper>
      <div class="text-end">

      </div>
    </section>
  </main>
</template>

<script lang="ts" setup>
import { Swiper, SwiperSlide } from "swiper/vue";
import "swiper/css";

// Static gallery items
const galleryItems = [
  { title: "Mountain View", image: "/images.jpg" },
  { title: "City Lights", image: "/photo_2025-10-25_22-14-06.jpg" },
  { title: "Beach Sunset", image: "/photo_2025-10-25_22-14-07.jpg" },
  { title: "Forest Trail", image: "/photo_2025-10-25_22-14-09.jpg" },
  { title: "Snow Peaks", image: "/photo_2025-10-25_22-14-08.jpg" },
  { title: "Desert Dunes", image: "/photo_2025-10-25_22-14-07.jpg" },
];
</script>

<style scoped>
.gallery-swiper {
  width: 100%;
}

.gallery-swiper {
  width: 100%;
}
</style>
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
  animation: scroll 5s linear infinite;
}

.hover\:pause-scroll:hover {
  animation-play-state: paused;
}
</style>
