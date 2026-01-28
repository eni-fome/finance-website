<script setup lang="ts">
const navItems = [
  { label: 'Home', href: '#' },
  { label: 'Services', href: '#services' },
  { label: 'About', href: '#about' },
  { label: 'Contact', href: '#contact' },
]

const activeIndex = ref(0)
const navEl = ref<HTMLElement | null>(null)
const buttonEls: HTMLElement[] = []

const pillLeft = ref(8)
const pillWidth = ref(0)

function setButtonRef(el: unknown, i: number) {
  if (el instanceof HTMLElement) buttonEls[i] = el
}

function setActive(i: number) {
  activeIndex.value = i
  updatePill()
}

function updatePill() {
  const container = navEl.value
  const btn = buttonEls[activeIndex.value]
  if (!container || !btn) return
  const cRect = container.getBoundingClientRect()
  const bRect = btn.getBoundingClientRect()
  pillLeft.value = bRect.left - cRect.left
  pillWidth.value = bRect.width
}

onMounted(() => {
  nextTick(() => updatePill())
  window.addEventListener('resize', updatePill)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', updatePill)
})
</script>

<template>
  <header class="fixed top-0 left-0 right-0 z-50 flex items-center justify-center px-4 lg:px-12 pt-5">
    <nav
      ref="navEl"
      class="relative h-16 flex items-center rounded-full p-2"
    >
      <!-- Outer gradient ring -->
      <div
        class="absolute inset-0 rounded-full bg-gradient-to-b from-[#2A2F45] to-[#1F2334]"
        :style="{ boxShadow: '0 8px 32px rgba(0,0,0,0.6), 0 2px 8px rgba(0,0,0,0.4), inset 0 1px 0 rgba(178,237,161,0.1), inset 0 -1px 2px rgba(0,0,0,0.5)' }"
      />
      <!-- Inner fill -->
      <div
        class="absolute inset-[3px] rounded-full bg-gradient-to-b from-[#1F2334] to-[#161829]"
        :style="{ boxShadow: 'inset 0 2px 4px rgba(0,0,0,0.8), inset 0 -1px 2px rgba(178,237,161,0.05)' }"
      />
      <!-- Glow behind all items -->
      <div
        class="absolute top-2 left-2 right-2 h-12 rounded-full bg-gradient-to-b from-white/10 to-white/5 backdrop-blur-sm"
        :style="{ boxShadow: 'inset 0 1px 2px rgba(255,255,255,0.15)' }"
      />
      <!-- Active pill indicator (slides) -->
      <div
        class="absolute h-12 rounded-full bg-gradient-to-b from-[#B2EDA1] via-[#A3E635] to-[#84CC16] transition-all duration-300 ease-out"
        :style="{
          top: '8px',
          left: `${pillLeft}px`,
          width: `${pillWidth}px`,
          boxShadow: '0 2px 8px rgba(163,230,53,0.3), 0 1px 2px rgba(0,0,0,0.3), inset 0 2px 0 rgba(255,255,255,0.5), inset 0 -2px 0 rgba(255,255,255,0.2), inset 0 -8px 16px rgba(255,255,255,0.15), inset 0 0 0 1px rgba(255,255,255,0.3)',
        }"
      />

      <!-- Logo (inside nav bar) -->
      <NuxtLink to="/" class="relative z-10 hidden sm:flex items-center gap-2 pl-4 pr-3">
        <div class="w-7 h-7">
          <svg viewBox="0 0 32 32" fill="none" class="w-full h-full">
            <path d="M16 2C16 2 8 8 8 18C8 24 11 28 16 30C21 28 24 24 24 18C24 8 16 2 16 2Z" fill="#A3E635" />
            <path d="M16 6C16 6 12 10 12 16C12 20 14 24 16 26C18 24 20 20 20 16C20 10 16 6 16 6Z" fill="#84CC16" />
          </svg>
        </div>
        <span class="text-lg font-bold font-plus-jakarta text-white">Staco</span>
      </NuxtLink>

      <!-- Divider -->
      <div class="relative z-10 hidden sm:block w-px h-8 bg-white/10 mx-4" />

      <!-- Nav buttons -->
      <button
        v-for="(item, i) in navItems"
        :key="item.label"
        :ref="(el: any) => setButtonRef(el, i)"
        class="relative z-10 cursor-pointer px-3 sm:px-7 py-2 sm:py-3 rounded-full flex items-center justify-center transition-colors"
        @click="setActive(i)"
      >
        <span
          class="text-center text-sm sm:text-base font-medium leading-tight transition-all duration-300"
          :class="activeIndex === i ? 'text-navy-900 font-semibold' : 'text-white/60'"
        >
          {{ item.label }}
        </span>
      </button>

      <!-- Divider -->
      <div class="relative z-10 hidden sm:block w-px h-8 bg-white/10 mx-4" />

      <!-- CTA (inside nav bar) -->
      <a
        href="#"
        class="relative z-10 hidden sm:flex items-center px-6 py-2.5 bg-lime-300 text-navy-900 text-sm font-semibold rounded-full hover:bg-[#84CC16] transition-colors mr-1"
      >
        Start free
      </a>
    </nav>
  </header>
</template>
