<template>
  <section
    id="home"
    ref="sectionRef"
    class="relative min-h-screen flex items-center justify-center overflow-hidden bg-[#0e1015] text-white"
  >
    <!-- Three.js 3D Particle Flow & Wave Canvas -->
    <canvas
      ref="canvasRef"
      class="absolute inset-0 w-full h-full pointer-events-none"
    />

    <!-- Soft Atmospheric Lighting -->
    <div
      class="absolute inset-0 pointer-events-none bg-[radial-gradient(ellipse_70%_55%_at_50%_45%,rgba(34,211,238,0.08),transparent_72%)]"
    />
    <div
      class="absolute -top-36 left-1/4 w-[30rem] h-[30rem] rounded-full bg-cyan-500/[0.06] blur-[140px] pointer-events-none"
    />
    <div
      class="absolute -bottom-36 right-1/4 w-[32rem] h-[32rem] rounded-full bg-indigo-500/[0.07] blur-[150px] pointer-events-none"
    />

    <!-- Subtle Grid Overlay -->
    <div
      class="absolute inset-0 pointer-events-none
             bg-[linear-gradient(to_right,#ffffff06_1px,transparent_1px),
                 linear-gradient(to_bottom,#ffffff06_1px,transparent_1px)]
             bg-[size:4rem_4rem]
             [mask-image:radial-gradient(ellipse_78%_60%_at_50%_50%,#000_55%,transparent_105%)]"
    />

    <!-- Center Vignette for High Readability -->
    <div
      class="absolute inset-0 pointer-events-none bg-[radial-gradient(circle_at_center,transparent_26%,#0e1015_92%)]"
    />

    <!-- Main Content -->
    <div class="relative z-10 container mx-auto px-6 py-20">
      <div class="max-w-5xl mx-auto text-center">

        <!-- Role Tag -->
        <p
          class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full border border-cyan-400/25 bg-cyan-400/[0.07] text-cyan-300 font-mono text-xs sm:text-sm tracking-[0.18em] uppercase mb-6 opacity-0 animate-fade-in"
          style="animation-delay: 0.1s; animation-fill-mode: forwards;"
        >
          <span class="h-1.5 w-1.5 rounded-full bg-cyan-400" />
          {{ roleDisplay }}
        </p>

        <!-- Clean Primary Name -->
        <h1
          class="text-5xl sm:text-7xl md:text-8xl font-extrabold tracking-tight leading-[1.03] select-none opacity-0 animate-fade-in"
          style="animation-delay: 0.22s; animation-fill-mode: forwards;"
        >
          <span class="block bg-gradient-to-b from-white via-white to-slate-300 bg-clip-text text-transparent">
            Thanatchaya
          </span>
          <span class="block mt-1 sm:mt-2 text-3xl sm:text-5xl md:text-6xl font-bold text-slate-300 tracking-wide">
            Bilainga
          </span>
        </h1>

        <!-- Thai Name -->
        <h2
          class="text-xl sm:text-2xl text-slate-300/90 mt-4 font-medium opacity-0 animate-fade-in"
          style="animation-delay: 0.36s; animation-fill-mode: forwards;"
        >
          ธนัชญา บิลายง๊ะ
        </h2>

        <!-- Divider -->
        <div
          class="mx-auto mt-6 h-px w-28 bg-gradient-to-r from-transparent via-cyan-400/80 to-transparent opacity-0 animate-fade-in"
          style="animation-delay: 0.48s; animation-fill-mode: forwards;"
        />

        <!-- CTA Buttons -->
        <div
          class="mt-10 sm:mt-12 flex flex-col sm:flex-row gap-4 justify-center items-center opacity-0 animate-fade-in"
          style="animation-delay: 0.72s; animation-fill-mode: forwards;"
        >
          <a
            href="#work"
            @click.prevent="scrollToSection('work')"
            class="group px-8 py-3.5 rounded-xl bg-gradient-to-r from-cyan-400 to-sky-500 text-[#0e1015] font-semibold text-sm sm:text-base transition-all duration-300 hover:scale-[1.03] hover:shadow-lg hover:shadow-cyan-500/25"
          >
            View Projects
            <span class="inline-block ml-1.5 transition-transform duration-300 group-hover:translate-x-1">→</span>
          </a>

          <a
            href="#contact"
            @click.prevent="scrollToSection('contact')"
            class="px-8 py-3.5 rounded-xl border border-slate-700/80 bg-[#151821]/80 backdrop-blur-sm text-slate-200 font-medium text-sm sm:text-base hover:text-white hover:border-cyan-400/60 hover:bg-[#1c202c] transition-all duration-300"
          >
            Get In Touch
          </a>
        </div>

      </div>
    </div>

    <!-- Scroll Indicator -->
    <button
      type="button"
      @click="scrollToSection('about')"
      aria-label="Scroll to About"
      class="absolute bottom-7 left-1/2 -translate-x-1/2 opacity-75 hover:opacity-100 transition-opacity cursor-pointer"
    >
      <div class="w-6 h-10 border border-slate-600/80 rounded-full flex justify-center pt-2">
        <div class="w-1 h-2 bg-cyan-400 rounded-full animate-bounce" />
      </div>
    </button>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue'
import * as THREE from 'three'

const roleDisplay = 'Full Stack Developer'

const sectionRef = ref<HTMLElement | null>(null)
const canvasRef = ref<HTMLCanvasElement | null>(null)

let renderer: THREE.WebGLRenderer | null = null
let scene: THREE.Scene | null = null
let camera: THREE.PerspectiveCamera | null = null
let flowGroup: THREE.Group | null = null
let animId: number | null = null
let isVisible = true
let observer: IntersectionObserver | null = null
let cleanupThree: (() => void) | null = null

const pointer = { x: 0, y: 0, targetX: 0, targetY: 0 }

const createSoftParticleTexture = () => {
  const size = 64
  const c = document.createElement('canvas')
  c.width = size
  c.height = size
  const ctx = c.getContext('2d')
  if (!ctx) return null

  const grad = ctx.createRadialGradient(
    size / 2,
    size / 2,
    0,
    size / 2,
    size / 2,
    size / 2
  )
  grad.addColorStop(0, 'rgba(255, 255, 255, 1)')
  grad.addColorStop(0.35, 'rgba(165, 243, 252, 0.85)')
  grad.addColorStop(0.7, 'rgba(56, 189, 248, 0.22)')
  grad.addColorStop(1, 'rgba(56, 189, 248, 0)')

  ctx.fillStyle = grad
  ctx.fillRect(0, 0, size, size)
  return new THREE.CanvasTexture(c)
}

const initThree = () => {
  const canvas = canvasRef.value
  if (!canvas) return

  const width = canvas.clientWidth || window.innerWidth
  const height = canvas.clientHeight || window.innerHeight

  scene = new THREE.Scene()
  camera = new THREE.PerspectiveCamera(50, width / height, 0.1, 100)
  camera.position.set(0, 0.4, 9.5)

  renderer = new THREE.WebGLRenderer({
    canvas,
    antialias: true,
    alpha: true,
  })
  renderer.setSize(width, height, false)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))

  flowGroup = new THREE.Group()
  scene.add(flowGroup)

  const spriteTex = createSoftParticleTexture()

  // 1. Organic 3D particle wave field (zadvorsky-inspired flowing particle stream)
  const cols = 96
  const rows = 54
  const particleCount = cols * rows
  const baseCoords = new Float32Array(particleCount * 2)
  const positions = new Float32Array(particleCount * 3)
  const colors = new Float32Array(particleCount * 3)

  const colorCyan = new THREE.Color(0x22d3ee)
  const colorSky = new THREE.Color(0x38bdf8)
  const colorIndigo = new THREE.Color(0x818cf8)
  const tempColor = new THREE.Color()

  let ptr = 0
  for (let iy = 0; iy < rows; iy++) {
    const v = iy / (rows - 1) - 0.5
    for (let ix = 0; ix < cols; ix++) {
      const u = ix / (cols - 1) - 0.5
      const x = u * 18
      const z = v * 10.5

      baseCoords[ptr * 2] = x
      baseCoords[ptr * 2 + 1] = z

      positions[ptr * 3] = x
      positions[ptr * 3 + 1] = 0
      positions[ptr * 3 + 2] = z

      // Blend from cyan/sky on left-center toward indigo on right
      const mixFactor = Math.min(Math.max(u + 0.5, 0), 1)
      if (mixFactor < 0.6) {
        tempColor.lerpColors(colorCyan, colorSky, mixFactor / 0.6)
      } else {
        tempColor.lerpColors(colorSky, colorIndigo, (mixFactor - 0.6) / 0.4)
      }

      colors[ptr * 3] = tempColor.r
      colors[ptr * 3 + 1] = tempColor.g
      colors[ptr * 3 + 2] = tempColor.b
      ptr++
    }
  }

  const waveGeo = new THREE.BufferGeometry()
  const posAttr = new THREE.BufferAttribute(positions, 3)
  waveGeo.setAttribute('position', posAttr)
  waveGeo.setAttribute('color', new THREE.BufferAttribute(colors, 3))

  const waveMat = new THREE.PointsMaterial({
    size: 0.14,
    map: spriteTex ?? undefined,
    vertexColors: true,
    transparent: true,
    opacity: 0.72,
    depthWrite: false,
    blending: THREE.AdditiveBlending,
  })

  const wavePoints = new THREE.Points(waveGeo, waveMat)
  wavePoints.position.set(0, -0.75, -1.2)
  wavePoints.rotation.x = 0.24
  flowGroup.add(wavePoints)

  // 2. Flowing 3D ribbons / contour curves for depth
  const ribbonCount = 5
  const ribbonGeos: THREE.BufferGeometry[] = []
  const ribbonMats: THREE.LineBasicMaterial[] = []
  const ribbonSegments = 120

  for (let r = 0; r < ribbonCount; r++) {
    const linePts: THREE.Vector3[] = []
    for (let s = 0; s <= ribbonSegments; s++) {
      linePts.push(new THREE.Vector3(0, 0, 0))
    }
    const rGeo = new THREE.BufferGeometry().setFromPoints(linePts)
    const rMat = new THREE.LineBasicMaterial({
      color: r % 2 === 0 ? 0x22d3ee : 0x6366f1,
      transparent: true,
      opacity: 0.14 - r * 0.018,
      blending: THREE.AdditiveBlending,
    })
    const rLine = new THREE.Line(rGeo, rMat)
    flowGroup.add(rLine)
    ribbonGeos.push(rGeo)
    ribbonMats.push(rMat)
  }

  // 3. Floating bokeh / depth motes
  const moteCount = 90
  const motePositions = new Float32Array(moteCount * 3)
  const moteSeeds = new Float32Array(moteCount * 3)

  for (let i = 0; i < moteCount; i++) {
    motePositions[i * 3] = (Math.random() - 0.5) * 16
    motePositions[i * 3 + 1] = (Math.random() - 0.5) * 9
    motePositions[i * 3 + 2] = (Math.random() - 0.5) * 7

    moteSeeds[i * 3] = Math.random() * Math.PI * 2
    moteSeeds[i * 3 + 1] = 0.35 + Math.random() * 0.65
    moteSeeds[i * 3 + 2] = 0.2 + Math.random() * 0.5
  }

  const moteGeo = new THREE.BufferGeometry()
  const moteAttr = new THREE.BufferAttribute(motePositions, 3)
  moteGeo.setAttribute('position', moteAttr)

  const moteMat = new THREE.PointsMaterial({
    size: 0.22,
    map: spriteTex ?? undefined,
    color: 0x67e8f9,
    transparent: true,
    opacity: 0.38,
    depthWrite: false,
    blending: THREE.AdditiveBlending,
  })

  const motePoints = new THREE.Points(moteGeo, moteMat)
  flowGroup.add(motePoints)

  const clock = new THREE.Clock()

  const tick = () => {
    animId = requestAnimationFrame(tick)
    if (!isVisible || !renderer || !scene || !camera || !flowGroup) return

    const t = clock.getElapsedTime()
    pointer.x += (pointer.targetX - pointer.x) * 0.04
    pointer.y += (pointer.targetY - pointer.y) * 0.04

    // Organic multi-wave particle motion
    for (let i = 0; i < particleCount; i++) {
      const bx = baseCoords[i * 2]!
      const bz = baseCoords[i * 2 + 1]!

      const ripple1 = Math.sin(bx * 0.38 + t * 0.9) * Math.cos(bz * 0.42 + t * 0.65) * 0.95
      const ripple2 = Math.sin((bx + bz) * 0.25 - t * 0.55) * 0.45
      const y = ripple1 + ripple2

      const swirlX = bx + Math.sin(bz * 0.3 + t * 0.4) * 0.18
      const swirlZ = bz + Math.cos(bx * 0.3 + t * 0.4) * 0.18

      posAttr.setXYZ(i, swirlX, y, swirlZ)
    }
    posAttr.needsUpdate = true

    // Update flowing 3D contour ribbons
    for (let r = 0; r < ribbonCount; r++) {
      const rGeo = ribbonGeos[r]!
      const rAttr = rGeo.attributes.position as THREE.BufferAttribute
      const zBase = -2.6 + r * 1.15
      const phaseOffset = r * 0.85

      for (let s = 0; s <= ribbonSegments; s++) {
        const ratio = s / ribbonSegments - 0.5
        const x = ratio * 17
        const y =
          -0.55 +
          Math.sin(x * 0.42 + t * 0.8 + phaseOffset) * 0.72 +
          Math.cos(x * 0.22 - t * 0.45 + phaseOffset) * 0.35
        const z = zBase + Math.sin(ratio * Math.PI * 2 + t * 0.5) * 0.35
        rAttr.setXYZ(s, x, y, z)
      }
      rAttr.needsUpdate = true
    }

    // Drift ambient motes
    for (let i = 0; i < moteCount; i++) {
      const phase = moteSeeds[i * 3]!
      const speed = moteSeeds[i * 3 + 1]!
      const amp = moteSeeds[i * 3 + 2]!

      const mx = moteAttr.getX(i) + Math.cos(t * speed + phase) * 0.004 * amp
      const my = moteAttr.getY(i) + Math.sin(t * speed * 0.8 + phase) * 0.004 * amp
      const mz = moteAttr.getZ(i)
      moteAttr.setXYZ(i, mx, my, mz)
    }
    moteAttr.needsUpdate = true

    // Gentle camera / group response to pointer
    flowGroup.rotation.y = pointer.x * 0.16 + Math.sin(t * 0.18) * 0.04
    flowGroup.rotation.x = -pointer.y * 0.09
    flowGroup.position.x = pointer.x * 0.45
    flowGroup.position.y = pointer.y * 0.3

    renderer.render(scene, camera)
  }

  tick()

  cleanupThree = () => {
    waveGeo.dispose()
    waveMat.dispose()
    ribbonGeos.forEach((g) => g.dispose())
    ribbonMats.forEach((m) => m.dispose())
    moteGeo.dispose()
    moteMat.dispose()
    spriteTex?.dispose()
    renderer?.dispose()
  }
}

const onPointerMove = (e: MouseEvent) => {
  pointer.targetX = (e.clientX / window.innerWidth) * 2 - 1
  pointer.targetY = -((e.clientY / window.innerHeight) * 2 - 1)
}

const onResize = () => {
  if (!canvasRef.value || !renderer || !camera) return
  const width = canvasRef.value.clientWidth || window.innerWidth
  const height = canvasRef.value.clientHeight || window.innerHeight
  camera.aspect = width / height
  camera.updateProjectionMatrix()
  renderer.setSize(width, height, false)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
}

const scrollToSection = (id: string) => {
  const el = document.getElementById(id)
  if (!el) return
  const offset = 80
  const top = el.getBoundingClientRect().top + window.pageYOffset - offset
  window.scrollTo({ top, behavior: 'smooth' })
}

onMounted(() => {
  initThree()
  window.addEventListener('mousemove', onPointerMove, { passive: true })
  window.addEventListener('resize', onResize)

  if (sectionRef.value) {
    observer = new IntersectionObserver(
      (entries) => {
        isVisible = entries[0]?.isIntersecting ?? true
      },
      { threshold: 0.05 }
    )
    observer.observe(sectionRef.value)
  }
})

onBeforeUnmount(() => {
  if (animId !== null) cancelAnimationFrame(animId)
  window.removeEventListener('mousemove', onPointerMove)
  window.removeEventListener('resize', onResize)
  observer?.disconnect()
  cleanupThree?.()
})
</script>

<style scoped>
@keyframes fade-in {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in {
  animation: fade-in 0.65s cubic-bezier(0.22, 1, 0.36, 1) forwards;
}
</style>