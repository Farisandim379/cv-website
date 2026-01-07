<script setup>
import { ref } from 'vue';
import SectionTitle from './SectionTitle.vue';

// Data Skills dikelompokkan agar layout lebih rapi (mirip screenshot kamu sebelumnya)
const skillCategories = ref([
  {
    id: 1,
    title: 'Languages',
    description: 'Bahasa pemrograman inti yang saya kuasai.',
    items: [
      { name: 'JavaScript', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg' },
      { name: 'TypeScript', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg' },
      { name: 'PHP', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/php/php-original.svg' },
      { name: 'Python', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg' }
    ]
  },
  {
    id: 2,
    title: 'Frameworks & Libs',
    description: 'Tools modern untuk membangun aplikasi cepat.',
    items: [
      { name: 'Express.js', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/express/express-original.svg' },
      { name: 'React', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg' },
      { name: 'Laravel', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/laravel/laravel-original.svg' },
      { name: 'Tailwind', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/tailwindcss/tailwindcss-original.svg' }
    ]
  },
  {
    id: 3,
    title: 'Tools & Database',
    description: 'Pendukung workflow dan manajemen data.',
    items: [
      { name: 'Git', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg' },
      { name: 'PostgreSQL', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg' },
      { name: 'Node.js', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg' },
      { name: 'VS Code', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vscode/vscode-original.svg' },

    ]
  }
]);
</script>

<template>
  <section id="skills" class="py-24 bg-white">
    <div class="container mx-auto px-6">

      <div class="max-w-3xl mx-auto mb-16 text-center">
        <SectionTitle title="Keahlian & Teknologi" subtitle="Tech stack yang saya gunakan untuk membangun produk." />
      </div>

      <div class="grid md:grid-cols-3 gap-8">

        <div
          v-for="category in skillCategories"
          :key="category.id"
          class="group bg-slate-900 rounded-[2.5rem] p-8 md:p-10 border border-slate-800 hover:border-orange-500 transition-all duration-300 hover:shadow-2xl hover:shadow-orange-500/10 flex flex-col"
        >
          <div class="mb-8 border-b border-slate-800 pb-6 group-hover:border-orange-500/30 transition-colors">
            <h3 class="text-2xl font-black text-white mb-2 group-hover:text-orange-500 transition-colors">
              {{ category.title }}
            </h3>
            <p class="text-slate-400 text-sm leading-relaxed">
              {{ category.description }}
            </p>
          </div>

          <div class="grid grid-cols-2 gap-4 mt-auto">
            <div
              v-for="item in category.items"
              :key="item.name"
              class="bg-slate-800/50 rounded-2xl p-4 flex flex-col items-center justify-center gap-3 border border-transparent hover:bg-slate-800 hover:border-slate-700 transition-all"
            >
              <img
                :src="item.icon"
                :alt="item.name"
                class="w-10 h-10 filter grayscale group-hover:grayscale-0 transition-all duration-300 transform group-hover:scale-110"
              />
              <span class="text-xs font-bold text-slate-400 group-hover:text-white transition-colors">
                {{ item.name }}
              </span>
            </div>
          </div>

        </div>

      </div>

    </div>
  </section>
</template>
