<template>
  <section
    id="skills"
    class="min-h-screen bg-[#171616] py-28 relative overflow-hidden"
  >
    <div
      class="absolute top-0 right-0 w-96 h-96 bg-cyan-500/5 rounded-full blur-[120px] -z-0"
    ></div>

    <div class="container mx-auto px-6 relative z-10">
      <div class="max-w-6xl mx-auto mb-20">
        <h2
          class="text-4xl md:text-5xl font-bold text-white mb-2 flex items-center group"
        >
          <span class="text-cyan-400 font-mono text-xl mr-4 opacity-80"
            >04.</span
          >
          <span
            class="group-hover:text-cyan-400 transition-colors duration-300 uppercase"
            >Skills & Tech Stack</span
          >
          <div
            class="hidden md:block h-[1px] flex-1 max-w-xs bg-slate-700 ml-8"
          ></div>
        </h2>
        <p
          class="text-slate-300 font-mono text-sm uppercase tracking-[0.2em] ml-12"
        >
          ทักษะและเครื่องมือที่ใช้ในการพัฒนาแบ่งตามหมวดหมู่
        </p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 max-w-6xl mx-auto">
        <div class="lg:col-span-8 space-y-12">
          <div class="space-y-6">
            <h3 class="text-cyan-400 font-mono text-lg flex items-center gap-3">
              <span class="text-slate-500 font-sans">#</span> Programming
              Languages
            </h3>
            <div class="grid grid-cols-3 sm:grid-cols-6 gap-4">
              <div
                v-for="skill in languages"
                :key="skill.name"
                class="flex flex-col items-center justify-between p-3 bg-slate-800/25 border border-slate-700/50 rounded-xl hover:border-cyan-400/50 hover:bg-slate-800/40 hover:-translate-y-1 transition-all duration-300 group"
              >
                <img
                  :src="skill.icon"
                  :alt="skill.name"
                  @error="(e) => (e.target.style.display = 'none')"
                  class="w-10 h-10 mb-2 group-hover:scale-105 transition-transform duration-300 object-contain"
                />
                <span
                  class="text-slate-300 group-hover:text-white text-[10px] font-medium uppercase tracking-tighter text-center leading-tight"
                  >{{ skill.name }}</span
                >
              </div>
            </div>
          </div>

          <div class="space-y-6">
            <h3 class="text-cyan-400 font-mono text-lg flex items-center gap-3">
              <span class="text-slate-500 font-sans">#</span> Frameworks &
              Runtimes
            </h3>
            <div class="grid grid-cols-3 sm:grid-cols-6 gap-4">
              <div
                v-for="skill in frameworks"
                :key="skill.name"
                class="flex flex-col items-center justify-between p-3 bg-slate-800/25 border border-slate-700/50 rounded-xl hover:border-cyan-400/50 hover:bg-slate-800/40 hover:-translate-y-1 transition-all duration-300 group"
              >
                <img
                  :src="skill.icon"
                  :alt="skill.name"
                  @error="(e) => (e.target.style.display = 'none')"
                  class="w-10 h-10 mb-2 group-hover:scale-105 transition-transform duration-300 object-contain"
                />
                <span
                  class="text-slate-300 group-hover:text-white text-[10px] font-medium uppercase tracking-tighter text-center leading-tight"
                  >{{ skill.name }}</span
                >
              </div>
            </div>
          </div>

          <div class="space-y-6">
            <h3 class="text-cyan-400 font-mono text-lg flex items-center gap-3">
              <span class="text-slate-500 font-sans">#</span> Libraries, APIs &
              Real-time
            </h3>
            <div class="grid grid-cols-3 sm:grid-cols-5 gap-4">
              <div
                v-for="skill in librariesAndApis"
                :key="skill.name"
                class="flex flex-col items-center justify-between p-3 bg-slate-800/25 border border-slate-700/50 rounded-xl hover:border-cyan-400/50 hover:bg-slate-800/40 hover:-translate-y-1 transition-all duration-300 group"
              >
                <img
                  :src="skill.icon"
                  :alt="skill.name"
                  @error="(e) => (e.target.style.display = 'none')"
                  class="w-10 h-10 mb-2 group-hover:scale-105 transition-transform duration-300 object-contain"
                />
                <span
                  class="text-slate-300 group-hover:text-white text-[10px] font-medium uppercase tracking-tighter text-center leading-tight"
                  >{{ skill.name }}</span
                >
              </div>
            </div>
          </div>

          <div class="space-y-6">
            <h3 class="text-cyan-400 font-mono text-lg flex items-center gap-3">
              <span class="text-slate-500 font-sans">#</span> Databases & DB
              Tools
            </h3>
            <div class="grid grid-cols-3 sm:grid-cols-6 gap-4">
              <div
                v-for="skill in databases"
                :key="skill.name"
                class="flex flex-col items-center justify-between p-3 bg-slate-800/25 border border-slate-700/50 rounded-xl hover:border-cyan-400/50 hover:bg-slate-800/40 hover:-translate-y-1 transition-all duration-300 group"
              >
                <img
                  :src="skill.icon"
                  :alt="skill.name"
                  @error="(e) => (e.target.style.display = 'none')"
                  class="w-10 h-10 mb-2 group-hover:scale-105 transition-transform duration-300 object-contain"
                />
                <span
                  class="text-slate-300 group-hover:text-white text-[10px] font-medium uppercase tracking-tighter text-center leading-tight"
                  >{{ skill.name }}</span
                >
              </div>
            </div>
          </div>

          <div class="space-y-6">
            <h3 class="text-cyan-400 font-mono text-lg flex items-center gap-3">
              <span class="text-slate-500 font-sans">#</span> DevOps, Cloud,
              Tools & Design
            </h3>
            <div class="grid grid-cols-3 sm:grid-cols-5 gap-4">
              <div
                v-for="skill in devOpsAndTools"
                :key="skill.name"
                class="flex flex-col items-center justify-between p-3 bg-slate-800/25 border border-slate-700/50 rounded-xl hover:border-cyan-400/50 hover:bg-slate-800/40 hover:-translate-y-1 transition-all duration-300 group"
              >
                <img
                  :src="skill.icon"
                  :alt="skill.name"
                  @error="(e) => (e.target.style.display = 'none')"
                  class="w-10 h-10 mb-2 group-hover:scale-105 transition-transform duration-300 object-contain"
                />
                <span
                  class="text-slate-300 group-hover:text-white text-[10px] font-medium uppercase tracking-tighter text-center leading-tight"
                  >{{ skill.name }}</span
                >
              </div>
            </div>
          </div>

          <div class="space-y-6">
            <h3 class="text-cyan-400 font-mono text-lg flex items-center gap-3">
              <span class="text-slate-500 font-sans">#</span> Data Analysis &
              Networking
            </h3>
            <div class="grid grid-cols-3 sm:grid-cols-5 gap-4">
              <div
                v-for="skill in dataAndNetworking"
                :key="skill.name"
                class="flex flex-col items-center justify-between p-3 bg-slate-800/25 border border-slate-700/50 rounded-xl hover:border-cyan-400/50 hover:bg-slate-800/40 hover:-translate-y-1 transition-all duration-300 group"
              >
                <img
                  :src="skill.icon"
                  :alt="skill.name"
                  @error="(e) => (e.target.style.display = 'none')"
                  class="w-10 h-10 mb-2 group-hover:scale-105 transition-transform duration-300 object-contain"
                />
                <span
                  class="text-slate-300 group-hover:text-white text-[10px] font-medium uppercase tracking-tighter text-center leading-tight"
                  >{{ skill.name }}</span
                >
              </div>
            </div>
          </div>
        </div>

        <div class="lg:col-span-4 space-y-12">
          <div class="space-y-6">
            <h3 class="text-cyan-400 font-mono text-xl flex items-center gap-3">
              <span class="text-slate-500 font-sans">#</span> Core Competencies
            </h3>
            <div class="flex flex-col gap-3">
              <div
                v-for="item in coreCompetencies"
                :key="item"
                class="flex items-center gap-3 p-3 bg-slate-800/10 border-l-2 border-slate-700 hover:border-cyan-400 hover:bg-slate-800/30 transition-all text-slate-400 text-sm group"
              >
                <span
                  class="text-cyan-400 group-hover:translate-x-1 transition-transform"
                  >▹</span
                >
                {{ item }}
              </div>
            </div>
          </div>

          <div class="space-y-6">
            <h3 class="text-cyan-400 font-mono text-xl flex items-center gap-3">
              <span class="text-slate-500 font-sans">#</span> Language Skill
            </h3>
            <div class="flex flex-col gap-3">
              <div
                v-for="lang in languageSkills"
                :key="lang"
                class="flex items-center gap-3 p-3 bg-slate-800/10 border-l-2 border-slate-700 hover:border-cyan-400 hover:bg-slate-800/30 transition-all text-slate-400 text-sm group"
              >
                <span
                  class="text-cyan-400 group-hover:translate-x-1 transition-transform"
                  >▹</span
                >
                {{ lang }}
              </div>
            </div>
          </div>

          <div class="space-y-6">
            <h3 class="text-cyan-400 font-mono text-xl flex items-center gap-3">
              <span class="text-slate-500 font-sans">#</span> Soft Skills
            </h3>
            <div class="flex flex-col gap-3">
              <div
                v-for="soft in softSkills"
                :key="soft"
                class="flex items-center gap-3 p-3 bg-slate-800/10 border-l-2 border-slate-700 hover:border-cyan-400 hover:bg-slate-800/30 transition-all text-slate-400 text-sm group"
              >
                <span
                  class="text-cyan-400 group-hover:translate-x-1 transition-transform"
                  >▹</span
                >
                {{ soft }}
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const languages = [
  {
    name: "HTML",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg",
  },
  {
    name: "CSS",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg",
  },
  {
    name: "JavaScript",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg",
  },
  {
    name: "TypeScript",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg",
  },
  {
    name: "Python",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg",
  },
  {
    name: "PHP",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/php/php-original.svg",
  },
];

const frameworks = [
  {
    name: "Node.js",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg",
  },
  {
    name: "Vue.js",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vuejs/vuejs-original.svg",
  },
  {
    name: "Laravel",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/laravel/laravel-original.svg",
  },
  {
    name: "Django",
    icon: "https://api.iconify.design/simple-icons/django.svg?color=%2344B78B",
  },
  {
    name: "FastAPI",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg",
  },
  {
    name: "Flask",
    icon: "https://api.iconify.design/simple-icons/flask.svg?color=%23FFFFFF",
  },
];

const librariesAndApis = [
  {
    name: "Bootstrap",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bootstrap/bootstrap-original.svg",
  },
  {
    name: "Axios",
    icon: "https://api.iconify.design/simple-icons/axios.svg?color=%235A29E4",
  },
  {
    name: "Prisma ORM",
    icon: "https://api.iconify.design/simple-icons/prisma.svg?color=%235A67D8",
  },
  {
    name: "Ant Design Vue",
    icon: "https://gw.alipayobjects.com/zos/rmsportal/KDpgvguMpGfqaHPjicRK.svg",
  },
  {
    name: "ApexCharts",
    icon: "https://apexcharts.com/media/apexcharts-logo.png",
  },
  {
    name: "OpenCV",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/opencv/opencv-original.svg",
  },
  {
    name: "Socket.IO",
    icon: "https://api.iconify.design/simple-icons/socketdotio.svg?color=%23FFFFFF",
  },
  {
    name: "WebSockets",
    icon: "https://api.iconify.design/mdi/lan-connect.svg?color=%2338BDF8",
  },
  {
    name: "RESTful APIs",
    icon: "https://api.iconify.design/simple-icons/openapiinitiative.svg?color=%236BA539",
  },
];

const databases = [
  {
    name: "MySQL",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg",
  },
  {
    name: "MariaDB",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mariadb/mariadb-original.svg",
  },
  {
    name: "MSSQL",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/microsoftsqlserver/microsoftsqlserver-plain.svg",
  },
  {
    name: "MongoDB",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mongodb/mongodb-original.svg",
  },
  {
    name: "Redis",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redis/redis-original.svg",
  },
  {
    name: "PostgreSQL",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg",
  },
  {
    name: "DBeaver",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/dbeaver/dbeaver-original.svg",
  },
];

const devOpsAndTools = [
  {
    name: "Docker",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg",
  },
  {
    name: "Azure",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/azure/azure-original.svg",
  },
  {
    name: "GitLab",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/gitlab/gitlab-original.svg",
  },
  {
    name: "Postman",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postman/postman-original.svg",
  },
  {
    name: "Bruno",
    icon: "https://api.iconify.design/simple-icons/bruno.svg?color=%23EBBF2D",
  },
  {
    name: "XAMPP",
    icon: "https://api.iconify.design/simple-icons/xampp.svg?color=%23FB7A24",
  },
  {
    name: "Figma",
    icon: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/figma/figma-original.svg",
  },
  {
    name: "Balsamiq",
    icon: "https://balsamiq.com/assets/logo.svg",
  },
];

const dataAndNetworking = [
  {
    name: "Power BI",
    icon: "https://api.iconify.design/simple-icons/powerbi.svg?color=%23F2C811",
  },
  {
    name: "Looker Studio",
    icon: "https://api.iconify.design/simple-icons/looker.svg?color=%234285F4",
  },
  {
    name: "Orange Data Mining",
    icon: "https://upload.wikimedia.org/wikipedia/commons/3/35/Orange_rgb_logotype_basic_vertical.png",
  },
  {
    name: "Excel",
    icon: "https://api.iconify.design/simple-icons/microsoftexcel.svg?color=%23217346",
  },
  {
    name: "Cisco",
    icon: "https://api.iconify.design/simple-icons/cisco.svg?color=%231BA0D7",
  },
];

const coreCompetencies = [
  "Full-Stack Web & API Architecture",
  "Real-Time & Operational Data Workflows",
  "Database Modeling & Query Tuning",
  "Automation & Process Integration",
];

const languageSkills = [
  "Thai: Native",
  "Passed university's English test: Tell Me More Exam",
];

const softSkills = [
  "Teamwork",
  "Adaptability & Fast Learning",
  "Communication & Interpersonal Skills",
  "Time Management",
  "Problem Solving",
];
</script>

<style scoped>
.transition-all {
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
}
</style>
