<script setup lang="ts">
const words = ['Easier', 'Accountable', 'Unbeatable']
const currentIndex = ref(0)
const displayedText = ref('')
const barProgress = ref(0)

let animationTimeout: ReturnType<typeof setTimeout> | null = null

const TYPING_SPEED = 120
const DELETING_SPEED = 70
const PAUSE_AFTER_TYPE = 3000
const PAUSE_AFTER_DELETE = 400

function typeWord() {
  const word = words[currentIndex.value] ?? ''
  let charIndex = 0

  function typeNextChar() {
    if (charIndex <= word.length) {
      displayedText.value = word.slice(0, charIndex)
      barProgress.value = word.length > 0 ? (charIndex / word.length) * 100 : 0
      charIndex++
      animationTimeout = setTimeout(typeNextChar, TYPING_SPEED)
    } else {
      // Finished typing — pause then delete
      animationTimeout = setTimeout(deleteWord, PAUSE_AFTER_TYPE)
    }
  }

  typeNextChar()
}

function deleteWord() {
  const word = words[currentIndex.value] ?? ''
  let charIndex = word.length

  function deleteNextChar() {
    if (charIndex >= 0) {
      displayedText.value = word.slice(0, charIndex)
      barProgress.value = word.length > 0 ? (charIndex / word.length) * 100 : 0
      charIndex--
      animationTimeout = setTimeout(deleteNextChar, DELETING_SPEED)
    } else {
      // Finished deleting — move to next word
      currentIndex.value = (currentIndex.value + 1) % words.length
      animationTimeout = setTimeout(typeWord, PAUSE_AFTER_DELETE)
    }
  }

  deleteNextChar()
}

onMounted(() => {
  typeWord()
})

onBeforeUnmount(() => {
  if (animationTimeout) clearTimeout(animationTimeout)
})

const videoRef = ref<HTMLVideoElement | null>(null)
const isPlaying = ref(true)

function toggleVideo() {
  if (!videoRef.value) return
  if (videoRef.value.paused) {
    videoRef.value.play()
    isPlaying.value = true
  } else {
    videoRef.value.pause()
    isPlaying.value = false
  }
}
</script>

<template>
  <section class="relative min-h-[75vh] flex items-center bg-navy-900 overflow-hidden">
    <!-- Leaves behind text (left side, z-0) -->
    <span class="absolute top-[22%] left-[8%] pointer-events-none z-0">
      <svg width="39" height="45" viewBox="0 0 39 45" fill="none">
        <path d="M4.35993 8.12197C-0.593748 13.8731 -1.08911 28.1803 2.52242 35.9656C7.8417 47.1326 27.7987 47.1679 33.3327 36.604C37.5794 28.3821 36.4727 17.5359 38.6821 0.572389C22.3362 3.68367 9.16665 2.37763 4.35993 8.12197Z" fill="#B2EDA1" fill-opacity="0.3" />
      </svg>
    </span>
    <span class="absolute top-[45%] left-[3%] pointer-events-none z-0">
      <svg width="52" height="41" viewBox="0 0 52 41" fill="none">
        <path d="M18.6144 0.0465448C13.3054 -0.784969 1.64645 9.71291 0.397269 16.469C-1.99699 29.5653 6.64316 41.5183 20.5923 40.8947C28.816 40.4789 36.6234 31.2283 51.9258 21.2502C36.4152 10.7523 28.0873 1.81351 18.6144 0.0465448Z" fill="#B2EDA1" fill-opacity="0.3" />
      </svg>
    </span>
    <span class="absolute bottom-[18%] left-[12%] pointer-events-none z-0">
      <svg width="46" height="36" viewBox="0 0 46 36" fill="none">
        <path d="M11.4394 3.70549C-0.531861 10.5655 -4.38354 21.3752 6.75495 35.7188C18.3098 31.2494 30.3852 26.5721 46 20.5437C36.3188 2.66613 26.3254 -5.0254 11.4394 3.70549Z" fill="#B2EDA1" fill-opacity="0.3" />
      </svg>
    </span>
    <span class="absolute bottom-[28%] left-[30%] pointer-events-none z-0">
      <svg width="22" height="12" viewBox="0 0 22 12" fill="none">
        <path d="M2.87043 11.9367C9.11631 10.5855 15.5704 9.1303 21.8163 7.77909C21.3999 5.28455 21.0876 2.89395 20.6712 0.399414C14.0089 1.02305 7.34665 1.64669 0.892578 2.27032C1.51717 5.59638 2.24584 8.71455 2.87043 11.9367Z" fill="#B2EDA1" fill-opacity="0.3" />
      </svg>
    </span>

    <!-- Vine swirl wrapping around the video area -->
    <svg
      class="absolute pointer-events-none hidden lg:block z-[5]"
      style="top: -5%; right: -2%; width: 55%; height: 115%;"
      viewBox="0 0 700 900"
      fill="none"
      preserveAspectRatio="xMidYMid meet"
    >
      <path
        d="M 450,-10
           C 480,80 -20,140 100,300
           C 220,460 700,380 660,570
           C 620,760 280,780 380,920"
        stroke="#B2EDA1"
        stroke-width="5"
        stroke-linecap="round"
        stroke-linejoin="round"
      />
    </svg>

    <!-- Small decorative squiggle below video -->
    <svg
      class="absolute pointer-events-none hidden lg:block z-[5]"
      style="bottom: 2%; right: 22%; width: 18%; height: 18%;"
      viewBox="0 0 299 200"
      fill="none"
      preserveAspectRatio="xMidYMid meet"
    >
      <path
        d="M 10,20 C 60,80 180,10 160,100 C 140,190 260,160 290,100"
        stroke="#B2EDA1"
        stroke-width="5"
        stroke-linecap="round"
        stroke-linejoin="round"
      />
    </svg>

    <!-- Main content -->
    <div class="max-w-7xl mx-auto px-6 md:px-8 w-full relative z-10">
      <div class="grid md:grid-cols-2 gap-12 lg:gap-16 items-center">
        <!-- Left: Text content -->
        <div class="relative z-10">
          <h1 class="text-4xl sm:text-5xl lg:text-[3.5rem] font-extrabold font-plus-jakarta leading-tight mb-6 text-white">
            Financial Security
            <br>
            Made
            <span class="relative inline-block align-baseline">
              <!-- Typed text with blinking cursor -->
              <span class="text-lime-300">{{ displayedText }}</span><span class="typewriter-cursor text-lime-300">|</span>
              <!-- Loading bar under the word — synced with typing progress -->
              <span class="absolute -bottom-2 left-0 h-0.75 w-full rounded-full overflow-hidden">
                <span
                  class="block h-full bg-lime-300 rounded-full transition-[width] duration-75 ease-linear"
                  :style="{ width: `${barProgress}%` }"
                />
              </span>
            </span>
          </h1>

          <p class="text-white/60 text-lg mb-10 leading-relaxed max-w-lg">
            Staco is the dedicated platform for human management that helps
            to grow your startup business quickly
          </p>

          <div class="flex flex-wrap items-center gap-5">
            <!-- Primary CTA -->
            <a
              href="#"
              class="cta-btn group relative inline-flex items-center justify-center px-7 sm:px-10 bg-lime-300 hover:bg-[#84CC16] text-navy-900 font-semibold rounded-full transition-colors overflow-hidden"
            >
              <span class="cta-text block transition-transform duration-300 ease-out group-hover:-translate-y-full group-hover:opacity-0">
                Get Started For Free
              </span>
              <span class="cta-text-clone absolute inset-0 flex items-center justify-center translate-y-full opacity-0 transition-transform duration-300 ease-out group-hover:translate-y-0 group-hover:opacity-100">
                Get Started For Free
              </span>
            </a>

            <!-- Let's talk -->
            <a
              href="#"
              class="group inline-flex items-center gap-2 text-white font-medium hover:text-lime-300 transition-colors"
            >
              Let's talk
              <UIcon
                name="i-lucide-chevron-right"
                class="w-5 h-5 group-hover:translate-x-1 transition-transform"
              />
            </a>
          </div>
        </div>

        <!-- Right: Video with swirls -->
        <div class="relative hidden md:flex justify-end">
          <div class="relative z-10 w-full max-w-lg rounded-3xl overflow-hidden shadow-2xl">
            <video
              ref="videoRef"
              loop
              autoplay
              playsinline
              muted
              class="w-full aspect-5/4 object-cover"
            >
              <source src="https://staco-react.vercel.app/assets/h6-video-DaLtBHE1.mp4" type="video/mp4">
              Your browser does not support the video tag.
            </video>

            <!-- Play/Pause toggle -->
            <button
              class="absolute bottom-4 right-4 w-12 h-12 rounded-full bg-white flex items-center justify-center cursor-pointer hover:scale-110 transition-transform shadow-lg"
              :aria-label="isPlaying ? 'Pause video' : 'Play video'"
              @click="toggleVideo"
            >
              <UIcon
                v-if="!isPlaying"
                name="i-lucide-play"
                class="w-5 h-5 text-navy-900 ml-0.5"
              />
              <UIcon
                v-else
                name="i-lucide-pause"
                class="w-5 h-5 text-navy-900"
              />
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.typewriter-cursor {
  font-weight: 100;
  animation: blink 0.7s step-end infinite;
}

@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0; }
}

.cta-btn {
  height: 56px;
}
</style>
