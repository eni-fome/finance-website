<script setup lang="ts">
const footerLinks = {
  products: {
    title: 'Products 🔥',
    links: ['HR Management', 'Invoice System', 'Email Marketing', 'Web Services', 'Digital Marketing'],
  },
  whyChoose: {
    title: 'Why choose 🌟',
    links: ['Customers', 'Why Staco ?', 'Book a demo'],
  },
  resources: {
    title: 'Resources ❇️',
    links: ['Latest Blog', 'Supports', 'Knowledgebase', 'FAQs'],
  },
  company: {
    title: 'Company 💎',
    links: ['About', 'What we do', 'Contact us', 'Careers'],
  },
}
</script>

<template>
  <footer class="bg-[#ECF1F1] pt-8 pb-8 px-4 sm:px-6 md:px-8 relative z-10">
    <div class="bg-[#1F2334] rounded-2xl sm:rounded-[2rem] max-w-7xl mx-auto relative z-10">
      <div class="max-w-7xl mx-auto px-5 sm:px-6 md:px-8 pt-10 sm:pt-16 pb-8">
        <div class="grid grid-cols-2 md:grid-cols-6 gap-8 mb-12">
          <!-- Logo & Description -->
          <div class="col-span-2">
            <NuxtLink to="/" class="flex items-center gap-2.5 mb-6">
              <div class="w-7 h-7">
                <svg viewBox="0 0 32 32" fill="none" class="w-full h-full">
                  <path d="M16 2C16 2 8 8 8 18C8 24 11 28 16 30C21 28 24 24 24 18C24 8 16 2 16 2Z" fill="#A3E635" />
                  <path d="M16 6C16 6 12 10 12 16C12 20 14 24 16 26C18 24 20 20 20 16C20 10 16 6 16 6Z" fill="#84CC16" />
                </svg>
              </div>
              <span class="text-lg font-bold font-plus-jakarta text-white">Staco</span>
            </NuxtLink>
            <p class="text-white/50 text-sm leading-relaxed max-w-xs mb-8">
              Staco is the dedicated platform for performance management that helps to grow your startup quickly
            </p>

            <!-- Social links -->
            <div class="flex items-center gap-3">
              <!-- Facebook -->
              <a href="#" target="_blank" class="social-link group w-10 h-10 rounded-full bg-white/10 hover:bg-lime-300 flex items-center justify-center transition-all duration-300 overflow-hidden">
                <svg width="18" height="18" viewBox="0 0 18 18" fill="none" class="transition-colors duration-300">
                  <path d="M4.67742 10.2581H5.77419C5.87097 10.2581 5.96774 10.3548 5.96774 10.4516V17.3548C5.96774 17.7097 6.25806 18 6.6129 18H9.12903C9.48387 18 9.77419 17.7097 9.77419 17.3548V10.4516C9.77419 10.3548 9.87097 10.2581 9.96774 10.2581H11.7742C12.0968 10.2581 12.3871 10.0323 12.4194 9.70968L12.8387 7.19355C12.9032 6.80645 12.5806 6.41935 12.1935 6.41935H10.0645C9.90323 6.41935 9.77419 6.29032 9.77419 6.12903V4.51613C9.77419 4.09677 10 3.87097 10.4194 3.87097H12.3226C12.6774 3.87097 12.9677 3.58064 12.9677 3.22581V0.645161C12.9677 0.290323 12.6774 0 12.3226 0H10.0323C5.83871 0 5.93548 3.3871 5.93548 3.87097V6.22581C5.93548 6.32258 5.83871 6.41935 5.74194 6.41935H4.64516C4.29032 6.41935 4 6.70968 4 7.06452V9.58065C4.03226 9.96774 4.32258 10.2581 4.67742 10.2581Z" class="fill-white group-hover:fill-[#1F2334] transition-colors duration-300" />
                </svg>
              </a>
              <!-- X / Twitter -->
              <a href="#" target="_blank" class="social-link group w-10 h-10 rounded-full bg-white/10 hover:bg-lime-300 flex items-center justify-center transition-all duration-300 overflow-hidden">
                <svg width="18" height="18" viewBox="0 0 18 18" fill="none" class="transition-colors duration-300">
                  <path d="M5.26673 0C5.40364 5.72895e-05 5.53908 0.0282242 5.66465 0.0827561C5.79023 0.137288 5.90328 0.217023 5.99678 0.317023L6.07279 0.409029L10.3471 6.23745L16.2935 0.293021C16.4735 0.11366 16.715 0.00952721 16.969 0.00177205C17.2229 -0.0059831 17.4703 0.0832212 17.6609 0.251267C17.8515 0.419313 17.971 0.653599 17.995 0.90654C18.0191 1.15948 17.9461 1.41211 17.7906 1.61312L17.7076 1.70712L11.5442 7.86957L17.8066 16.4102C17.9103 16.5517 17.975 16.718 17.9941 16.8924C18.0132 17.0669 17.986 17.2432 17.9154 17.4038C17.8448 17.5644 17.7331 17.7036 17.5917 17.8075C17.4502 17.9113 17.284 17.9761 17.1096 17.9953L17.0006 18.0013H12.7333C12.5964 18.0012 12.4609 17.9731 12.3353 17.9185C12.2098 17.864 12.0967 17.7843 12.0032 17.6843L11.9272 17.5923L7.6509 11.7628L1.70647 17.7083C1.5265 17.8876 1.28501 17.9918 1.03104 17.9995C0.777073 18.0073 0.529676 17.9181 0.339096 17.75C0.148517 17.582 0.0290475 17.3477 0.0049521 17.0948C-0.0191433 16.8418 0.0539427 16.5892 0.209366 16.3882L0.292372 16.2942L6.45382 10.1307L0.193365 1.59111C0.0896665 1.44959 0.0250275 1.28327 0.00593756 1.10885C-0.0131524 0.934443 0.0139786 0.758078 0.0846063 0.597468C0.155234 0.436858 0.266873 0.297656 0.408314 0.193838C0.549755 0.0900194 0.71602 0.0252389 0.890415 0.00600047L0.999423 0H5.26673Z" class="fill-white group-hover:fill-[#1F2334] transition-colors duration-300" />
                </svg>
              </a>
              <!-- LinkedIn -->
              <a href="#" target="_blank" class="social-link group w-10 h-10 rounded-full bg-white/10 hover:bg-lime-300 flex items-center justify-center transition-all duration-300 overflow-hidden">
                <svg width="19" height="18" viewBox="0 0 19 18" fill="none" class="transition-colors duration-300">
                  <path d="M0.238808 5.85448H4.27473V17.9999H0.238808V5.85448ZM2.28379 -0.00012207C0.902457 -0.00012207 0 0.90673 0 2.097C0 3.26279 0.876047 4.19601 2.23097 4.19601H2.2567C3.66444 4.19601 4.54112 3.26275 4.54112 2.097C4.51471 0.90673 3.66449 -0.00012207 2.28379 -0.00012207ZM14.1841 5.56918C12.0417 5.56918 11.082 6.74752 10.5466 7.57389V5.85448H6.50942C6.56287 6.99387 6.50942 17.9999 6.50942 17.9999H10.5466V11.217C10.5466 10.8538 10.573 10.4918 10.6792 10.2316C10.9715 9.50637 11.6357 8.75538 12.7499 8.75538C14.2117 8.75538 14.7955 9.86965 14.7955 11.5016V17.9998H18.832V11.0354C18.832 7.30495 16.8411 5.56918 14.1841 5.56918Z" class="fill-white group-hover:fill-[#1F2334] transition-colors duration-300" />
                </svg>
              </a>
              <!-- Instagram -->
              <a href="#" target="_blank" class="social-link group w-10 h-10 rounded-full bg-white/10 hover:bg-lime-300 flex items-center justify-center transition-all duration-300 overflow-hidden">
                <svg width="18" height="18" viewBox="0 0 18 18" fill="none" class="transition-colors duration-300">
                  <path fill-rule="evenodd" clip-rule="evenodd" d="M14.8842 4.19583C14.8842 4.79236 14.4006 5.27583 13.8042 5.27583C13.2078 5.27583 12.7242 4.79236 12.7242 4.19583C12.7242 3.5993 13.2078 3.11583 13.8042 3.11583C14.4007 3.11583 14.8842 3.5993 14.8842 4.19583ZM9 12C7.34316 12 6.00005 10.6568 6.00005 9C6.00005 7.34316 7.34316 6.00005 9 6.00005C10.6568 6.00005 12 7.34316 12 9C12 10.6568 10.6568 12 9 12ZM9 4.37836C6.44752 4.37836 4.37836 6.44752 4.37836 9C4.37836 11.5525 6.44752 13.6216 9 13.6216C11.5525 13.6216 13.6216 11.5525 13.6216 9C13.6216 6.44752 11.5525 4.37836 9 4.37836ZM9 1.62169C11.4031 1.62169 11.6878 1.63083 12.6367 1.67414C13.5142 1.71422 13.9908 1.86075 14.3079 1.98408C14.7279 2.14734 15.0277 2.34239 15.3427 2.65739C15.6577 2.97225 15.8528 3.27206 16.0161 3.69225C16.1392 4.00936 16.2859 4.48594 16.326 5.36344C16.3693 6.31252 16.3785 6.59714 16.3785 9.00028C16.3785 11.4034 16.3693 11.688 16.326 12.637C16.2859 13.5145 16.1394 13.9911 16.0161 14.3082C15.8528 14.7282 15.6577 15.028 15.3427 15.343C15.0279 15.658 14.7281 15.8531 14.3079 16.0163C13.9908 16.1395 13.5142 16.2862 12.6367 16.3263C11.6878 16.3696 11.4031 16.3787 9 16.3787C6.59672 16.3787 6.31209 16.3696 5.36316 16.3263C4.48566 16.2862 4.00908 16.1397 3.69197 16.0163C3.27192 15.8531 2.97211 15.658 2.65711 15.343C2.34225 15.0282 2.14706 14.7284 1.9838 14.3082C1.86061 13.9911 1.71394 13.5145 1.67386 12.637C1.63055 11.6879 1.62141 11.4033 1.62141 9.00028C1.62141 6.59714 1.63055 6.31252 1.67386 5.36344C1.71394 4.48594 1.86047 4.00936 1.9838 3.69225C2.14706 3.2722 2.34211 2.97239 2.65711 2.65739C2.97197 2.34239 3.27178 2.14734 3.69197 1.98408C4.00908 1.86089 4.48566 1.71422 5.36316 1.67414C6.31223 1.63083 6.59686 1.62169 9 1.62169ZM9 0C6.5558 0 6.24923 0.0104063 5.28933 0.0541406C4.33139 0.097875 3.67706 0.250031 3.10472 0.4725C2.51283 0.702422 2.01094 1.01025 1.51059 1.51059C1.01025 2.01094 0.702422 2.51283 0.4725 3.10472C0.250031 3.6772 0.097875 4.33139 0.0541406 5.28933C0.0104063 6.24923 0 6.5558 0 9C0 11.4442 0.0104063 11.7508 0.0541406 12.7107C0.097875 13.6686 0.250031 14.3228 0.4725 14.8953C0.702422 15.4872 1.01025 15.9891 1.51059 16.4894C2.01094 16.9898 2.51283 17.2974 3.10472 17.5275C3.6772 17.75 4.33139 17.9021 5.28933 17.9459C6.24923 17.9896 6.5558 18 9 18C11.4442 18 11.7508 17.9896 12.7107 17.9459C13.6686 17.9021 14.3228 17.75 14.8953 17.5275C15.4872 17.2974 15.9891 16.9898 16.4894 16.4894C16.9898 15.9891 17.2974 15.4872 17.5275 14.8953C17.75 14.3228 17.9021 13.6686 17.9459 12.7107C17.9896 11.7508 18 11.4442 18 9C18 6.5558 17.9896 6.24923 17.9459 5.28933C17.9021 4.33139 17.75 3.6772 17.5275 3.10472C17.2974 2.51283 16.9898 2.01094 16.4894 1.51059C15.9891 1.01025 15.4872 0.702562 14.8953 0.4725C14.3228 0.250031 13.6686 0.097875 12.7107 0.0541406C11.7508 0.0104063 11.4442 0 9 0Z" class="fill-white group-hover:fill-[#1F2334] transition-colors duration-300" />
                </svg>
              </a>
              <!-- YouTube -->
              <a href="#" target="_blank" class="social-link group w-10 h-10 rounded-full bg-white/10 hover:bg-lime-300 flex items-center justify-center transition-all duration-300 overflow-hidden">
                <svg width="19" height="18" viewBox="0 0 19 18" fill="none" class="transition-colors duration-300">
                  <path d="M18.8099 6.02108C18.8099 6.02108 18.6246 4.6485 18.055 4.04417C17.3322 3.252 16.5227 3.24733 16.1515 3.20242C13.4924 3 9.50416 3 9.50416 3H9.49525C9.49525 3 5.50697 3 2.84852 3.20242C2.47731 3.24733 1.66837 3.252 0.944952 4.04417C0.375961 4.6485 0.190059 6.02108 0.190059 6.02108C0.190059 6.02108 0 7.63167 0 9.24225V10.7519C0 12.3637 0.190059 13.9737 0.190059 13.9737C0.190059 13.9737 0.375367 15.3457 0.944952 15.9488C1.66837 16.741 2.61688 16.7171 3.03976 16.7999C4.55964 16.9527 9.5 17 9.5 17C9.5 17 13.4924 16.993 16.1515 16.7929C16.5227 16.7462 17.3322 16.7416 18.055 15.9494C18.624 15.3462 18.8099 13.9742 18.8099 13.9742C18.8099 13.9742 19 12.3637 19 10.7525V9.24283C19 7.63167 18.8099 6.02108 18.8099 6.02108Z" class="fill-white group-hover:fill-[#1F2334] transition-colors duration-300" />
                  <path d="M7 6.5V13.5L12.8333 10L7 6.5Z" class="fill-[#1F2334] group-hover:fill-lime-300 transition-colors duration-300" />
                </svg>
              </a>
            </div>
          </div>

          <!-- Link columns -->
          <div>
            <h6 class="text-white font-semibold text-sm uppercase tracking-wide mb-5">{{ footerLinks.products.title }}</h6>
            <ul class="space-y-3">
              <li v-for="link in footerLinks.products.links" :key="link">
                <a href="#" class="text-white/50 hover:text-white hover:pl-1 text-sm transition-all duration-200">{{ link }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h6 class="text-white font-semibold text-sm uppercase tracking-wide mb-5">{{ footerLinks.whyChoose.title }}</h6>
            <ul class="space-y-3">
              <li v-for="link in footerLinks.whyChoose.links" :key="link">
                <a href="#" class="text-white/50 hover:text-white hover:pl-1 text-sm transition-all duration-200">{{ link }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h6 class="text-white font-semibold text-sm uppercase tracking-wide mb-5">{{ footerLinks.resources.title }}</h6>
            <ul class="space-y-3">
              <li v-for="link in footerLinks.resources.links" :key="link">
                <a href="#" class="text-white/50 hover:text-white hover:pl-1 text-sm transition-all duration-200">{{ link }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h6 class="text-white font-semibold text-sm uppercase tracking-wide mb-5">{{ footerLinks.company.title }}</h6>
            <ul class="space-y-3">
              <li v-for="link in footerLinks.company.links" :key="link">
                <a href="#" class="text-white/50 hover:text-white hover:pl-1 text-sm transition-all duration-200">{{ link }}</a>
              </li>
            </ul>
          </div>
        </div>

        <!-- Bottom bar -->
        <div class="border-t border-white/10 pt-8">
          <div class="flex flex-col md:flex-row items-center justify-between gap-6">
            <p class="text-white/50 text-sm">
              2023 <a href="#" class="hover:text-lime-300 transition-colors">Staco</a>. All rights reserved.
            </p>
            <ul class="flex items-center gap-6 text-sm">
              <li><a href="#" class="text-white/50 hover:text-white transition-colors duration-200">Terms and conditions</a></li>
              <li><a href="#" class="text-white/50 hover:text-white transition-colors duration-200">Cookies</a></li>
              <li><a href="#" class="text-white/50 hover:text-white transition-colors duration-200">Privacy policy</a></li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.social-link:hover svg {
  animation: icon-slide 0.35s ease-out;
}

@keyframes icon-slide {
  0% { transform: translateY(0); opacity: 1; }
  45% { transform: translateY(-100%); opacity: 0; }
  55% { transform: translateY(100%); opacity: 0; }
  100% { transform: translateY(0); opacity: 1; }
}
</style>
