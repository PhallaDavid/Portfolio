<template>
  <main class="max-w-6xl mx-auto">
    <!-- Page Title -->
    <header class="mb-16 text-start" data-aos="fade-down">
      <h1 class="text-xl font-bold text-gray-900 dark:text-white mb-4">
        Experience
      </h1>
      <p class=" text-gray-600 dark:text-gray-400 max-w-2xl mx-auto">
        My professional journey and work experience in web development and
        technology.
      </p>
    </header>

    <!-- Experience Sections -->
    <section class="space-y-12">
      <div
        v-for="(exp, index) in experience"
        :key="exp.year"
        class="group relative p-8 rounded-2xl border border-gray-200 dark:border-gray-800 bg-white dark:bg-gray-900 shadow-lg hover:shadow-xl transition-all duration-300"
        :data-aos="index % 2 === 0 ? 'fade-left' : 'fade-right'"
        :data-aos-delay="index * 150"
      >
        <!-- Year Badge -->
        <div class="absolute -top-3 left-6">
          <span
            class="px-3 py-1 text-xs font-medium bg-primary-500 text-white rounded-full shadow-lg"
          >
            {{ exp.year }}
          </span>
        </div>

        <!-- Company & Position -->
        <div class="mb-4">
          <h3
            class="text-lg font-bold text-gray-900 dark:text-white mb-1 group-hover:text-primary-600 dark:group-hover:text-primary-400 transition-colors"
          >
            {{ exp.company }}
          </h3>
          <p class="text-primary-600 dark:text-primary-400 font-medium text-sm">
            {{ exp.position }}
          </p>
        </div>

        <!-- Description -->
        <p
          class="text-gray-600 dark:text-gray-400 text-sm leading-relaxed mb-4"
        >
          {{ exp.description }}
        </p>

        <!-- Technologies -->
        <div
          v-if="exp.technologies && exp.technologies.length"
          class="space-y-2"
        >
          <p
            class="text-xs font-medium text-gray-500 dark:text-gray-500 uppercase tracking-wide"
          >
            Technologies
          </p>
          <div class="flex flex-wrap gap-2">
            <span
              v-for="tech in exp.technologies"
              :key="tech"
              class="px-3 py-1 text-xs font-medium bg-gray-100 dark:bg-gray-800 text-gray-700 dark:text-gray-300 rounded-lg hover:bg-primary-100 dark:hover:bg-primary-900/30 transition-colors"
            >
              {{ tech }}
            </span>
          </div>
        </div>

        <!-- Decorative Element -->
        <div
          class="absolute top-4 right-4 w-12 h-12 bg-gradient-to-br from-primary-500/10 to-purple-500/10 rounded-full flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity"
        >
          <Icon name="lucide:briefcase" class="w-6 h-6 text-primary-500" />
        </div>
      </div>
    </section>

    <!-- Call to Action -->
    <section class="mt-16 text-center" data-aos="fade-up" data-aos-delay="400">
      <div
        class="p-8 rounded-2xl bg-gradient-to-r from-primary-50 to-purple-50 dark:from-primary-950/20 dark:to-purple-950/20 border border-primary-200/50 dark:border-primary-800/50"
      >
        <h3 class="text-lg font-bold text-gray-900 dark:text-white mb-2">
          Let's Work Together
        </h3>
        <p class="text-gray-600 dark:text-gray-400 mb-6">
          Interested in collaborating on your next project?
        </p>
        <NuxtLink
          to="/contact"
          class="inline-flex items-center gap-2 px-6 py-3 bg-primary-500 hover:bg-primary-600 text-white font-medium rounded-lg transition-colors"
        >
          Get In Touch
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
  title: "Experience | Phalla David",
  description:
    "Professional experience and work history in web development and technology.",
});

onMounted(() => {
  AOS.init({
    duration: 800,
    easing: "ease-in-out",
    once: true,
  });
});

/**
 * Experience data
 */
const experience = [
  {
    year: "2024 - 2025 (4 months)",
    company: "Codex Solutions",
    position: "Internship Web Developer",
    description:
      "Contributing to web development projects by assisting in building and maintaining websites and web applications using modern technologies and best practices.",
    technologies: [
      "Laravel",
      "Html",
      "CSS",
      "JavaScript",
      "Tailwind CSS",
      "MySQL",
      "Git",
    ],
  },
  {
    year: "2025 - Present",
    company: "Anakut Digital Solutions",
    position: "Web Developer",
    description:
      "Building personal projects to enhance skills in modern web technologies, learning best practices, and exploring new frameworks and tools.",
    technologies: [
      "JavaScript",
      "Nuxt.js",
      "Vue.js",
      "Git lab",
      "Laravel",
      "Tailwind CSS",
      "HTML",
      "CSS",
      "MySQL",
      "PHP",
      "Vuetify",
    ],
  },
];
</script>
