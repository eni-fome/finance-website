<script setup lang="ts">
const testimonials = [
  {
    quote: 'I must explain to you how all this mistaken. Tdea of denouncing pleasure and praising pain was born and I will give you a complete account. 😍',
    name: 'Roe Smith',
    title: 'Director, Growth Marketing',
    image: 'https://staco-react.vercel.app/assets/bohemian-man-CVN_j-Wi.png',
  },
  {
    quote: 'We use as filler text for layouts, non-readability is of great importance but because those who do not know how to pleasure rationally encounter consequences that are pleasure rationally encounter ❤️ ❤️',
    name: 'Aurthoe De,',
    title: 'CEO - Dorid Co',
    image: 'https://staco-react.vercel.app/assets/quote-img2-Bs5ctuYK.png',
  },
  {
    quote: 'Making this the first true 😍 generator on the Internet. It uses a dictionary of over words, combined with a handful of model sentence structures, to generate 👏👏',
    name: 'Dennis Lail',
    title: 'Marketer',
    image: 'https://staco-react.vercel.app/assets/quote-img3-CPzHyTHF.png',
  },
  {
    quote: 'Very denounce with righteous indignation and dislike men who are so beguiled and demoralized by the charms of pleasure of the moment, combined with a handfulso blinded by desire encounter 🥰 🤜 🤛',
    name: 'Peter Leo,',
    title: 'CTO - Criston',
    image: 'https://staco-react.vercel.app/assets/quote-img4-DCywOInX.png',
  },
  {
    quote: 'Making this the first true 😍 generator on the Internet. It uses a dictionary of over words, combined with a handful of model sentence structures, to generate 👏👏',
    name: 'Dennis Lail',
    title: 'Marketer',
    image: 'https://staco-react.vercel.app/assets/quote-img5-DdgwyiXw.png',
  },
]

const brandLogos = [
  { name: 'jQuery', svg: `<svg viewBox="0 0 106 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="10" cy="12" r="8" fill="#0868AC" opacity="0.7"/><circle cx="10" cy="12" r="5" fill="#0868AC"/><text x="24" y="17" font-family="DM Sans, sans-serif" font-size="16" font-weight="700" fill="#555">jQuery</text></svg>` },
  { name: 'GitHub', svg: `<svg viewBox="0 0 100 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 2C6.477 2 2 6.477 2 12c0 4.42 2.865 8.166 6.839 9.489.5.092.682-.217.682-.482 0-.237-.009-.866-.013-1.7-2.782.604-3.369-1.34-3.369-1.34-.454-1.156-1.11-1.463-1.11-1.463-.908-.62.069-.608.069-.608 1.003.07 1.531 1.03 1.531 1.03.892 1.529 2.341 1.087 2.91.831.092-.646.35-1.086.636-1.337-2.22-.253-4.555-1.11-4.555-4.943 0-1.091.39-1.984 1.029-2.683-.103-.253-.446-1.27.098-2.647 0 0 .84-.269 2.75 1.025A9.578 9.578 0 0112 6.836a9.59 9.59 0 012.504.337c1.909-1.294 2.747-1.025 2.747-1.025.546 1.377.203 2.394.1 2.647.64.699 1.028 1.592 1.028 2.683 0 3.842-2.339 4.687-4.566 4.935.359.309.678.919.678 1.852 0 1.336-.012 2.415-.012 2.743 0 .267.18.578.688.48C19.138 20.163 22 16.418 22 12c0-5.523-4.477-10-10-10z" fill="#555"/><text x="28" y="17" font-family="DM Sans, sans-serif" font-size="16" font-weight="700" fill="#555">GitHub</text></svg>` },
  { name: 'Portis', svg: `<svg viewBox="0 0 100 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M6 4l8 4v8l-8 4-8-4V8l8-4z" fill="#4A90D9" opacity="0.8"/><path d="M6 4l8 4-8 4-8-4 8-4z" fill="#6BB5FF"/><text x="22" y="17" font-family="DM Sans, sans-serif" font-size="16" font-weight="700" fill="#555">Portis</text></svg>` },
  { name: 'envato', svg: `<svg viewBox="0 0 106 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M14.5 3C9.5 3 5 7.5 5 13c0 3.5 1.5 5.5 3 6.5.3.2.6 0 .5-.3l-.5-5c0-.3.1-.5.4-.6C12 12 15 9 15.5 5c0-.4-.2-.7-.5-.7-.2 0-.3 0-.5.1" fill="#81B441"/><text x="22" y="17" font-family="DM Sans, sans-serif" font-size="15" font-style="italic" font-weight="700" fill="#555">envato</text></svg>` },
  { name: 'DAOMAK', svg: `<svg viewBox="0 0 116 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="10" cy="12" r="6" stroke="#555" stroke-width="2" fill="none"/><circle cx="10" cy="8" r="1.5" fill="#555"/><text x="22" y="17" font-family="DM Sans, sans-serif" font-size="14" font-weight="700" letter-spacing="1" fill="#555">DAOMAK</text></svg>` },
]

const currentSlide = ref(0)
const progress = ref(0)
let progressId: ReturnType<typeof setInterval> | null = null

const SLIDE_DURATION = 6000
const PROGRESS_INTERVAL = 50

function startAutoplay() {
  stopAutoplay()
  progress.value = 0
  progressId = setInterval(() => {
    progress.value += (PROGRESS_INTERVAL / SLIDE_DURATION) * 100
    if (progress.value >= 100) {
      progress.value = 0
      currentSlide.value = (currentSlide.value + 1) % testimonials.length
    }
  }, PROGRESS_INTERVAL)
}

function stopAutoplay() {
  if (progressId) clearInterval(progressId)
}

function goToSlide(index: number) {
  currentSlide.value = index
  progress.value = 0
  startAutoplay()
}

const totalProgress = computed(() => {
  return ((currentSlide.value + progress.value / 100) / testimonials.length) * 100
})

onMounted(() => {
  startAutoplay()
})

onBeforeUnmount(() => {
  stopAutoplay()
})
</script>

<template>
  <section class="py-20 md:py-28 bg-[#ECF1F1]">
    <div class="max-w-7xl mx-auto px-6 md:px-8">
      <!-- White card container -->
      <div class="relative bg-white rounded-2xl sm:rounded-[1.5rem] shadow-[0_4px_40px_rgba(0,0,0,0.06)] overflow-hidden">
        <!-- Main quote area -->
        <div class="relative min-h-[560px] sm:min-h-[520px] md:min-h-[480px]">
          <!-- Static decoration (arches + accent lines) — not part of transition -->
          <div class="absolute inset-0 hidden md:grid md:grid-cols-[42%_1fr] pointer-events-none">
            <div class="relative flex items-center justify-center">
              <!-- Arch container -->
              <div class="relative w-[260px] h-[310px]">
                <!-- Dark green arch (behind, offset right for crescent) -->
                <div class="absolute left-4 top-0 w-full h-full rounded-t-full bg-[#004D42]" />
                <!-- Light green arch (front) -->
                <div class="absolute left-0 top-0 w-full h-full rounded-t-full bg-[#B2EDA1]" />
              </div>
            </div>
          </div>

          <!-- Testimonial slides (only image + text transition) -->
          <div
            v-for="(testimonial, index) in testimonials"
            :key="index"
            class="absolute inset-0"
            :class="currentSlide === index ? 'opacity-100 z-10 transition-opacity duration-300' : 'opacity-0 z-0 pointer-events-none'"
          >
            <div class="flex flex-col md:grid md:grid-cols-[42%_1fr] h-full">
              <!-- Left: Just the person image -->
              <div class="relative flex items-center justify-center">
                <!-- Mobile arches (inline in flow) -->
                <div class="relative w-[180px] h-[210px] md:hidden">
                  <div class="absolute left-3 top-0 w-full h-full rounded-t-full bg-[#004D42]" />
                  <div class="absolute left-0 top-0 w-full h-full rounded-t-full bg-[#B2EDA1]" />
                  <img
                    :src="testimonial.image"
                    :alt="testimonial.name"
                    class="absolute bottom-0 left-1/2 -translate-x-1/2 z-10 h-[200px] w-auto object-contain"
                  >
                </div>
                <!-- Desktop image -->
                <div class="relative hidden md:block w-[260px] h-[310px]">
                  <img
                    :src="testimonial.image"
                    :alt="testimonial.name"
                    class="absolute bottom-0 left-1/2 -translate-x-1/2 z-10 h-[290px] w-auto object-contain"
                  >
                </div>
              </div>

              <!-- Right: Quote content -->
              <div class="relative flex flex-col justify-center px-6 md:px-10 py-6 md:py-14">
                <!-- Quote icon -->
                <div class="mb-4 md:mb-6">
                  <svg class="w-10 h-10 md:w-14 md:h-14" viewBox="0 0 70 70" fill="none">
                    <path d="M-2.6963e-07 35C-1.20718e-07 15.67 15.67 1.20718e-07 35 2.6963e-07C54.33 4.18543e-07 70 15.67 70 35L70 70L35 70C15.67 70-4.18543e-07 54.33-2.6963e-07 35Z" fill="#44C486" />
                    <circle cx="34.7168" cy="34.7163" r="25" fill="white" />
                    <path d="M31.2857 27C32.3071 27 33.1429 27.8 33.1429 28.7778C33.1429 29.7556 32.3071 30.5556 31.2857 30.5556C29.6329 30.5556 28.1286 31.2489 27.1257 32.3511C30.19 32.1022 32.8829 34.2889 33.1243 37.2222C33.3657 40.1556 31.1 42.7333 28.0171 42.9822C24.9529 43.2311 22.2786 41.0444 22.0186 38.0933C22 37.9511 22 37.8089 22 37.6667V35.8889C22 30.9822 26.16 27 31.2857 27ZM46.1429 27C47.1643 27 48 27.8 48 28.7778C48 29.7556 47.1643 30.5556 46.1429 30.5556C44.49 30.5556 43.0043 31.2489 41.9829 32.3511C45.0471 32.1022 47.74 34.2889 47.9814 37.2222C48.2414 40.1556 45.9571 42.7333 42.8929 42.9644C39.81 43.2311 37.1357 41.0444 36.8757 38.0933C36.8571 37.9511 36.8571 37.8089 36.8571 37.6667V35.8889C36.8571 30.9822 41.0171 27 46.1429 27ZM27.5714 35.8889C26.55 35.8889 25.7143 36.6889 25.7143 37.6667C25.7143 38.6444 26.55 39.4444 27.5714 39.4444C28.5929 39.4444 29.4286 38.6444 29.4286 37.6667C29.4286 36.6889 28.5929 35.8889 27.5714 35.8889ZM42.4286 35.8889C41.4071 35.8889 40.5714 36.6889 40.5714 37.6667C40.5714 38.6444 41.4071 39.4444 42.4286 39.4444C43.45 39.4444 44.2857 38.6444 44.2857 37.6667C44.2857 36.6889 43.45 35.8889 42.4286 35.8889Z" fill="#242549" />
                  </svg>
                </div>

                <!-- Quote text -->
                <p class="text-[#1F2334] text-base md:text-lg leading-relaxed mb-6">
                  {{ testimonial.quote }}
                </p>

                <!-- Customer name -->
                <div>
                  <span class="block font-bold text-[#1F2334] text-base">{{ testimonial.name }}</span>
                  <span class="text-gray-400 text-sm">{{ testimonial.title }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Brand logos footer with continuous progress bar -->
        <div class="relative border-t border-gray-100 px-6 md:px-10">
          <!-- Single continuous progress bar -->
          <div class="absolute top-0 left-0 right-0 h-[3px] bg-transparent">
            <div
              class="h-full bg-[#44C486] transition-[width] duration-75 ease-linear"
              :style="{ width: `${totalProgress}%` }"
            />
          </div>
          <div class="flex items-center overflow-x-auto">
            <button
              v-for="(logo, index) in brandLogos"
              :key="index"
              class="flex-1 min-w-0 flex items-center justify-center py-5 sm:py-7 cursor-pointer transition-opacity"
              :class="currentSlide === index ? 'opacity-100' : 'opacity-40 hover:opacity-60'"
              @click="goToSlide(index)"
            >
              <!-- eslint-disable-next-line vue/no-v-html -->
              <span class="h-8 sm:h-10 w-full flex items-center justify-center [&>svg]:h-full [&>svg]:w-auto" v-html="logo.svg" />
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
