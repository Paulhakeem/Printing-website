<template>
  <main
    class="bg-gradient-to-b from-white via-gray-50 to-white dark:from-gray-900 dark:via-gray-800 dark:to-gray-900 py-16 lg:py-24"
  >
    <!-- Container -->
    <div class="max-w-7xl px-4 py-10 sm:px-6 lg:px-8 lg:py-14 mx-auto">
      <!-- Header -->
      <div class="mb-16 text-center" data-aos="fade-up">
        <span
          class="inline-block px-4 py-2 bg-gradient-to-r from-[#5cc6d0]/20 to-purple-500/20 rounded-full text-[#5cc6d0] font-semibold text-sm mb-4"
        >
          OUR SERVICES
        </span>
        <h2
          class="text-4xl md:text-5xl font-bold bg-gradient-to-r from-gray-900 via-[#5cc6d0] to-purple-600 bg-clip-text text-transparent dark:from-white dark:via-[#5cc6d0] dark:to-purple-400 mb-4"
        >
          Professional Printing Solutions
        </h2>
        <p class="text-gray-600 dark:text-gray-300 text-lg max-w-2xl mx-auto">
          We offer comprehensive printing and branding services tailored to
          elevate your business
        </p>
      </div>

      <!-- Grid -->
      <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6 lg:gap-8">
        <!-- Service Card -->
        <NuxtLink
          to="/Services"
          v-for="(item, index) in services"
          :key="index"
          data-aos="fade-up"
          :style="{ '--animation-delay': `${index * 0.1}s` }"
          class="group relative overflow-hidden"
        >
          <div
            class="absolute inset-0 bg-gradient-to-br from-[#5cc6d0]/5 to-purple-500/5 opacity-0 group-hover:opacity-100 transition-opacity duration-300"
          ></div>

          <div
            class="relative bg-white dark:bg-gray-800 rounded-2xl p-8 shadow-lg hover:shadow-2xl transition-all duration-300 h-full border border-gray-100 dark:border-gray-700 group-hover:border-[#5cc6d0]/30"
          >
            <!-- Icon -->
            <div
              class="mb-6 inline-flex p-3 bg-gradient-to-br from-[#5cc6d0]/10 to-purple-500/10 rounded-xl group-hover:scale-110 transition-transform duration-300"
            >
              <Icon :name="item.icon" class="text-3xl text-[#5cc6d0]" />
            </div>

            <!-- Title -->
            <h3
              class="text-xl font-bold text-gray-900 dark:text-white mb-4 group-hover:text-[#5cc6d0] transition-colors"
            >
              {{ item.title }}
            </h3>

            <!-- Service List -->
            <ul class="space-y-3">
              <li
                v-for="(service, idx) in item.type"
                :key="idx"
                class="flex items-start gap-3"
              >
                <div class="flex-shrink-0 mt-1">
                  <Icon :name="service.icon" class="text-[#5cc6d0] text-lg" />
                </div>
                <p
                  class="text-gray-600 dark:text-gray-300 group-hover:text-gray-900 dark:group-hover:text-white transition-colors text-sm"
                >
                  {{ service.name }}
                </p>
              </li>
            </ul>

            <!-- Arrow -->
            <div
              class="mt-6 flex items-center text-[#5cc6d0] font-semibold text-sm opacity-0 group-hover:opacity-100 transform translate-x-0 group-hover:translate-x-2 transition-all duration-300"
            >
              Explore More
              <Icon name="tabler:arrow-right" class="ml-2 text-lg" />
            </div>
          </div>
        </NuxtLink>
        <!-- End Service Card -->
      </div>
    </div>
  </main>
</template>

<script setup>
const { services } = servicesFunc();
</script>

<style scoped>
[data-aos] {
  animation-delay: var(--animation-delay, 0s);
}
</style>
