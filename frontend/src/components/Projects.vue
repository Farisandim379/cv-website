<script setup>
import { ref } from 'vue';
import SectionTitle from './SectionTitle.vue';

// Data Projects (4 Item)
const projects = ref([
  {
    id: 1,
    title: 'Website Topupin',
    category: 'E-Commerce',
    description: 'Platform top-up game otomatis dengan sistem pembayaran terintegrasi.',
    image: '/foto/Topupin.webp',
    tech: ['Laravel', 'MySQL'],
    link: 'https://topupinjg.sgp.dom.my.id/'
  },
  {
    id: 2,
    title: 'Protek Dashboard',
    category: 'Monitoring System',
    description: 'Capstone Project: Visualisasi data real-time untuk memantau performa mesin pabrik.',
    image: '/foto/compassUi.png',
    tech: ['React.js', 'Express.js', 'FastAPI'],
    link: 'https://frontend-protek.vercel.app/'
  },
  {
    id: 3,
    title: 'CatatanQu',
    category: 'Productivity',
    description: 'Aplikasi catatan harian dengan fitur CRUD yang responsif dan cepat.',
    image: '/foto/catatanQu.png',
    tech: ['React', 'Context API', 'Tailwind'],
    link: 'https://catatan-qu-silk.vercel.app/'
  },
  {
    id: 4,
    title: 'Itzy Company Profile',
    category: 'Web Design',
    description: 'Website profil perusahaan dengan desain modern dan animasi interaktif.',
    image: '/foto/itzy.png',
    tech: ['HTML', 'CSS', 'JavaScript'],
    link: 'https://itzymyfav.netlify.app/'
  },
]);
</script>

<template>
  <section id="projects" class="py-24 bg-gray-50">
    <div class="container mx-auto px-6">

      <div class="max-w-2xl mx-auto text-center mb-16">
         <SectionTitle title="Proyek Unggulan" subtitle="Karya terpilih yang saya kerjakan dengan dedikasi." />
      </div>

      <div class="grid md:grid-cols-2 gap-8 md:gap-10">

        <div
          v-for="project in projects"
          :key="project.id"
          class="group bg-white rounded-[2.5rem] p-4 border border-gray-100 shadow-xl shadow-gray-200/40 hover:shadow-2xl hover:shadow-orange-500/10 hover:border-orange-200 transition-all duration-500 hover:-translate-y-2 flex flex-col"
        >
          <div class="relative h-64 md:h-72 rounded-[2rem] overflow-hidden mb-6 bg-gray-100">
            <img
              :src="project.image"
              :alt="project.title"
              class="w-full h-full object-cover transform group-hover:scale-110 transition-transform duration-700 ease-in-out"
            />

            <div class="absolute inset-0 bg-slate-900/10 group-hover:bg-slate-900/30 transition-colors duration-500"></div>

            <div class="absolute top-4 left-4 bg-white/90 backdrop-blur-md px-4 py-2 rounded-full text-xs font-bold text-slate-800 shadow-sm">
              {{ project.category }}
            </div>

            <a :href="project.link" target="_blank" class="absolute bottom-4 right-4 w-12 h-12 bg-white rounded-full flex items-center justify-center text-slate-900 shadow-lg hover:bg-orange-500 hover:text-white transition-all duration-300 transform scale-90 opacity-0 group-hover:scale-100 group-hover:opacity-100 translate-y-2 group-hover:translate-y-0">
               <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-5 h-5">
                 <path stroke-linecap="round" stroke-linejoin="round" d="M4.5 19.5l15-15m0 0H8.25m11.25 0v11.25" />
               </svg>
            </a>
          </div>

          <div class="px-4 pb-4 flex-grow flex flex-col">
            <div class="mb-4">
               <h3 class="text-2xl font-black text-slate-900 mb-2 group-hover:text-orange-600 transition-colors">
                 {{ project.title }}
               </h3>
               <p class="text-slate-500 text-sm leading-relaxed line-clamp-2">
                 {{ project.description }}
               </p>
            </div>

            <div class="mt-auto flex flex-wrap gap-2 pt-4 border-t border-gray-100">
              <span v-for="tech in project.tech" :key="tech" class="text-xs font-bold text-slate-500 bg-gray-50 px-3 py-1.5 rounded-lg border border-gray-100 group-hover:border-orange-100 group-hover:bg-orange-50 group-hover:text-orange-600 transition-colors">
                {{ tech }}
              </span>
            </div>
          </div>

        </div>

      </div>

    </div>
  </section>
</template>
