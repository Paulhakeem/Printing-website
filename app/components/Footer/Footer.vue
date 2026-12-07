<template>
  <!-- ========== FOOTER ========== -->
  <footer
    class="bg-gradient-to-br from-gray-900 via-gray-800 to-black dark:from-gray-950 dark:via-gray-900 dark:to-black text-white relative overflow-hidden"
  >
    <!-- Animated Background -->
    <div class="absolute inset-0 opacity-5">
      <div
        class="absolute top-0 left-0 w-96 h-96 bg-[#5cc6d0] rounded-full mix-blend-multiply filter blur-3xl"
      ></div>
      <div
        class="absolute bottom-0 right-0 w-96 h-96 bg-purple-500 rounded-full mix-blend-multiply filter blur-3xl"
      ></div>
    </div>

    <div class="relative">
      <!-- Main Footer Content -->
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 lg:py-20">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          <!-- Brand Section -->
          <div data-aos="fade-up" class="md:col-span-1">
            <div class="mb-6">
              <h3
                class="text-2xl font-bold bg-gradient-to-r from-[#5cc6d0] to-purple-400 bg-clip-text text-transparent mb-3"
              >
                PrintHub
              </h3>
              <p class="text-gray-400 text-sm leading-relaxed">
                Your trusted partner for premium printing and branding
                solutions.
              </p>
            </div>
            <!-- Social Links -->
            <div class="flex gap-4">
              <a
                href="#"
                class="w-10 h-10 flex items-center justify-center rounded-lg bg-white/10 hover:bg-gradient-to-r hover:from-[#5cc6d0] hover:to-purple-500 text-gray-400 hover:text-white transition-all duration-300"
              >
                <Icon name="tabler:brand-twitter" class="text-lg" />
              </a>
              <a
                href="#"
                class="w-10 h-10 flex items-center justify-center rounded-lg bg-white/10 hover:bg-gradient-to-r hover:from-[#5cc6d0] hover:to-purple-500 text-gray-400 hover:text-white transition-all duration-300"
              >
                <Icon name="tabler:brand-instagram" class="text-lg" />
              </a>
              <a
                href="#"
                class="w-10 h-10 flex items-center justify-center rounded-lg bg-white/10 hover:bg-gradient-to-r hover:from-[#5cc6d0] hover:to-purple-500 text-gray-400 hover:text-white transition-all duration-300"
              >
                <Icon name="tabler:brand-tiktok" class="text-lg" />
              </a>
              <a
                href="#"
                class="w-10 h-10 flex items-center justify-center rounded-lg bg-white/10 hover:bg-gradient-to-r hover:from-[#5cc6d0] hover:to-purple-500 text-gray-400 hover:text-white transition-all duration-300"
              >
                <Icon name="tabler:brand-linkedin" class="text-lg" />
              </a>
            </div>
          </div>

          <!-- Quick Links -->
          <div data-aos="fade-up">
            <h4 class="text-lg font-semibold text-white mb-6">Quick Links</h4>
            <ul class="space-y-3">
              <li>
                <NuxtLink
                  to="/"
                  class="text-gray-400 hover:text-[#5cc6d0] transition-colors duration-300 flex items-center gap-2"
                >
                  <Icon name="tabler:chevron-right" class="text-sm" />
                  Home
                </NuxtLink>
              </li>
              <li>
                <NuxtLink
                  to="/Services"
                  class="text-gray-400 hover:text-[#5cc6d0] transition-colors duration-300 flex items-center gap-2"
                >
                  <Icon name="tabler:chevron-right" class="text-sm" />
                  Services
                </NuxtLink>
              </li>
              <li>
                <NuxtLink
                  to="/about"
                  class="text-gray-400 hover:text-[#5cc6d0] transition-colors duration-300 flex items-center gap-2"
                >
                  <Icon name="tabler:chevron-right" class="text-sm" />
                  About
                </NuxtLink>
              </li>
              <li>
                <NuxtLink
                  to="/contacts"
                  class="text-gray-400 hover:text-[#5cc6d0] transition-colors duration-300 flex items-center gap-2"
                >
                  <Icon name="tabler:chevron-right" class="text-sm" />
                  Contact
                </NuxtLink>
              </li>
            </ul>
          </div>

          <!-- Services -->
          <div data-aos="fade-up">
            <h4 class="text-lg font-semibold text-white mb-6">Services</h4>
            <ul class="space-y-3">
              <li>
                <a
                  href="#"
                  class="text-gray-400 hover:text-[#5cc6d0] transition-colors duration-300 flex items-center gap-2"
                >
                  <Icon name="tabler:chevron-right" class="text-sm" />
                  Logo Printing
                </a>
              </li>
              <li>
                <a
                  href="#"
                  class="text-gray-400 hover:text-[#5cc6d0] transition-colors duration-300 flex items-center gap-2"
                >
                  <Icon name="tabler:chevron-right" class="text-sm" />
                  Large Format
                </a>
              </li>
              <li>
                <a
                  href="#"
                  class="text-gray-400 hover:text-[#5cc6d0] transition-colors duration-300 flex items-center gap-2"
                >
                  <Icon name="tabler:chevron-right" class="text-sm" />
                  Labels & Stickers
                </a>
              </li>
              <li>
                <a
                  href="#"
                  class="text-gray-400 hover:text-[#5cc6d0] transition-colors duration-300 flex items-center gap-2"
                >
                  <Icon name="tabler:chevron-right" class="text-sm" />
                  Apparel Printing
                </a>
              </li>
            </ul>
          </div>

          <!-- Contact Info -->
          <div data-aos="fade-up">
            <h4 class="text-lg font-semibold text-white mb-6">Get In Touch</h4>
            <ul class="space-y-4">
              <li class="flex items-start gap-3">
                <Icon
                  name="tabler:map-pin"
                  class="text-[#5cc6d0] text-lg mt-1 flex-shrink-0"
                />
                <p class="text-gray-400 text-sm">
                  Mombasa, Tononoka<br />
                  Wajir Road, Moons
                </p>
              </li>
              <li class="flex items-start gap-3">
                <Icon
                  name="tabler:phone"
                  class="text-[#5cc6d0] text-lg mt-1 flex-shrink-0"
                />
                <a
                  href="tel:+254719283858"
                  class="text-gray-400 hover:text-[#5cc6d0] transition-colors text-sm"
                >
                  +254 719 283 858
                </a>
              </li>
              <li class="flex items-start gap-3">
                <Icon
                  name="tabler:mail"
                  class="text-[#5cc6d0] text-lg mt-1 flex-shrink-0"
                />
                <a
                  href="mailto:skywork021@gmail.com"
                  class="text-gray-400 hover:text-[#5cc6d0] transition-colors text-sm"
                >
                  skywork021@gmail.com
                </a>
              </li>
            </ul>
          </div>
        </div>

        <!-- Divider -->
        <div
          class="h-px bg-gradient-to-r from-transparent via-gray-700 to-transparent my-12"
        ></div>

        <!-- Bottom Footer -->
        <div
          class="flex flex-col md:flex-row justify-between items-center gap-6"
        >
          <div class="text-gray-400 text-sm">
            <p>&copy; 2025 PrintHub. All rights reserved.</p>
          </div>

          <!-- Footer Links -->
          <ul class="flex flex-wrap gap-6 justify-center md:justify-end">
            <li>
              <a
                href="#"
                class="text-gray-400 hover:text-[#5cc6d0] transition-colors text-sm"
              >
                Privacy Policy
              </a>
            </li>
            <li>
              <a
                href="#"
                class="text-gray-400 hover:text-[#5cc6d0] transition-colors text-sm"
              >
                Terms of Service
              </a>
            </li>
            <li>
              <a
                href="#"
                class="text-gray-400 hover:text-[#5cc6d0] transition-colors text-sm"
              >
                Cookie Policy
              </a>
            </li>
            <li>
              <a
                href="#"
                class="text-gray-400 hover:text-[#5cc6d0] transition-colors text-sm"
              >
                Sitemap
              </a>
            </li>
          </ul>
        </div>
      </div>

      <!-- Back to Top Button -->
      <button
        @click="scrollToTop"
        class="fixed bottom-8 right-8 w-12 h-12 flex items-center justify-center rounded-full bg-gradient-to-r from-[#5cc6d0] to-purple-500 text-white shadow-lg hover:shadow-xl opacity-0 hover:opacity-100 transform translate-y-20 hover:translate-y-0 transition-all duration-300 z-40"
        :class="{ 'opacity-100 translate-y-0': showScrollButton }"
      >
        <Icon name="tabler:arrow-up" class="text-lg" />
      </button>
    </div>
  </footer>
  <!-- ========== END FOOTER ========== -->
</template>

<script setup>
const showScrollButton = ref(false);

const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: "smooth" });
};

onMounted(() => {
  window.addEventListener("scroll", () => {
    showScrollButton.value = window.scrollY > 400;
  });
});

onUnmounted(() => {
  window.removeEventListener("scroll", () => {});
});
</script>
<style lang="scss" scoped></style>
