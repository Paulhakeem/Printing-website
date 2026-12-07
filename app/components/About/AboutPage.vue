<template>
  <main
    class="bg-gradient-to-b from-gray-50 to-white dark:from-gray-800 dark:to-gray-900 py-16 lg:py-24"
  >
    <div class="max-w-7xl px-4 py-10 sm:px-6 lg:px-8 lg:py-14 mx-auto">
      <!-- Header -->
      <div class="text-center mb-16" data-aos="fade-up">
        <span
          class="inline-block px-4 py-2 bg-gradient-to-r from-[#5cc6d0]/20 to-purple-500/20 rounded-full text-[#5cc6d0] font-semibold text-sm mb-6"
        >
          OUR CAPABILITIES
        </span>
        <h2
          class="text-4xl md:text-5xl font-bold bg-gradient-to-r from-gray-900 via-[#5cc6d0] to-purple-600 bg-clip-text text-transparent dark:from-white dark:via-[#5cc6d0] dark:to-purple-400 mb-4"
        >
          What We Offer
        </h2>
        <p class="text-gray-600 dark:text-gray-300 text-lg max-w-2xl mx-auto">
          Comprehensive printing solutions tailored to every business need
        </p>
      </div>

      <!-- Grid -->
      <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8 md:gap-10">
        <!-- Service Card -->
        <div
          v-for="(item, index) in services"
          :key="index"
          data-aos="fade-up"
          :style="{ '--animation-delay': `${index * 0.1}s` }"
          class="relative group"
        >
          <div
            class="absolute inset-0 bg-gradient-to-r from-[#5cc6d0]/10 to-purple-500/10 rounded-2xl opacity-0 group-hover:opacity-100 transition-opacity duration-300"
          ></div>

          <div
            class="relative flex flex-col bg-white dark:bg-gray-800 shadow-lg dark:shadow-xl rounded-2xl p-8 hover:shadow-2xl transition-all duration-300 h-full border border-gray-200 dark:border-gray-700 hover:border-[#5cc6d0]/30"
          >
            <!-- Icon + Title -->
            <div class="flex items-start gap-4 mb-6">
              <div class="flex-shrink-0">
                <div
                  class="flex justify-center items-center w-16 h-16 rounded-xl bg-gradient-to-br from-[#5cc6d0]/20 to-purple-500/20 border border-[#5cc6d0]/30 group-hover:border-[#5cc6d0]/100 transition-colors"
                >
                  <Icon :name="item.icon" class="text-3xl text-[#5cc6d0]" />
                </div>
              </div>
              <div class="flex-1">
                <h3
                  class="text-lg font-bold text-gray-900 dark:text-white group-hover:text-[#5cc6d0] transition-colors"
                >
                  {{ item.title }}
                </h3>
              </div>
            </div>

            <!-- Description -->
            <p
              class="text-gray-600 dark:text-gray-300 leading-relaxed flex-1 mb-4 text-sm md:text-base"
            >
              {{ item.description }}
            </p>

            <!-- Arrow Link -->
            <div
              class="inline-flex items-center text-[#5cc6d0] font-semibold text-sm opacity-0 group-hover:opacity-100 transform translate-x-0 group-hover:translate-x-2 transition-all duration-300"
            >
              Learn More
              <Icon name="tabler:arrow-right" class="ml-2 text-lg" />
            </div>
          </div>
        </div>
        <!-- End Service Card -->
      </div>
    </div>
  </main>
</template>

<script setup>
const services = [
  {
    title: "Business Printing",
    description:
      "Essential office prints including business cards, letterheads, and envelopes to give your company a professional identity.",
    icon: "tabler:briefcase",
  },
  {
    title: "Marketing & Promotional",
    description:
      "Eye-catching promotional materials and marketing collateral designed to promote your products and attract customers.",
    icon: "tabler:megaphone",
  },
  {
    title: "Large Format Printing",
    description:
      "Big, bold, and impactful prints including banners, posters, and signage that grab attention instantly.",
    icon: "tabler:layout-distribute-horizontal",
  },
  {
    title: "Packaging & Labels",
    description:
      "Custom packaging and labels that enhance your brand identity and product appeal on shelves.",
    icon: "tabler:package",
  },
  {
    title: "Event Printing",
    description:
      "Professional prints for events including invitations, programs, and promotional materials for memorable occasions.",
    icon: "tabler:calendar-event",
  },
  {
    title: "Specialty Printing",
    description:
      "Unique, branded items and customized prints that give your business a distinctive personal touch.",
    icon: "tabler:sparkles",
  },
];
</script>

<style scoped>
[data-aos] {
  animation-delay: var(--animation-delay, 0s);
}
</style>
