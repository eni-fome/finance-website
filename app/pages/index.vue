<script setup lang="ts">
const disclaimerEl = ref<HTMLElement | null>(null)
const disclaimerHeight = ref(0)

function measureDisclaimer() {
  if (disclaimerEl.value) disclaimerHeight.value = disclaimerEl.value.offsetHeight
}

onMounted(() => {
  nextTick(measureDisclaimer)
  window.addEventListener('resize', measureDisclaimer, { passive: true })
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', measureDisclaimer)
})

useHead({
  link: [
    { rel: 'preconnect', href: 'https://fonts.googleapis.com' },
    { rel: 'preconnect', href: 'https://fonts.gstatic.com', crossorigin: '' },
    { rel: 'stylesheet', href: 'https://fonts.googleapis.com/css2?family=DM+Sans:opsz,wght@9..40,400;500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap' }
  ]
})
</script>

<template>
  <div class="min-h-screen bg-[#1F2334] font-dm-sans text-white overflow-x-clip">
    <FinanceHeader />

    <main class="relative z-10">
      <FinanceHeroSection />
      <FinanceLetsTalkSection />
      <div class="bg-white">
        <FinanceWhyChooseSection />
      </div>
      <FinanceTestimonialsSection />
    </main>

    <FinanceFooter />

    <div class="bg-[#ECF1F1]" :style="{ height: `${disclaimerHeight}px` }" />

    <div ref="disclaimerEl" class="fixed bottom-0 inset-x-0 z-[5]">
      <FinanceDisclaimerSection />
    </div>

    <FinanceScrollToTop />
  </div>
</template>

<style>
html {
  overscroll-behavior-y: none;
}
</style>
