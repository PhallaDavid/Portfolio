<template>
  <main class="max-w-6xl mx-auto">
    <!-- Page Title -->
    <header class="mb-16 text-start" data-aos="fade-down">
      <h1 class="text-xl font-bold text-gray-900 dark:text-white mb-4">
        Contact
      </h1>
      <p class=" text-gray-600 dark:text-gray-400 max-w-2xl mx-auto">
        Get in touch with me for collaborations, projects, or just to say hello.
      </p>
    </header>

    <!-- Contact Sections -->
    <section class="space-y-12">
      <!-- Contact Info -->
      <div
        class="group relative p-8 rounded-2xl border border-gray-200 dark:border-gray-800 bg-white dark:bg-gray-900 shadow-lg hover:shadow-xl transition-all duration-300"
        data-aos="fade-left"
        data-aos-delay="150"
      >
        <!-- Icon Badge -->
        <div class="absolute -top-3 left-6">
          <span
            class="px-3 py-1 text-xs font-medium bg-primary-500 text-white rounded-full shadow-lg"
          >
            Get in Touch
          </span>
        </div>

        <!-- Contact Details -->
        <div class="mb-4">
          <h3
            class="text-lg font-bold text-gray-900 dark:text-white mb-1 group-hover:text-primary-600 dark:group-hover:text-primary-400 transition-colors"
          >
            Contact Information
          </h3>
          <p class="text-primary-600 dark:text-primary-400 font-medium text-sm">
            Let's connect and discuss opportunities
          </p>
        </div>

        <!-- Contact Items -->
        <div class="space-y-4">
          <div class="flex items-center gap-3">
            <Icon name="lucide:mail" class="w-5 h-5 text-primary-500" />
            <a
              href="mailto:phalladavid.dev@gmail.com"
              class="text-gray-600 dark:text-gray-400 hover:text-primary-600 dark:hover:text-primary-400 transition-colors"
            >
              phalladavid1@gmail.com
            </a>
          </div>
          <div class="flex items-center gap-3">
            <Icon name="lucide:phone" class="w-5 h-5 text-primary-500" />
            <span class="text-gray-600 dark:text-gray-400">
              (+855) 16 763 049
            </span>
          </div>
          <div class="flex items-center gap-3">
            <Icon name="lucide:map-pin" class="w-5 h-5 text-primary-500" />
            <span class="text-gray-600 dark:text-gray-400">
              Phnom Penh, Cambodia
            </span>
          </div>
        </div>

        <!-- Decorative Element -->
        <div
          class="absolute top-4 right-4 w-12 h-12 bg-gradient-to-br from-primary-500/10 to-purple-500/10 rounded-full flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity"
        >
          <Icon name="lucide:message-circle" class="w-6 h-6 text-primary-500" />
        </div>
      </div>

      <!-- Social Links -->
      <div
        class="group relative p-8 rounded-2xl border border-gray-200 dark:border-gray-800 bg-white dark:bg-gray-900 shadow-lg hover:shadow-xl transition-all duration-300"
        data-aos="fade-right"
        data-aos-delay="300"
      >
        <!-- Icon Badge -->
        <div class="absolute -top-3 left-6">
          <span
            class="px-3 py-1 text-xs font-medium bg-primary-500 text-white rounded-full shadow-lg"
          >
            Social Media
          </span>
        </div>

        <!-- Social Details -->
        <div class="mb-4">
          <h3
            class="text-lg font-bold text-gray-900 dark:text-white mb-1 group-hover:text-primary-600 dark:group-hover:text-primary-400 transition-colors"
          >
            Follow Me
          </h3>
          <p class="text-primary-600 dark:text-primary-400 font-medium text-sm">
            Connect with me on social platforms
          </p>
        </div>

        <!-- Social Links -->
        <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
          <a
            v-for="social in socialLinks"
            :key="social.name"
            :href="social.url"
            target="_blank"
            rel="noopener noreferrer"
            class="flex items-center gap-3 p-3 rounded-lg border border-gray-200 dark:border-gray-700 bg-gray-50 dark:bg-gray-800 hover:bg-primary-50 dark:hover:bg-primary-950/20 hover:border-primary-200 dark:hover:border-primary-800 transition-all"
          >
            <Icon :name="social.icon" class="w-5 h-5 text-primary-500" />
            <span class="text-sm font-medium text-gray-700 dark:text-gray-300">
              {{ social.name }}
            </span>
          </a>
        </div>

        <!-- Decorative Element -->
        <div
          class="absolute top-4 right-4 w-12 h-12 bg-gradient-to-br from-primary-500/10 to-purple-500/10 rounded-full flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity"
        >
          <Icon name="lucide:share" class="w-6 h-6 text-primary-500" />
        </div>
      </div>
    </section>

    <!-- Call to Action -->
    <section class="mt-16 text-center" data-aos="fade-up" data-aos-delay="400">
      <div
        class="p-8 rounded-2xl bg-gradient-to-r from-primary-50 to-purple-50 dark:from-primary-950/20 dark:to-purple-950/20 border border-primary-200/50 dark:border-primary-800/50"
      >
        <h3 class="text-lg font-bold text-gray-900 dark:text-white mb-2">
          Ready to Start a Project?
        </h3>
        <p class="text-gray-600 dark:text-gray-400 mb-6">
          Let's discuss your ideas and bring them to life.
        </p>
        <a
          href="mailto:phalladavid1@gmail.com"
          class="inline-flex items-center gap-2 px-6 py-3 bg-primary-500 hover:bg-primary-600 text-white font-medium rounded-lg transition-colors"
        >
          Send an Email
          <Icon name="lucide:arrow-right" class="w-4 h-4" />
        </a>
      </div>
    </section>
  </main>
</template>

<script setup lang="ts">
import AOS from "aos";
import "aos/dist/aos.css";

useSeoMeta({
  title: "Contact | Phalla David",
  description: "Get in touch with Phalla David for collaborations and opportunities.",
});

onMounted(() => {
  AOS.init({
    duration: 800,
    easing: "ease-in-out",
    once: true,
  });
});

/**
 * Social links data
 */
const socialLinks = [
  {
    name: "Instagram",
    url: "https://www.instagram.com/daviqq____?igsh=dTB5c2JjanZmbmVq&utm_source=qr",
    icon: "mdi:instagram",
  },
  {
    name: "Facebook",
    url: "https://www.facebook.com/share/1BWWwNCabF/?mibextid=wwXIfr",
    icon: "mdi:facebook",
  },
  {
    name: "GitHub",
    url: "https://github.com/PhallaDavid",
    icon: "mdi:github",
  },
  {
    name: "Linkedin",
    url: "https://www.linkedin.com/in/phalla-david-b297b1315?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=ios_app",
    icon: "mdi:linkedin",
  },
  {
    name: "Telegram",
    url: "https://t.me/R4kie",
    icon: "mdi:telegram",
  },
];
</script>
