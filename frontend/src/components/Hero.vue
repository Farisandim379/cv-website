<script setup>
const profile = {
  name: 'Faris',
  role: 'Fullstack Web Developer',
  description: 'Menciptakan pengalaman web yang interaktif dengan kode yang bersih.',
  // Pastikan path gambar benar
  image: '/foto/profile_picture.png',
};
</script>

<template>
  <section id="hero" class="min-h-screen bg-white relative overflow-hidden pt-32 pb-20">

    <div class="absolute top-0 left-0 w-full h-full overflow-hidden pointer-events-none">
      <div class="absolute top-[-10%] left-[-10%] w-96 h-96 bg-orange-100 rounded-full blur-3xl opacity-50"></div>
      <div class="absolute bottom-[-10%] right-[-10%] w-96 h-96 bg-blue-50 rounded-full blur-3xl opacity-50"></div>
    </div>

    <div class="container mx-auto px-6 relative z-10 text-center">

      <div class="inline-flex items-center gap-2 px-6 py-2 bg-white border border-gray-200 rounded-full shadow-sm mb-8 animate-bounce-slow">
        <span class="text-orange-500">👋</span>
        <span class="font-bold text-gray-800">Hello!</span>
      </div>

      <h1 class="text-5xl md:text-7xl font-black text-slate-900 leading-tight tracking-tight mb-4">
        I'm <span class="text-orange-600">{{ profile.name }},</span><br />
        {{ profile.role }}
      </h1>

      <p class="text-slate-500 text-lg max-w-xl mx-auto mb-8">
        {{ profile.description }}
      </p>

      <div class="flex items-center justify-center gap-6 mb-12">
        <a href="https://github.com/Farisandim379" target="_blank" class="p-3 bg-gray-50 rounded-full text-slate-600 hover:text-white hover:bg-slate-900 transition-all shadow-sm hover:shadow-md hover:-translate-y-1" title="GitHub">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"></path></svg>
        </a>

        <a href="https://linkedin.com/in/faris-andi-muhammad-5200ba2b9/" target="_blank" class="p-3 bg-gray-50 rounded-full text-slate-600 hover:text-white hover:bg-blue-600 transition-all shadow-sm hover:shadow-md hover:-translate-y-1" title="LinkedIn">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z"></path><rect x="2" y="9" width="4" height="12"></rect><circle cx="4" cy="4" r="2"></circle></svg>
        </a>

        <a href="https://instagram.com/fariis_andi" target="_blank" class="p-3 bg-gray-50 rounded-full text-slate-600 hover:text-white hover:bg-pink-600 transition-all shadow-sm hover:shadow-md hover:-translate-y-1" title="Instagram">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"></rect><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"></path><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"></line></svg>
        </a>
      </div>

      <div class="relative max-w-5xl mx-auto mt-10 h-[500px] md:h-[600px] flex justify-center items-end">

        <div class="absolute bottom-0 w-[350px] h-[350px] md:w-[500px] md:h-[500px] bg-orange-600 rounded-full z-0 translate-y-1/4"></div>

        <img
          :src="profile.image"
          alt="Profile"
          class="relative z-10 h-[400px] md:h-[550px] object-cover object-top hover:scale-105 transition-transform duration-500 drop-shadow-2xl mask-image-fade"
        />

        <div class="absolute left-4 md:left-10 top-1/3 z-20 hidden md:block">
          <div class="bg-white p-6 rounded-3xl shadow-xl shadow-gray-200/50 border border-gray-100 max-w-[220px] text-left hover:-translate-y-2 transition-transform">
             <div class="text-4xl font-black text-slate-900 mb-2">Focus.</div>
             <p class="text-slate-500 text-sm font-medium leading-tight mb-4">
               Develop scalable web applications with the latest
               <span class="text-orange-600 font-bold">Techstacks</span>
             </p>
             <div class="w-10 h-10 bg-orange-100 rounded-full flex items-center justify-center text-orange-600">
               ↗
             </div>
          </div>
          <svg class="absolute -bottom-12 -right-12 w-16 h-16 text-slate-300" viewBox="0 0 100 100" fill="none" stroke="currentColor">
            <path d="M10,10 Q50,50 90,10" stroke-width="2" stroke-dasharray="5,5" />
          </svg>
        </div>

        <div class="absolute right-4 md:right-10 top-1/4 z-20 hidden md:block">
          <div class="bg-white p-5 rounded-3xl shadow-xl shadow-gray-200/50 border border-gray-100 text-center hover:-translate-y-2 transition-transform">
             <div class="flex justify-center gap-1 text-orange-500 mb-2">
               <span>★</span><span>★</span><span>★</span><span>★</span><span>★</span>
             </div>
             <h3 class="text-3xl font-black text-slate-900">4 Projects</h3>
             <p class="text-slate-400 text-xs font-bold uppercase tracking-wider mt-1">Completed</p>
             <div class="w-12 h-1 bg-orange-500 mx-auto mt-4 rounded-full"></div>
          </div>
        </div>

        <div class="absolute bottom-10 z-30 flex items-center gap-2 p-2 bg-white/80 backdrop-blur-md border border-white/50 rounded-full shadow-2xl shadow-orange-900/10 transform translate-y-1/2">
          <a href="#projects" class="px-8 py-3 bg-white hover:bg-orange-500 text-slate-900 rounded-full font-bold transition-all border border-gray-200">
            Portofolio
          </a>
        </div>

      </div>

    </div>
  </section>
</template>

<style scoped>
@keyframes bounce-slow {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}
.animate-bounce-slow {
  animation: bounce-slow 3s infinite ease-in-out;
}
</style>
