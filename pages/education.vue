<template>
  <main class="max-w-6xl mx-auto">
    <!-- Page Title -->
    <header class="mb-16 text-start" data-aos="fade-down">
      <h1 class="text-xl font-bold text-gray-900 dark:text-white mb-4">
        Education
      </h1>
      <p class=" text-gray-600 dark:text-gray-400 max-w-2xl mx-auto">
        My educational background and academic journey in technology and web
        development.
      </p>
    </header>

    <!-- Education Sections -->
    <section class="space-y-12">
      <div
        v-for="(edu, index) in education"
        :key="edu.year"
        class="group relative p-8 rounded-2xl border border-gray-200 dark:border-gray-800 bg-white dark:bg-gray-900 shadow-lg hover:shadow-xl transition-all duration-300"
        :data-aos="index % 2 === 0 ? 'fade-left' : 'fade-right'"
        :data-aos-delay="index * 150"
      >
        <!-- Year Badge -->
        <div class="absolute -top-3 left-6">
          <span
            class="px-3 py-1 text-xs font-medium bg-primary-500 text-white rounded-full shadow-lg"
          >
            {{ edu.year }}
          </span>
        </div>

        <!-- School & Major -->
        <div class="mb-4">
          <h3
            class="text-lg font-bold text-gray-900 dark:text-white mb-1 group-hover:text-primary-600 dark:group-hover:text-primary-400 transition-colors"
          >
            {{ edu.school }}
          </h3>
          <p class="text-primary-600 dark:text-primary-400 font-medium text-sm">
            {{ edu.major }}
          </p>
        </div>

        <!-- Description -->
        <p
          class="text-gray-600 dark:text-gray-400 text-sm leading-relaxed mb-4"
        >
          {{
            edu.description ||
            "Building foundational knowledge in various subjects."
          }}
        </p>

        <!-- Decorative Element -->
        <div
          class="absolute top-4 right-4 w-12 h-12 bg-gradient-to-br from-primary-500/10 to-purple-500/10 rounded-full flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity"
        >
          <Icon name="lucide:graduation-cap" class="w-6 h-6 text-primary-500" />
        </div>
      </div>
    </section>

    <!-- Call to Action -->
    <section class="mt-16 text-center" data-aos="fade-up" data-aos-delay="400">
      <div
        class="p-8 rounded-2xl bg-gradient-to-r from-primary-50 to-purple-50 dark:from-primary-950/20 dark:to-purple-950/20 border border-primary-200/50 dark:border-primary-800/50"
      >
        <h3 class="text-lg font-bold text-gray-900 dark:text-white mb-2">
          Let's Connect
        </h3>
        <p class="text-gray-600 dark:text-gray-400 mb-6">
          Interested in learning more about my background?
        </p>
        <NuxtLink
          to="/experience"
          class="inline-flex items-center gap-2 px-6 py-3 bg-primary-500 hover:bg-primary-600 text-white font-medium rounded-lg transition-colors"
        >
          View Experience
          <Icon name="lucide:arrow-right" class="w-4 h-4" />
        </NuxtLink>
      </div>
    </section>
  </main>
</template>

<script setup lang="ts">
import AOS from "aos";
import "aos/dist/aos.css";

useSeoMeta({
  title: "Education | Phalla David",
  description:
    "Educational background including school, major, and academic experience.",
});

onMounted(() => {
  AOS.init({
    duration: 800,
    easing: "ease-in-out",
    once: true,
  });
});

/**
 * Education data
 */
const education = [
  {
    year: "2008 – 2015",
    school: "Hun Sen Svaytany Primary School",
    major: "Primary Education",
  },
  {
    year: "2015 – 2021",
    school: "Hun Sen S'aang High School",
    major: "Secondary Education",
  },
  {
    year: "2021 - 2024",
    school: "Royal University of Phnom Penh",
    major: "Master of Information Technology",
    description:
      "Continued education in web development, software engineering, databases, and modern programming practices.",
  },
  {
    year: "2024",
    school: "Etec Center Institute of Technology",
    major: "Bachelor of Information Technology",
    description: "Learning short courses in web development.",
  },
];
</script>
