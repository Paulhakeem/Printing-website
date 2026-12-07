<template>
  <div
    class="bg-gradient-to-b from-white via-gray-50 to-white dark:from-gray-900 dark:via-gray-800 dark:to-gray-900 py-16 lg:py-24"
  >
    <!-- Container -->
    <div class="max-w-7xl pt-14 mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Grid -->
      <div
        class="grid md:grid-cols-2 gap-8 md:gap-12 xl:gap-20 md:items-center"
      >
        <!-- Content -->
        <div data-aos="fade-right">
          <span
            class="inline-block px-4 py-2 bg-gradient-to-r from-[#5cc6d0]/20 to-purple-500/20 rounded-full text-[#5cc6d0] font-semibold text-sm mb-6"
          >
            WHY CHOOSE US
          </span>
          <h1 class="block text-3xl md:text-4xl lg:text-5xl font-bold mb-6">
            Why Choose
            <span
              class="bg-gradient-to-r from-[#5cc6d0] to-purple-600 bg-clip-text text-transparent"
            >
              Our Printing Services
            </span>
          </h1>
          <p
            class="mt-4 text-lg text-gray-700 dark:text-gray-300 leading-relaxed mb-6"
          >
            Our dedicated staff makes it easy for you to create a unique design
            that will impress your clients and make you stand out from the
            crowd. We use the latest technology and highest quality materials to
            ensure that your prints look amazing and last a long time.
          </p>

          <!-- Review Section -->
          <div
            class="mt-8 lg:mt-12 p-8 bg-white dark:bg-gray-800 rounded-2xl border border-gray-200 dark:border-gray-700 shadow-lg hover:shadow-xl transition-shadow"
          >
            <div data-aos="fade-up" class="flex gap-x-1 mb-4">
              <Icon name="tabler:star-filled" class="size-6 text-[#5cc6d0]" />
              <Icon name="tabler:star-filled" class="size-6 text-[#5cc6d0]" />
              <Icon name="tabler:star-filled" class="size-6 text-[#5cc6d0]" />
              <Icon name="tabler:star-filled" class="size-6 text-[#5cc6d0]" />
              <Icon name="tabler:star-filled" class="size-6 text-[#5cc6d0]" />
            </div>
            <p
              data-aos="fade-up"
              class="text-lg font-semibold text-gray-900 dark:text-white"
            >
              <span class="text-[#5cc6d0]">4.8</span> / 5 - Based on
              <span class="text-[#5cc6d0]">1,000+</span> customer reviews
            </p>
            <p
              data-aos="fade-up"
              class="mt-3 text-gray-600 dark:text-gray-300 text-sm"
            >
              "Exceptional quality and outstanding customer service. Highly
              recommended!"
            </p>
          </div>
        </div>

        <!-- Image -->
        <div data-aos="fade-left" class="relative">
          <div
            class="absolute inset-0 bg-gradient-to-br from-[#5cc6d0]/20 to-purple-500/20 rounded-3xl transform -rotate-3 scale-105"
          ></div>
          <NuxtImg
            class="w-full rounded-3xl object-cover relative shadow-2xl hover:shadow-2xl transition-shadow duration-300"
            src="/images/printer.jpg"
            alt="printing machine"
          />
          <!-- Floating Badge -->
          <div
            class="absolute -bottom-6 -right-6 bg-gradient-to-r from-[#5cc6d0] to-purple-500 text-white px-6 py-4 rounded-2xl shadow-xl"
          >
            <p class="font-bold text-lg">25+ Years</p>
            <p class="text-sm">Industry Experience</p>
          </div>
        </div>
      </div>

      <!-- Key Features -->
      <div class="mt-20 grid grid-cols-1 md:grid-cols-3 gap-8">
        <!-- Feature Card 1 -->
        <div data-aos="fade-up" class="relative group">
          <div
            class="absolute inset-0 bg-gradient-to-r from-[#5cc6d0]/10 to-purple-500/10 rounded-2xl opacity-0 group-hover:opacity-100 transition-opacity duration-300"
          ></div>
          <div
            class="relative bg-white dark:bg-gray-800 p-8 rounded-2xl border border-gray-200 dark:border-gray-700 hover:border-[#5cc6d0]/30 transition-all duration-300"
          >
            <div
              class="mb-6 inline-flex p-4 bg-gradient-to-br from-[#5cc6d0]/20 to-purple-500/20 rounded-xl"
            >
              <Icon name="tabler:award" class="text-4xl text-[#5cc6d0]" />
            </div>
            <h3 class="text-xl font-bold text-gray-900 dark:text-white mb-3">
              Premium Quality
            </h3>
            <p class="text-gray-600 dark:text-gray-300">
              We use only the best materials and cutting-edge technology to
              ensure superior print quality every time.
            </p>
          </div>
        </div>

        <!-- Feature Card 2 -->
        <div
          data-aos="fade-up"
          class="relative group"
          style="animation-delay: 0.1s"
        >
          <div
            class="absolute inset-0 bg-gradient-to-r from-[#5cc6d0]/10 to-purple-500/10 rounded-2xl opacity-0 group-hover:opacity-100 transition-opacity duration-300"
          ></div>
          <div
            class="relative bg-white dark:bg-gray-800 p-8 rounded-2xl border border-gray-200 dark:border-gray-700 hover:border-[#5cc6d0]/30 transition-all duration-300"
          >
            <div
              class="mb-6 inline-flex p-4 bg-gradient-to-br from-[#5cc6d0]/20 to-purple-500/20 rounded-xl"
            >
              <Icon name="tabler:clock" class="text-4xl text-[#5cc6d0]" />
            </div>
            <h3 class="text-xl font-bold text-gray-900 dark:text-white mb-3">
              Fast Turnaround
            </h3>
            <p class="text-gray-600 dark:text-gray-300">
              Quick delivery without compromising on quality. We meet tight
              deadlines consistently.
            </p>
          </div>
        </div>

        <!-- Feature Card 3 -->
        <div
          data-aos="fade-up"
          class="relative group"
          style="animation-delay: 0.2s"
        >
          <div
            class="absolute inset-0 bg-gradient-to-r from-[#5cc6d0]/10 to-purple-500/10 rounded-2xl opacity-0 group-hover:opacity-100 transition-opacity duration-300"
          ></div>
          <div
            class="relative bg-white dark:bg-gray-800 p-8 rounded-2xl border border-gray-200 dark:border-gray-700 hover:border-[#5cc6d0]/30 transition-all duration-300"
          >
            <div
              class="mb-6 inline-flex p-4 bg-gradient-to-br from-[#5cc6d0]/20 to-purple-500/20 rounded-xl"
            >
              <Icon name="tabler:headset" class="text-4xl text-[#5cc6d0]" />
            </div>
            <h3 class="text-xl font-bold text-gray-900 dark:text-white mb-3">
              Expert Support
            </h3>
            <p class="text-gray-600 dark:text-gray-300">
              Our experienced team is always ready to help you with design
              advice and technical guidance.
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
// Component setup
</script>

<style scoped></style>
