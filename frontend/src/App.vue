<script setup>
import { RouterView } from 'vue-router';
import Navbar from '@/components/Navbar.vue';
</script>

<template>
  <div class="min-h-screen bg-gray-50 text-gray-800 font-sans selection:bg-orange-500 selection:text-white overflow-x-hidden">
    <Navbar />
    <RouterView />
  </div>
</template>
