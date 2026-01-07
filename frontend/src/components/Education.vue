<script setup>
import { ref } from 'vue';
import SectionTitle from './SectionTitle.vue';

// DATA: Disesuaikan PERSIS dengan struktur backend (data.js)
const educationHistory = ref([
  {
    id: 1,
    period: '2023 - Sekarang',
    institution: 'Universitas Amikom Yogyakarta',
    major: 'S1 - Informatika'
  },
  {
    id: 2,
    period: '2019 - 2022',
    institution: 'MAN 1 Salatiga',
    major: 'MIPA'
  },
]);
</script>

<template>
  <section id="education" class="py-24 bg-white">
    <div class="container mx-auto px-6">

      <div class="max-w-3xl mx-auto mb-16 text-center">
        <SectionTitle title="Riwayat Pendidikan" subtitle="Jejak akademis yang membentuk keahlian saya." />
      </div>

      <div class="max-w-3xl mx-auto relative">

        <div class="absolute left-[19px] top-4 bottom-0 w-[2px] bg-slate-100"></div>

        <div
          v-for="(item, index) in educationHistory"
          :key="item.id"
          class="relative pl-16 py-6 group first:pt-0 last:pb-0"
        >
          <div class="absolute left-0 top-7 w-10 h-10 bg-white border-2 border-slate-100 rounded-full flex items-center justify-center z-10 group-hover:border-orange-500 transition-colors duration-300">
             <div class="w-3 h-3 bg-slate-300 rounded-full group-hover:bg-orange-500 group-hover:scale-125 transition-all duration-300"></div>
          </div>

          <div class="bg-white p-6 md:p-8 rounded-[2rem] border border-slate-100 shadow-xl shadow-slate-200/40 hover:shadow-orange-100/50 hover:border-orange-200 transition-all duration-300 hover:-translate-y-1">

            <span class="inline-block px-4 py-1.5 rounded-full bg-orange-50 text-orange-600 text-xs font-bold tracking-wide mb-4 border border-orange-100">
              {{ item.period }}
            </span>

            <h3 class="text-2xl font-black text-slate-900 mb-1">
              {{ item.institution }}
            </h3>

            <p v-if="item.major" class="text-slate-500 font-medium text-lg">
              {{ item.major }}
            </p>
          </div>

        </div>

      </div>
    </div>
  </section>
</template>
