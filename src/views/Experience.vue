<template>
  <section id="experience" class="flex items-center justify-center bg-[#171616] py-20 overflow-hidden">
    <div class="container mx-auto px-6 relative z-10">

      <!-- Section Header -->
      <div class="max-w-6xl mx-auto mb-20">
        <h2 class="text-4xl md:text-5xl font-bold text-white mb-2 flex items-center group">
          <span class="text-cyan-400 font-mono text-xl mr-4 opacity-80">03.</span>
          <span class="group-hover:text-cyan-400 transition-colors duration-300">EXPERIENCE</span>
          <div class="hidden md:block h-[1px] flex-1 max-w-xs bg-slate-700 ml-8"></div>
        </h2>
        <p class="text-slate-300 font-mono text-ls uppercase tracking-[0.2em] ml-12">ประสบการณ์การทำงาน</p>
      </div>

      <!-- Timeline -->
      <div class="max-w-5xl mx-auto relative">
        <!-- Vertical Line - ซ่อนบนมือถือ -->
        <div class="hidden md:block absolute left-0 md:left-1/2 md:-translate-x-1/2 top-0 bottom-0 w-[2px] bg-slate-800/50">
          <div
            class="absolute top-0 left-0 w-full bg-gradient-to-b from-cyan-500 to-blue-500 shadow-[0_0_10px_rgba(6,182,212,0.5)] transition-all duration-200"
            :style="{ height: scrollPercent + '%' }">
            <div
              class="absolute bottom-0 left-1/2 -translate-x-1/2 w-3 h-3 bg-white rounded-full border-2 border-cyan-400 shadow-[0_0_15px_#22d3ee]">
            </div>
          </div>
        </div>

        <!-- Timeline Items -->
        <div class="space-y-12 md:space-y-28">

          <!-- Job 1: Caterpillar (Thailand) Ltd. (Current) -->
          <div class="relative grid md:grid-cols-2 gap-6 md:gap-12 items-start">
            <div class="md:text-left">
              <span class="text-cyan-400 font-mono font-medium text-sm md:text-base">เมษายน 2569 — ปัจจุบัน</span>
              <h3 class="text-xl md:text-2xl font-bold text-white mt-2">Full Stack Developer</h3>
              <p class="text-slate-400 text-base md:text-lg">Caterpillar (Thailand) Ltd. (Underground Mining)</p>
            </div>
            <div
              class="bg-slate-800/30 p-6 md:p-8 rounded-2xl border border-white/5 hover:border-cyan-400/30 transition-all group shadow-lg hover:shadow-cyan-500/20">
              <ul class="space-y-3 md:space-y-4 text-slate-300 text-sm md:text-base">
                <li class="flex gap-2 items-start">
                  <span class="text-cyan-400 mt-1">▸</span>
                  <span>ย้ายระบบเดิมจาก MS Access สู่เว็บแพลตฟอร์มสมัยใหม่ พร้อมออกแบบเวิร์กโฟลว์และ UX/UI ใหม่ให้ใช้งานสะดวกขึ้น</span>
                </li>
                <li class="flex gap-2 items-start">
                  <span class="text-cyan-400 mt-1">▸</span>
                  <span>ออกแบบสถาปัตยกรรมระบบแบบครบวงจรทั้ง Frontend, Backend, ฐานข้อมูล และ CI/CD (GitLab/Docker) เพื่อการดูแลรักษาระยะยาว พร้อมกำหนดมาตรฐานโค้ดและเลือก Tech Stack ที่เหมาะสม</span>
                </li>
                <li class="flex gap-2 items-start">
                  <span class="text-cyan-400 mt-1">▸</span>
                  <span>ปรับปรุงโครงสร้างฐานข้อมูลเพื่อประสิทธิภาพที่ดีขึ้น และพัฒนาระบบยืนยันตัวตนด้วย JWT ร่วมกับ HttpOnly cookies</span>
                </li>
                <li class="flex gap-2 items-start">
                  <span class="text-cyan-400 mt-1">▸</span>
                  <span>ปรับขั้นตอนการทำงานหน้างานให้กระชับขึ้น และสร้าง Data Visualization ที่ช่วยให้ติดตามข้อมูลรายวันได้ง่ายขึ้น</span>
                </li>
              </ul>
              <div class="mt-6 md:mt-8 flex flex-wrap gap-2">
                <span
                  v-for="t in ['TypeScript', 'Vue.js', 'Node.js', 'SQL', 'JWT', 'Docker', 'GitLab', 'CI/CD']"
                  :key="t"
                  class="px-2.5 py-1 bg-cyan-400/10 text-cyan-400 text-xs rounded font-mono border border-cyan-400/20">{{
                  t }}</span>
              </div>
            </div>
          </div>

          <!-- Job 2: Premier System Engineering Co., Ltd. -->
          <div class="relative flex flex-col md:flex-row md:items-start gap-6 md:gap-12">
            <div class="md:w-1/2 md:text-left">
              <span class="text-cyan-400 font-mono font-medium text-sm md:text-base">พฤษภาคม 2568 — เมษายน 2569</span>
              <h3 class="text-xl md:text-2xl font-bold text-white mt-2">Automation Engineer (Programmer)</h3>
              <p class="text-slate-400 text-base md:text-lg">บริษัท พรีเมียร์ซิสเต็มเอ็นจิเนียริ่ง จำกัด</p>
            </div>

            <div
              class="md:w-1/2 bg-slate-800/30 p-6 md:p-8 rounded-2xl border border-white/5 shadow-lg hover:shadow-cyan-500/20 transition-all hover:border-cyan-400/30">
              <ul class="space-y-3 md:space-y-4 text-slate-300 text-sm md:text-base">
                <li class="flex gap-2 items-start">
                  <span class="text-cyan-400 mt-1">▸</span>
                  <span>พัฒนาเว็บแดชบอร์ดแบบเรียลไทม์ที่รับข้อมูลเครื่องจักรผ่าน API และจัดการ Data Pipeline หลังบ้านให้ส่งข้อมูลสู่หน้าเว็บและขยายต่อในทีมได้สะดวก</span>
                </li>
                <li class="flex gap-2 items-start">
                  <span class="text-cyan-400 mt-1">▸</span>
                  <span>พัฒนาระบบแจ้งเตือนสถานะเครื่องจักรอัตโนมัติที่ปลอดภัยด้วย JWT/Token authentication พร้อมใช้งาน SQL, Docker และ Git ในการ Deploy</span>
                </li>
                <li class="flex gap-2 items-start">
                  <span class="text-cyan-400 mt-1">▸</span>
                  <span>พัฒนาระบบตรวจจับการเคลื่อนไหวของผลิตภัณฑ์ด้วย Python</span>
                </li>
              </ul>

              <div class="mt-6 md:mt-8 flex flex-wrap gap-2">
                <span
                  v-for="t in ['TypeScript', 'JavaScript', 'Python', 'HTML', 'CSS', 'Bootstrap', 'Vue.js', 'Node.js', 'SQL', 'Docker', 'Socket.IO', 'REST API', 'FastAPI', 'OpenCV', 'GitLab']"
                  :key="t"
                  class="px-2.5 py-1 bg-cyan-400/10 text-cyan-400 text-xs rounded font-mono border border-cyan-400/20">{{
                  t }}</span>
              </div>
            </div>
          </div>

          <!-- Job 3: Hatyai University (Intern) -->
          <div class="relative grid md:grid-cols-2 gap-6 md:gap-12 items-start">
            <div class="md:text-left">
              <span class="text-cyan-400 font-mono font-medium text-sm md:text-base">พฤศจิกายน 2567 — มีนาคม 2568</span>
              <h3 class="text-xl md:text-2xl font-bold text-white mt-2">Programmer (นักศึกษาฝึกงาน)</h3>
              <p class="text-slate-400 text-base md:text-lg">มหาวิทยาลัยหาดใหญ่</p>
            </div>
            <div
              class="bg-slate-800/30 p-6 md:p-8 rounded-2xl border border-white/5 shadow-lg hover:shadow-cyan-500/20 transition-all hover:border-cyan-400/30">
              <ul class="space-y-3 text-slate-300 text-sm md:text-base">
                <li class="flex gap-2 items-start">
                  <span class="text-cyan-400 mt-1">▸</span>
                  <span>ออกแบบเว็บไซต์ลงทะเบียนและฐานข้อมูลที่ปรับปรุง UX พร้อมระบบ Login/Session และ Facebook Login ผ่าน OAuth</span>
                </li>
                <li class="flex gap-2 items-start">
                  <span class="text-cyan-400 mt-1">▸</span>
                  <span>วิเคราะห์ข้อมูลด้วย Excel และสร้างแดชบอร์ด Looker Studio สำหรับรายงานผล ช่วยให้กระบวนการจัดการข้อมูลมีประสิทธิภาพมากขึ้น</span>
                </li>
              </ul>

              <div class="mt-6 md:mt-8 flex flex-wrap gap-2">
                <span v-for="t in ['PHP', 'SQL', 'XAMPP', 'HTML', 'CSS', 'OAuth', 'Looker Studio', 'Excel']" :key="t"
                  class="px-2.5 py-1 bg-cyan-400/10 text-cyan-400 text-xs rounded font-mono border border-cyan-400/20">{{
                  t }}</span>
              </div>
            </div>
          </div>

          <!-- Job 4: Express Data Company Limited (Intern) -->
          <div class="relative flex flex-col md:flex-row md:items-start gap-6 md:gap-12">
            <div class="md:w-1/2 md:text-left">
              <span class="text-cyan-400 font-mono font-medium text-sm md:text-base">1 เมษายน 2567 — 31 พฤษภาคม 2567</span>
              <h3 class="text-xl md:text-2xl font-bold text-white mt-2">Technical Support (นักศึกษาฝึกงาน)</h3>
              <p class="text-slate-400 text-base md:text-lg">บริษัท เอ็กซ์เพรส ดาต้า จำกัด</p>
            </div>
            <div
              class="md:w-1/2 bg-slate-800/30 p-6 md:p-8 rounded-2xl border border-white/5 hover:border-cyan-400/30 transition-all shadow-lg hover:shadow-cyan-500/20">
              <ul class="space-y-3 md:space-y-4 text-slate-300 text-sm md:text-base">
                <li class="flex gap-2 items-start">
                  <span class="text-cyan-400 mt-1">▸</span>
                  <span>ตั้งค่าระบบเครือข่ายคอมพิวเตอร์ รวมถึงการคำนวณ IP Address และการคอนฟิกเราท์เตอร์และสวิตช์ของ Cisco</span>
                </li>
                <li class="flex gap-2 items-start">
                  <span class="text-cyan-400 mt-1">▸</span>
                  <span>ดูแล Log ระบบกล้องวงจรปิด พร้อมให้บริการซัพพอร์ตหลังการขายและบำรุงรักษาเชิงป้องกัน (PM) ทั้งระยะไกลและหน้างานจริง</span>
                </li>
              </ul>
              <div class="mt-6 md:mt-8 flex flex-wrap gap-2">
                <span
                  class="px-2.5 py-1 bg-cyan-400/10 text-cyan-400 text-xs rounded font-mono border border-cyan-400/20 uppercase">Cisco</span>
                <span
                  class="px-2.5 py-1 bg-cyan-400/10 text-cyan-400 text-xs rounded font-mono border border-cyan-400/20 uppercase">Networking</span>
                <span
                  class="px-2.5 py-1 bg-cyan-400/10 text-cyan-400 text-xs rounded font-mono border border-cyan-400/20 uppercase">PM Services</span>
              </div>
            </div>
          </div>

        </div>
      </div>

    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const scrollPercent = ref(0)

const handleScroll = () => {
  const section = document.getElementById('experience')
  if (!section) return

  const rect = section.getBoundingClientRect()
  const windowHeight = window.innerHeight
  const sectionHeight = section.offsetHeight

  const start = rect.top - windowHeight / 2
  const current = -start
  const rawPercent = (current / sectionHeight) * 100
  scrollPercent.value = Math.min(Math.max(rawPercent, 0), 100)
}

onMounted(() => window.addEventListener('scroll', handleScroll, { passive: true }))
onUnmounted(() => window.removeEventListener('scroll', handleScroll))
</script>