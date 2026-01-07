<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const navLinks = [
  { name: 'Home', href: '#home' },
  { name: 'Certificate', href: '#certificates' },
  { name: 'Skill', href: '#skills' },
  { name: 'Project', href: '#projects' },
  { name: 'Education', href: '#education' },
  { name: 'Contact', href: '#contact' },
];

const isScrolled = ref(false);
const handleScroll = () => {
  isScrolled.value = window.scrollY > 20;
};

onMounted(() => window.addEventListener('scroll', handleScroll));
onUnmounted(() => window.removeEventListener('scroll', handleScroll));
</script>

<template>
  <div class="fixed top-0 left-0 w-full z-50 flex justify-center py-6 px-4">
    <nav
      class="transition-all duration-300 flex items-center justify-between px-2 pl-6 pr-2 py-2 rounded-full"
      :class="[
        isScrolled
          ? 'bg-slate-900/90 backdrop-blur-md shadow-2xl w-full max-w-5xl'
          : 'bg-slate-900 shadow-xl w-full max-w-4xl'
      ]"
    >
      <a href="#" class="text-xl font-bold text-white flex items-center gap-2">
        <div class="w-8 h-8 bg-orange-600 rounded-full flex items-center justify-center text-white font-black">F</div>
        Faris.
      </a>

      <div class="hidden md:flex items-center gap-1">
        <a
          v-for="link in navLinks"
          :key="link.name"
          :href="link.href"
          class="px-5 py-2 text-sm font-medium text-gray-300 hover:text-white hover:bg-white/10 rounded-full transition-all"
        >
          {{ link.name }}
        </a>
      </div>

      <a href="#contact" class="hidden md:block px-6 py-2.5 bg-white text-slate-900 rounded-full text-sm font-bold hover:bg-orange-500 hover:text-white transition-all">
        Contact Me
      </a>

      <button class="md:hidden p-2 text-white">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7" />
        </svg>
      </button>
    </nav>
  </div>
</template>
