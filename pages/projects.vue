<template>
  <main class="min-h-screen">
    <AppHeader
      class="mb-12 text-start"
      title="Projects"
      :description="description"
    />

    <div class="text-center space-y-4">
      <h2 class="text-2xl font-bold text-gray-900 dark:text-white">
        Coming Soon...
      </h2>
      <p class="text-gray-600 dark:text-gray-400 max-w-md mx-auto">
        I’ve worked on tons of little projects over the years, but the curated
        list of my main projects will be here soon. Stay tuned!
      </p>
    </div>
  </main>
</template>

<script setup>
const description =
  "I’ve worked on tons of little projects over the years but these are the ones that I’m most proud of. Many of them are open-source, so if you see something that piques your interest, check out the code and contribute if you have ideas for how it can be improved.";

useSeoMeta({
  title: "Projects | Phalla David",
  description,
});
</script>
