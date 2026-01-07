<template>
  <div class="bg-slate-50 pt-20">

    <footer id="contact" class="bg-slate-900 rounded-t-[3rem] md:rounded-t-[4rem] pt-24 pb-10 px-6 relative overflow-hidden">

      <div class="absolute top-0 left-1/2 -translate-x-1/2 w-[800px] h-[500px] bg-orange-600/10 rounded-full blur-[100px] pointer-events-none"></div>

      <div class="container mx-auto text-center relative z-10">

        <h2 class="text-4xl md:text-6xl font-black text-white mb-6 tracking-tight leading-tight">
          Let's Work <br class="md:hidden" />
          <span class="text-orange-500">Together.</span>
        </h2>

        <p class="text-slate-400 text-lg md:text-xl max-w-2xl mx-auto mb-12 leading-relaxed">
          Punya ide proyek menarik atau ingin berkolaborasi? <br class="hidden md:block"/>
          Get in touch with me.
        </p>

        <div class="flex flex-col md:flex-row justify-center gap-4 mb-20">
          <a href="mailto:farisandi458@gmail.com" class="inline-flex items-center justify-center gap-3 px-10 py-5 bg-orange-500 text-white rounded-full font-bold text-lg hover:bg-orange-600 transition-all shadow-xl shadow-orange-500/20 hover:scale-105">
            <span>✉️ Kirim Email</span>
          </a>
        </div>


         <div class="border-t border-slate-800 pt-8 flex flex-col md:flex-row items-center justify-between gap-6 text-sm text-slate-500">

          <p>&copy; {{ new Date().getFullYear() }} Faris Andi Muhammad. All rights reserved.</p>

          <div class="flex items-center gap-6">

            <a href="https://github.com/Farisandim379" target="_blank" class="flex items-center gap-2 hover:text-white transition-colors group">
              <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="group-hover:text-orange-500 transition-colors"><path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"></path></svg>
              <span>GitHub</span>
            </a>

            <a href="https://linkedin.com/in/faris-andi-muhammad-5200ba2b9/" target="_blank" class="flex items-center gap-2 hover:text-white transition-colors group">
              <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="group-hover:text-blue-500 transition-colors"><path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z"></path><rect x="2" y="9" width="4" height="12"></rect><circle cx="4" cy="4" r="2"></circle></svg>
              <span>LinkedIn</span>
            </a>

            <a href="https://instagram.com" target="_blank" class="flex items-center gap-2 hover:text-white transition-colors group">
              <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="group-hover:text-pink-500 transition-colors"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"></rect><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"></path><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"></line></svg>
              <span>Instagram</span>
            </a>

          </div>
          
        </div>


      </div>
    </footer>
  </div>
</template>
