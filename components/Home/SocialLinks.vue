<template>
  <div data-aos="fade-up" data-aos-delay="200">
    <h2 class="uppercase text-xs font-semibold text-gray-400 mb-4">FIND ME ON</h2>
    <div class="space-y-5">
      <NuxtLink
        v-for="link in links"
        :key="link.icon"
        :to="link.url"
        target="_blank"
        external
        class="flex items-end gap-4 dark:hover:text-gray-300 group"
      >
        <span class="text-sm">
          {{ link.name }}
        </span>
        <div
          class="flex-1 border-b border-dashed border-gray-300 dark:border-gray-800 group-hover:border-gray-700"
        ></div>
        <Icon :name="link.icon" class="w-6 h-6"></Icon>
      </NuxtLink>
    </div>
  </div>
</template>

<script lang="ts" setup>
const links = [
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
