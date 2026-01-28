<script setup lang="ts">
const sectionRef = ref<HTMLElement | null>(null)
const chartProgress = ref(0)

function onScroll() {
  if (!sectionRef.value) return
  const rect = sectionRef.value.getBoundingClientRect()
  const windowH = window.innerHeight

  // 0 when section enters viewport, 1 when section center hits viewport center
  const sectionCenter = rect.top + rect.height / 2
  const viewCenter = windowH / 2
  const progress = Math.min(1, Math.max(0, (windowH - sectionCenter) / (windowH - viewCenter)))
  chartProgress.value = progress
}

onMounted(() => {
  onScroll()
  window.addEventListener('scroll', onScroll, { passive: true })
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', onScroll)
})
</script>

<template>
  <section ref="sectionRef" class="bg-white py-20 md:py-28">
    <div class="max-w-7xl mx-auto px-6 md:px-8">
      <div class="relative bg-[#004D42] rounded-2xl sm:rounded-[2rem] overflow-hidden px-6 sm:px-10 pt-12 sm:pt-16 md:px-16 md:pt-20 lg:px-20">
        <div class="grid md:grid-cols-2 gap-12 items-end">
          <!-- Left: Text -->
          <div class="relative z-10 pb-16 md:pb-20">
            <h2 class="text-3xl md:text-4xl lg:text-5xl font-extrabold font-plus-jakarta text-white leading-tight mb-8">
              We are building <br>financial foundations
            </h2>
            <a
              href="#"
              class="group relative inline-flex items-center justify-center h-14 px-8 bg-lime-300 hover:bg-[#84CC16] text-[#1F2334] font-semibold rounded-full transition-colors overflow-hidden"
            >
              <span class="inline-flex items-center gap-3 transition-transform duration-300 ease-out group-hover:-translate-y-full group-hover:opacity-0">
                Let's Talk
                <svg width="17" height="14" viewBox="0 0 17 14" fill="none">
                  <path d="M9.19336 1L15.1934 7L9.19336 13" stroke="currentColor" stroke-width="2" stroke-miterlimit="10" stroke-linecap="round" stroke-linejoin="round" />
                  <path d="M1 7H14.0545" stroke="currentColor" stroke-width="2" stroke-miterlimit="10" stroke-linecap="round" stroke-linejoin="round" />
                </svg>
              </span>
              <span class="absolute inset-0 inline-flex items-center justify-center gap-3 translate-y-full opacity-0 transition-transform duration-300 ease-out group-hover:translate-y-0 group-hover:opacity-100">
                Let's Talk
                <svg width="17" height="14" viewBox="0 0 17 14" fill="none">
                  <path d="M9.19336 1L15.1934 7L9.19336 13" stroke="currentColor" stroke-width="2" stroke-miterlimit="10" stroke-linecap="round" stroke-linejoin="round" />
                  <path d="M1 7H14.0545" stroke="currentColor" stroke-width="2" stroke-miterlimit="10" stroke-linecap="round" stroke-linejoin="round" />
                </svg>
              </span>
            </a>
          </div>

          <!-- Right: Chart SVG — slides up on scroll -->
          <div class="relative flex justify-center md:justify-end items-end overflow-hidden">
            <svg
              width="372"
              height="250"
              viewBox="0 0 372 250"
              fill="none"
              class="w-full max-w-sm will-change-transform"
              :style="{ transform: `translateY(${(1 - chartProgress) * 100}%)` }"
            >
              <!-- Reflection shadows -->
              <path d="M120.81 137.65L15.7733 235.304L0 249.943L46.5404 250L58.3819 235.35L137.134 137.65H120.81Z" fill="#95A196" />
              <path d="M149.295 137.65L90.2023 235.304L81.3184 249.943L127.882 250L132.822 235.35L165.618 137.65H149.295Z" fill="#85A088" />
              <path d="M177.781 137.65L164.622 235.304L162.627 249.943L209.225 250L207.276 235.35L194.105 137.65H177.781Z" fill="#5C9F63" />
              <path d="M206.268 137.65L239.052 235.304L243.947 249.943L290.579 250L281.73 235.35L222.591 137.65H206.268Z" fill="#439F4D" />
              <path d="M234.754 137.65L313.471 235.304L325.267 249.943L371.922 250L356.172 235.35L251.077 137.65H234.754Z" fill="#019D12" />
              <!-- Bars -->
              <path d="M137.134 105.312H120.811V137.65H137.134V105.312Z" fill="#22675D" />
              <path d="M165.62 86.6959H149.297V137.65H165.62V86.6959Z" fill="#30766C" />
              <path d="M194.105 66.1309H177.781V137.65H194.105V66.1309Z" fill="#3A8A7F" />
              <path d="M222.591 45.1879H206.268V137.65H222.591V45.1879Z" fill="#6CA88B" />
              <path d="M251.077 23.8549H234.754V137.65H251.077V23.8549Z" fill="#44C486" />
              <!-- White overlay on reflections -->
              <path d="M120.81 137.65L15.7733 235.304L0 249.943L46.5404 250L58.3819 235.35L137.134 137.65H120.81Z" fill="white" fill-opacity="0.15" />
              <path d="M149.295 137.65L90.2023 235.304L81.3184 249.943L127.882 250L132.822 235.35L165.618 137.65H149.295Z" fill="white" fill-opacity="0.15" />
              <path d="M177.781 137.65L164.622 235.304L162.627 249.943L209.225 250L207.276 235.35L194.105 137.65H177.781Z" fill="white" fill-opacity="0.15" />
              <path d="M206.268 137.65L239.052 235.304L243.947 249.943L290.579 250L281.73 235.35L222.591 137.65H206.268Z" fill="white" fill-opacity="0.15" />
              <path d="M234.754 137.65L313.471 235.304L325.267 249.943L371.922 250L356.172 235.35L251.077 137.65H234.754Z" fill="white" fill-opacity="0.15" />
              <!-- Triangle markers -->
              <path d="M127.919 87.8536L108.764 114.609H147.085L127.919 87.8536Z" fill="#22675D" />
              <path d="M157.596 65.168L138.43 91.9115H176.751L157.596 65.168Z" fill="#30766C" />
              <path d="M185.52 43.0557L166.365 69.7992H204.687L185.52 43.0557Z" fill="#3A8A7F" />
              <path d="M214.419 22.1124L195.264 48.856H233.585L214.419 22.1124Z" fill="#6CA88B" />
              <path d="M242.536 0L223.381 26.7435H261.702L242.536 0Z" fill="#44C486" />
            </svg>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
