<script setup lang="ts">
const isVisible = ref(false)
const dashOffset = ref(307.919)
const CIRCUMFERENCE = 307.919

function updateScroll() {
  const scrollTop = window.scrollY
  const docHeight = document.documentElement.scrollHeight - window.innerHeight
  const scrollPercent = docHeight > 0 ? scrollTop / docHeight : 0

  isVisible.value = scrollTop > 400
  dashOffset.value = CIRCUMFERENCE - (scrollPercent * CIRCUMFERENCE)
}

function scrollToTop() {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

onMounted(() => {
  window.addEventListener('scroll', updateScroll, { passive: true })
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', updateScroll)
})
</script>

<template>
  <Transition
    enter-active-class="transition-opacity duration-300"
    enter-from-class="opacity-0"
    enter-to-class="opacity-100"
    leave-active-class="transition-opacity duration-300"
    leave-from-class="opacity-100"
    leave-to-class="opacity-0"
  >
    <button
      v-show="isVisible"
      class="fixed bottom-6 right-4 sm:bottom-8 sm:right-8 z-50 w-10 h-10 sm:w-12 sm:h-12 cursor-pointer"
      aria-label="Scroll to top"
      @click="scrollToTop"
    >
      <svg class="absolute inset-0 -rotate-90" width="100%" height="100%" viewBox="-1 -1 102 102">
        <path
          d="M50,1 a49,49 0 0,1 0,98 a49,49 0 0,1 0,-98"
          class="fill-none stroke-lime-300"
          stroke-width="4"
          :style="{
            strokeDasharray: `${CIRCUMFERENCE}, ${CIRCUMFERENCE}`,
            strokeDashoffset: dashOffset,
            transition: 'stroke-dashoffset 10ms linear',
          }"
        />
      </svg>
      <span class="absolute inset-0 flex items-center justify-center text-lime-300">
        <svg stroke="currentColor" fill="currentColor" stroke-width="0" viewBox="0 0 384 512" height="1em" width="1em">
          <path d="M214.6 41.4c-12.5-12.5-32.8-12.5-45.3 0l-160 160c-12.5 12.5-12.5 32.8 0 45.3s32.8 12.5 45.3 0L160 141.2 160 448c0 17.7 14.3 32 32 32s32-14.3 32-32l0-306.7L329.4 246.6c12.5 12.5 32.8 12.5 45.3 0s12.5-32.8 0-45.3l-160-160z" />
        </svg>
      </span>
    </button>
  </Transition>
</template>
