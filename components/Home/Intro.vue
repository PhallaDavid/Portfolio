<template>
  <div class="space-y-6">
    <!-- Cover container -->
    <div
      class="relative w-full h-32 sm:h-48 bg-gray-300 dark:bg-gray-800 rounded-xl animate-fade-in"
    >
      <!-- Cover image -->
      <NuxtImg
        src="/photo_2024-11-07_10-21-08 (1).jpg"
        alt="Cover"
        class="w-full rounded-lg h-full object-cover"
      />
      <div class="absolute inset-0 bg-gray-800/40 dark:bg-gray-800/60"></div>
      <!-- Avatar overlapping cover -->
      <NuxtImg
        src="/images.jpg"
        alt="Phalla David"
        class="absolute left-1/2 transform -translate-x-1/2 ring-2 border ring-gray-200 border-gray-300 dark:ring-white/10 dark:border-gray-800 hover:ring-4 transition-all duration-300 bg-gray-200 dark:bg-gray-900 rounded-full h-16 w-16 sm:h-20 sm:w-20"
        style="bottom: -10%"
        sizes="64px sm:80px"
        placeholder
        format="webp"
      />
    </div>

    <!-- Name and description -->
    <div class="mt-12 text-center animate-fade-in-up">
      <h1
        class="text-xl font-bold tracking-tight text-gray-800 dark:text-gray-100 animate-slide-in-left"
      >
        Hi, I'm David
      </h1>
      <p class="text-gray-900 dark:text-gray-400 animate-slide-in-right">
        Web developer, Web designer, and tech enthusiast.
      </p>
      <p class="text-gray-900 dark:text-gray-400 animate-slide-in-up">
        Passionate Web Developer focused on building modern, user-friendly
        applications. Motivated by problem-solving, performance, and lifelong
        learning.
      </p>
    </div>
  </div>
</template>

<script setup>
useSeoMeta({
  title: "Phalla David",
  description:
    "Web developer, Web designer, and tech enthusiast. Passionate Web Developer focused on building modern, user-friendly applications. Motivated by problem-solving, performance, and lifelong learning.",
});
</script>

<style scoped>
@keyframes fade-in {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes slide-in-left {
  from {
    opacity: 0;
    transform: translateX(-50px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes slide-in-right {
  from {
    opacity: 0;
    transform: translateX(50px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes slide-in-up {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in {
  animation: fade-in 1s ease-out forwards;
}

.animate-fade-in-up {
  animation: fade-in-up 0.8s ease-out forwards;
}

.animate-slide-in-left {
  animation: slide-in-left 0.8s ease-out forwards;
}

.animate-slide-in-right {
  animation: slide-in-right 0.8s ease-out 0.2s forwards;
}

.animate-slide-in-up {
  animation: slide-in-up 0.8s ease-out 0.4s forwards;
}
</style>
