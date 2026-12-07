<template>
  <section id="contact" class="flex flex-col items-center justify-center bg-[#171616] py-20 md:py-24 overflow-hidden border-t border-white/[0.06]">
    <div class="container mx-auto px-4 sm:px-6 text-center max-w-6xl">

      <!-- Header -->
      <div class="max-w-3xl mx-auto mb-12 md:mb-14">
        <h2 class="text-3xl sm:text-4xl md:text-5xl font-bold text-white mb-2 flex items-center justify-center gap-3 md:gap-4">
          <span class="text-cyan-400 font-mono text-base md:text-lg">06.</span>
          <span>Contact</span>
        </h2>
        <p class="text-slate-400 text-base sm:text-lg">ช่องทางการติดต่อ</p>
      </div>

      <!-- Contact Cards -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 max-w-6xl mx-auto mb-14">

        <!-- Email Card -->
        <div class="group bg-[#1c1b1e]/90 border border-slate-700/60 rounded-2xl p-6 flex flex-col justify-between hover:border-cyan-400/50 hover:-translate-y-1 transition-all duration-300">
          <div>
            <div class="w-14 h-14 mx-auto mb-4 bg-gradient-to-br from-cyan-400 to-sky-500 rounded-xl flex items-center justify-center text-[#171616] shadow-md group-hover:scale-105 transition-transform duration-300">
              <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
              </svg>
            </div>
            <h3 class="text-xl font-bold text-white mb-2">Email</h3>
            <p class="text-slate-300 mb-6 break-all text-xs sm:text-sm font-mono">
              thanatchaya987@gmail.com
            </p>
          </div>
          <a
            href="mailto:thanatchaya987@gmail.com"
            rel="noopener noreferrer"
            class="inline-flex items-center justify-center w-full px-5 py-2.5 rounded-xl bg-gradient-to-r from-cyan-400 to-sky-500 text-[#171616] font-semibold text-sm hover:brightness-110 transition-all duration-200"
          >
            ส่ง Email
          </a>
        </div>

        <!-- Phone Card -->
        <div class="group bg-[#1c1b1e]/90 border border-slate-700/60 rounded-2xl p-6 flex flex-col justify-between hover:border-emerald-400/50 hover:-translate-y-1 transition-all duration-300">
          <div>
            <div class="w-14 h-14 mx-auto mb-4 bg-gradient-to-br from-emerald-400 to-green-500 rounded-xl flex items-center justify-center text-[#171616] shadow-md group-hover:scale-105 transition-transform duration-300">
              <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
              </svg>
            </div>
            <h3 class="text-xl font-bold text-white mb-2">Phone</h3>
            <p class="text-slate-300 mb-6 text-sm sm:text-base font-mono">
              094-8042979
            </p>
          </div>
          <a
            href="tel:+66948042979"
            class="inline-flex items-center justify-center w-full px-5 py-2.5 rounded-xl bg-gradient-to-r from-emerald-400 to-green-500 text-[#171616] font-semibold text-sm hover:brightness-110 transition-all duration-200"
          >
            โทรเลย
          </a>
        </div>

        <!-- LINE Card -->
        <div class="group bg-[#1c1b1e]/90 border border-slate-700/60 rounded-2xl p-6 flex flex-col justify-between hover:border-green-400/50 hover:-translate-y-1 transition-all duration-300">
          <div>
            <div class="w-14 h-14 mx-auto mb-4 bg-gradient-to-br from-green-400 to-emerald-600 rounded-xl flex items-center justify-center text-white shadow-md group-hover:scale-105 transition-transform duration-300">
              <svg class="w-7 h-7" viewBox="0 0 24 24" fill="currentColor">
                <path d="M19.365 9.863c.349 0 .63.285.63.631 0 .345-.281.63-.63.63H17.61v1.125h1.755c.349 0 .63.283.63.63 0 .344-.281.629-.63.629h-2.386c-.345 0-.627-.285-.627-.629V8.108c0-.345.282-.63.63-.63h2.386c.346 0 .627.285.627.63 0 .349-.281.63-.63.63H17.61v1.125h1.755zm-3.855 3.016c0 .27-.174.51-.432.596-.064.021-.133.031-.199.031-.211 0-.391-.09-.51-.25l-2.443-3.317v2.94c0 .344-.279.629-.631.629-.346 0-.626-.285-.626-.629V8.108c0-.27.173-.51.43-.595.06-.023.136-.033.194-.033.195 0 .375.104.495.254l2.462 3.33V8.108c0-.345.282-.63.63-.63.345 0 .63.285.63.63v4.771zm-5.741 0c0 .344-.282.629-.631.629-.345 0-.627-.285-.627-.629V8.108c0-.345.282-.63.63-.63.346 0 .628.285.628.63v4.771zm-2.466.629H4.917c-.345 0-.63-.285-.63-.629V8.108c0-.345.285-.63.63-.63.348 0 .63.285.63.63v4.141h1.756c.348 0 .629.283.629.63 0 .344-.282.629-.629.629M24 10.314C24 4.943 18.615.572 12 .572S0 4.943 0 10.314c0 4.811 4.27 8.842 10.035 9.608.391.082.923.258 1.058.59.12.301.079.766.038 1.08l-.164 1.02c-.045.301-.24 1.186 1.049.645 1.291-.539 6.916-4.078 9.436-6.975C23.176 14.393 24 12.458 24 10.314" />
              </svg>
            </div>
            <h3 class="text-xl font-bold text-white mb-2">LINE</h3>
            <p class="text-slate-300 mb-4 text-sm sm:text-base font-mono">
              ID: tnyb5
            </p>
          </div>
          <div class="space-y-2.5">
            <a
              href="https://line.me/ti/p/~tnyb5"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center justify-center w-full px-5 py-2.5 rounded-xl bg-gradient-to-r from-green-400 to-emerald-600 text-[#171616] font-semibold text-sm hover:brightness-110 transition-all duration-200"
            >
              เพิ่มเพื่อน LINE
            </a>
            <div v-if="false" class="mt-3 p-3 bg-white rounded-xl">
              <img :src="lineQrImg" alt="LINE QR Code" class="w-28 h-28 mx-auto object-contain" />
              <p class="text-slate-600 text-xs mt-1.5">สแกน QR Code</p>
            </div>
          </div>
        </div>

        <!-- LinkedIn Card -->
        <div class="group bg-[#1c1b1e]/90 border border-slate-700/60 rounded-2xl p-6 flex flex-col justify-between hover:border-sky-400/50 hover:-translate-y-1 transition-all duration-300">
          <div>
            <div class="w-14 h-14 mx-auto mb-4 bg-gradient-to-br from-sky-400 to-blue-600 rounded-xl flex items-center justify-center text-white shadow-md group-hover:scale-105 transition-transform duration-300">
              <svg class="w-7 h-7" viewBox="0 0 24 24" fill="currentColor">
                <path d="M19 3A2 2 0 0 1 21 5V19A2 2 0 0 1 19 21H5A2 2 0 0 1 3 19V5A2 2 0 0 1 5 3H19M18.5 18.5V13.2A3.26 3.26 0 0 0 15.24 9.94C14.39 9.94 13.4 10.46 12.92 11.24V10.13H10.13V18.5H12.92V13.57C12.92 12.8 13.54 12.17 14.31 12.17A1.4 1.4 0 0 1 15.71 13.57V18.5H18.5M6.88 8.56A1.68 1.68 0 0 0 8.56 6.88C8.56 5.95 7.81 5.19 6.88 5.19A1.69 1.69 0 0 0 5.19 6.88C5.19 7.81 5.95 8.56 6.88 8.56M8.27 18.5V10.13H5.5V18.5H8.27Z" />
              </svg>
            </div>
            <h3 class="text-xl font-bold text-white mb-2">LinkedIn</h3>
            <p class="text-slate-300 mb-6 text-xs sm:text-sm font-mono break-all">
              thanatchaya-bilainga
            </p>
          </div>
          <a
            href="https://www.linkedin.com/in/thanatchaya-bilainga-950b73215/?contentTrackingId=rr2raa6BSOCL4wOHF6r9gg%3D%3D&viewName=premium-nav-upsell-text&upsellOrderOrigin=Tracking%3Av1%3Apremium_nav_upsell_text%3ANav%3AIn-Product"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex items-center justify-center w-full px-5 py-2.5 rounded-xl bg-gradient-to-r from-sky-400 to-blue-600 text-white font-semibold text-sm hover:brightness-110 transition-all duration-200"
          >
            ดู LinkedIn
          </a>
        </div>

      </div>

      <!-- Thank You Message -->
      <div class="mt-10 max-w-3xl mx-auto px-4 space-y-2.5">
        <p class="text-slate-300 text-base sm:text-lg font-medium">
          ขอบคุณสำหรับเวลาและการพิจารณาโปรไฟล์
        </p>
        <p class="text-slate-400 text-sm sm:text-base leading-relaxed">
          พร้อมเปิดรับโอกาสในการร่วมงานกับทีมที่มุ่งเน้นคุณภาพของระบบและการพัฒนาอย่างไม่หยุดยั้ง
        </p>
        <p class="text-slate-400 text-sm sm:text-base leading-relaxed">
          หวังเป็นอย่างยิ่งว่าจะได้นำศักยภาพที่มีมาเป็นส่วนหนึ่งในการขับเคลื่อน และเติบโตไปพร้อมกับองค์กรในอนาคต
        </p>
      </div>
      
    </div>
  </section>
</template>

<script setup lang="ts">

</script>