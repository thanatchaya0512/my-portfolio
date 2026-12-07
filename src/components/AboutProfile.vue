<template>
  <div class="md:col-span-4 space-y-8">
    <div class="relative group max-w-[280px] mx-auto md:mx-0">
      <div class="relative rounded-xl border border-cyan-400/20 p-2 transition-all duration-500 group-hover:-translate-y-2 group-hover:border-cyan-400/50">
        <div class="relative overflow-hidden rounded-lg bg-slate-800 aspect-[4/5]">
          <img :src="myPhoto" alt="Thanatchaya Bilaynga" class="w-full h-full object-cover transition-all duration-700">
          <div class="absolute inset-0 bg-cyan-900/10 group-hover:bg-transparent transition-all duration-500"></div>
        </div>
      </div>
      <div class="absolute inset-0 border-2 border-cyan-400/30 rounded-xl -z-10 translate-y-4 translate-x-4 group-hover:translate-y-2 group-hover:translate-x-2 transition-transform duration-500"></div>

      <div class="absolute -top-3 -right-3 bg-yellow-300 text-slate-900 font-bold px-3 py-1 rounded-md shadow-lg text-xs tracking-tight animate-float">
        เกียรตินิยมอันดับ 2
      </div>
    </div>

    <div class="bg-slate-800/20 border border-slate-700/50 rounded-xl p-5 hover:border-cyan-400/30 transition-all duration-300 group">
      <h4 class="text-slate-200 font-semibold text-sm md:text-base mb-4 flex items-center gap-2">
        <svg class="w-4 h-4 text-cyan-400 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path d="M12 14l9-5-9-5-9 5 9 5z"/><path d="M12 14l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z"/>
        </svg>
        Education
      </h4>
      <div class="border-l-2 border-cyan-400/20 pl-4 py-1 space-y-1">
        <p class="text-xs md:text-sm font-mono text-cyan-400">2564 — 2568</p>
        <p class="text-white text-sm md:text-base font-bold leading-snug">มหาวิทยาลัยสงขลานครินทร์</p>
        <p class="text-slate-400 text-xs md:text-sm leading-relaxed">คณะวิทยาการจัดการ</p>
        <p class="text-slate-400 text-xs md:text-sm leading-relaxed">สาขาระบบสารสนเทศทางธุรกิจ</p>
        <div class="pt-2.5 flex flex-wrap items-center gap-2">
          <span class="text-xs bg-yellow-300/15 text-yellow-200 px-2.5 py-1 rounded border border-yellow-300/30 font-medium">เกียรตินิยมอันดับ 2</span>
          <span class="text-xs bg-cyan-400/10 text-cyan-400 px-2.5 py-1 rounded border border-cyan-400/20 font-mono">GPA 3.56</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import myPhoto from '@/assets/myphoto.png'
</script>

<style scoped>
@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-6px); }
}

.animate-float { animation: float 4s ease-in-out infinite; }
</style>
