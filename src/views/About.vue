<template>
  <section id="about" class="min-h-screen flex items-center justify-center bg-[#171616] py-20 overflow-hidden">
    <div class="container mx-auto px-6 relative">
      <div class="absolute top-0 left-1/4 w-96 h-96 bg-cyan-500/5 rounded-full blur-[120px] -z-10 animate-pulse-slow"></div>
      <div class="absolute bottom-0 right-1/4 w-80 h-80 bg-blue-500/5 rounded-full blur-[100px] -z-10 animate-pulse-slow" style="animation-delay: 2s;"></div>

      <div class="max-w-6xl mx-auto">
        <div class="mb-12">
          <h2 class="text-4xl md:text-5xl font-bold text-white mb-2 flex items-center group">
            <span class="text-cyan-400 font-mono text-lg mr-4 opacity-80">02.</span>
            <span class="group-hover:text-cyan-400 transition-colors duration-300">About Me</span>
            <div class="hidden md:block h-[1px] flex-1 max-w-xs bg-slate-700 ml-8"></div>
          </h2>
          <p class="text-slate-300 font-mono text-ls uppercase tracking-[0.2em] ml-12">ข้อมูลส่วนตัว</p>
        </div>

        <div class="grid md:grid-cols-12 gap-12 items-start">
          <AboutProfile />
          <AboutDetails />
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import AboutDetails from '@/components/AboutDetails.vue'
import AboutProfile from '@/components/AboutProfile.vue'
</script>

<style scoped>
@keyframes pulse-slow {
  0%, 100% { opacity: 0.2; transform: scale(1); }
  50% { opacity: 0.4; transform: scale(1.1); }
}

.animate-pulse-slow { animation: pulse-slow 10s ease-in-out infinite; }

.container {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
</style>
