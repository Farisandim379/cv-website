<script setup>
import { ref } from 'vue';
import SectionTitle from './SectionTitle.vue';

// Data Sertifikat (Diperbarui sesuai PDF yang diupload)
const certificates = ref([
  {
    id: 1,
    title: 'Belajar Fundamental Back-End dengan JavaScript',
    issuer: 'Dicoding Indonesia',
    date: 'Berlaku hingga 24 Des 2028',
    image: '/foto/fundamentalBackend.jpg',
    credentialId: '07Z6J6N62XQR', // ID dari PDF Fundamental Backend
    link: 'https://www.dicoding.com/certificates/07Z6J6N62XQR'
  },
  {
    id: 2,
    title: 'Belajar Back-End Pemula dengan JavaScript',
    issuer: 'Dicoding Indonesia',
    date: 'Berlaku hingga 29 Okt 2028',
    image: '/foto/belajarBackend.jpg',
    credentialId: 'MRZM660MRPYQ', // ID dari PDF Backend Pemula
    link: 'https://www.dicoding.com/certificates/MRZM660MRPYQ'
  },
  {
    id: 3,
    title: 'Belajar Dasar Cloud dan Gen AI di AWS',
    issuer: 'Dicoding & AWS',
    date: 'Berlaku hingga 16 Okt 2028',
    image: '/foto/dasarCloud.jpg',
    credentialId: 'EYX4KGR15PDL', // ID dari PDF Dasar Cloud
    link: 'https://www.dicoding.com/certificates/EYX4KGR15PDL'
  },
  {
    id: 4,
    title: 'Belajar Fundamental Aplikasi Web dengan React',
    issuer: 'Dicoding Indonesia',
    date: 'Berlaku hingga 09 Okt 2028',
    image: '/foto/fundamentalReact.jpg',
    credentialId: 'EYX4KVW35PDL', // ID dari PDF Fundamental React
    link: 'https://www.dicoding.com/certificates/EYX4KVW35PDL'
  },
  {
    id: 5,
    title: 'Belajar Membuat Aplikasi Web dengan React',
    issuer: 'Dicoding Indonesia',
    date: 'Berlaku hingga 24 Sep 2028',
    image: '/foto/belajarReact.jpg',
    credentialId: 'MRZM6Q2DRPYQ', // ID dari PDF Belajar React
    link: 'https://www.dicoding.com/certificates/MRZM6Q2DRPYQ'
  }
]);
</script>

<template>
  <section id="certificates" class="py-24 bg-gray-50">
    <div class="container mx-auto px-6">

      <div class="max-w-3xl mx-auto mb-16 text-center">
        <SectionTitle title="Lisensi & Sertifikasi" subtitle="Validasi kompetensi profesional dari platform terpercaya." />
      </div>

      <div class="grid md:grid-cols-2 gap-8 max-w-5xl mx-auto">

        <div
          v-for="cert in certificates"
          :key="cert.id"
          class="group bg-white p-6 rounded-[2rem] border border-gray-100 shadow-xl shadow-gray-200/40 hover:shadow-orange-500/10 hover:border-orange-200 transition-all duration-300 hover:-translate-y-1 flex items-start gap-6"
        >
          <div class="w-20 h-20 flex-shrink-0 bg-slate-50 rounded-2xl flex items-center justify-center p-2 group-hover:bg-orange-50 transition-colors">
            <img :src="cert.image" alt="Sertifikat Logo" class="w-full h-full object-contain filter grayscale group-hover:grayscale-0 transition-all duration-300" />
          </div>

          <div class="flex-grow">
            <h3 class="text-lg font-bold text-slate-900 leading-tight mb-2 group-hover:text-orange-600 transition-colors">
              {{ cert.title }}
            </h3>

            <div class="text-sm mb-4">
              <p class="font-semibold text-slate-600">{{ cert.issuer }}</p>
              <p class="text-xs text-slate-400 mt-1">{{ cert.date }}</p>
            </div>

            <div class="inline-flex items-center gap-2 bg-slate-50 px-3 py-1.5 rounded-lg border border-slate-100 group-hover:border-orange-100 transition-colors">
              <span class="text-xs font-medium text-slate-400 uppercase tracking-wider">Credential:</span>
              <a
                :href="cert.link"
                target="_blank"
                class="text-xs font-bold text-slate-700 hover:text-orange-600 hover:underline decoration-orange-400 underline-offset-2 transition-all"
              >
                {{ cert.credentialId }} ↗
              </a>
            </div>

          </div>
        </div>

      </div>

    </div>
  </section>
</template>
