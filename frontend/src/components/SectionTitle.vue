<script setup>
defineProps({
  title: String,
  subtitle: String,
  dark: { type: Boolean, default: false } // Tambah prop untuk mode gelap
});
</script>

<template>
  <div class="mb-16 text-center">
    <h2 class="text-4xl md:text-5xl font-black mb-4 tracking-tight" :class="dark ? 'text-white' : 'text-gray-900'">
      {{ title }}
    </h2>
    <p v-if="subtitle" class="text-lg max-w-2xl mx-auto" :class="dark ? 'text-orange-300' : 'text-gray-600'">
      {{ subtitle }}
    </p>
    <div class="w-24 h-1.5 bg-orange-600 mx-auto rounded-full mt-6"></div>
  </div>
</template>
