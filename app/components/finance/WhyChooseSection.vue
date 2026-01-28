<script setup lang="ts">
const slides = [
  {
    title: 'Discover business Opportunities',
    description: 'We use as filler text for layouts, non-readability is of great importance but because those who do not know how to pursue pleasure rationally encounter consequences that are extremely painful nor again is there anyone.',
    bullets: ['Profile Consultation', 'Asset management', 'No-risk business idea'],
  },
  {
    title: 'Manage team increase productivity',
    description: 'We use as filler text for layouts, non-readability is of great importance but because those who do not know how to pursue pleasure rationally encounter consequences that are extremely painful nor again is there anyone.',
    bullets: ['99% Survey Report', 'Trusted by teams', 'Self-Service'],
  },
  {
    title: 'Manage team increase productivity',
    description: 'We use as filler text for layouts, non-readability is of great importance but because those who do not know how to pursue pleasure rationally encounter consequences that are extremely painful nor again is there anyone.',
    bullets: ['99% Survey Report', 'Trusted by teams', 'Self-Service'],
  },
]

const images = [
  'https://staco-react.vercel.app/assets/feature-team1-CkrnjYrI.png',
  'https://staco-react.vercel.app/assets/feature-team2-BkN4ZF3A.png',
  'https://staco-react.vercel.app/assets/feature-team3-rNw9B1sS.png',
]

const activeSlide = ref(0)
const progress = ref(0)
let progressId: ReturnType<typeof setInterval> | null = null

const SLIDE_DURATION = 5000
const PROGRESS_INTERVAL = 50

function startAutoplay() {
  stopAutoplay()
  progress.value = 0

  progressId = setInterval(() => {
    progress.value += (PROGRESS_INTERVAL / SLIDE_DURATION) * 100
    if (progress.value >= 100) {
      progress.value = 0
      activeSlide.value = (activeSlide.value + 1) % slides.length
    }
  }, PROGRESS_INTERVAL)
}

function stopAutoplay() {
  if (progressId) clearInterval(progressId)
}

function goToSlide(index: number) {
  activeSlide.value = index
  progress.value = 0
  startAutoplay()
}

// Swipe / drag handling on text area
let dragStartX = 0
let isDragging = false

function onPointerDown(e: PointerEvent) {
  dragStartX = e.clientX
  isDragging = true
}

function onPointerUp(e: PointerEvent) {
  if (!isDragging) return
  isDragging = false
  const deltaX = e.clientX - dragStartX
  if (Math.abs(deltaX) < 50) return
  if (deltaX < 0) {
    goToSlide((activeSlide.value + 1) % slides.length)
  } else {
    goToSlide((activeSlide.value - 1 + slides.length) % slides.length)
  }
}

onMounted(() => {
  startAutoplay()
})

onBeforeUnmount(() => {
  stopAutoplay()
})
</script>

<template>
  <section class="py-20 md:py-28">
    <div class="max-w-7xl mx-auto px-6 md:px-8">
      <div class="grid lg:grid-cols-2 gap-12 lg:gap-20 items-center">
        <!-- Left: Text slider with swipe support -->
        <div
          class="overflow-hidden select-none cursor-grab active:cursor-grabbing"
          @pointerdown="onPointerDown"
          @pointerup="onPointerUp"
        >
          <div
            class="flex transition-transform duration-500 ease-in-out"
            :style="{ transform: `translateX(-${activeSlide * 100}%)` }"
          >
            <div
              v-for="(slide, i) in slides"
              :key="i"
              class="w-full shrink-0"
            >
              <span class="text-blue-500 font-semibold text-sm uppercase tracking-wider mb-3 block">
                Why Choose Us
              </span>
              <h2 class="text-3xl md:text-4xl font-bold font-plus-jakarta text-[#1F2334] mb-6 leading-tight">
                {{ slide.title }}
              </h2>
              <p class="text-gray-500 leading-relaxed mb-8">
                {{ slide.description }}
              </p>
              <ul class="space-y-4">
                <li v-for="bullet in slide.bullets" :key="bullet" class="flex items-center gap-3">
                  <svg width="16" height="16" viewBox="0 0 16 16" fill="none" class="text-lime-300 shrink-0">
                    <path fill="currentColor" d="M12.736 3.97a.733.733 0 0 1 1.047 0c.286.289.29.756.01 1.05L7.88 12.01a.733.733 0 0 1-1.065.02L3.217 8.384a.757.757 0 0 1 0-1.06a.733.733 0 0 1 1.047 0l3.052 3.093l5.4-6.425z" />
                  </svg>
                  <span class="text-[#1F2334] font-medium">{{ bullet }}</span>
                </li>
              </ul>
            </div>
          </div>
        </div>

        <!-- Right: Image thumbnails — active expands, inactive slim -->
        <div class="flex gap-3 h-[280px] sm:h-[350px] lg:h-[420px]">
          <button
            v-for="(img, i) in images"
            :key="i"
            class="relative rounded-2xl overflow-hidden cursor-pointer transition-all duration-500 ease-in-out"
            :style="{ flex: activeSlide === i ? '4 1 0%' : '1 1 0%' }"
            @click="goToSlide(i)"
          >
            <img
              :src="img"
              :alt="`Feature team ${i + 1}`"
              class="absolute inset-0 w-full h-full object-cover"
            >
            <!-- Progress bar at bottom (active image only) -->
            <div
              v-if="activeSlide === i"
              class="absolute bottom-3 left-3 right-3 h-1 rounded-full bg-white/20 z-10"
            >
              <div
                class="h-full bg-white rounded-full transition-[width] duration-75 ease-linear"
                :style="{ width: `${progress}%` }"
              />
            </div>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>
