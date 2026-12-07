<template>
  <!-- Statistics Section -->
  <main
    class="bg-gradient-to-r from-gray-900 via-[#1a3a3a] to-gray-900 dark:from-gray-950 dark:via-[#0f2f2f] dark:to-gray-950 py-16 lg:py-24 relative overflow-hidden"
  >
    <!-- Animated Background -->
    <div class="absolute inset-0 opacity-10">
      <div
        class="absolute top-0 left-0 w-96 h-96 bg-[#5cc6d0] rounded-full mix-blend-multiply filter blur-3xl"
      ></div>
      <div
        class="absolute bottom-0 right-0 w-96 h-96 bg-purple-500 rounded-full mix-blend-multiply filter blur-3xl"
      ></div>
    </div>

    <div class="relative max-w-7xl px-4 py-5 sm:px-6 lg:px-8 lg:py-14 mx-auto">
      <!-- Header -->
      <div class="text-center mb-16" data-aos="fade-up">
        <h2 class="text-4xl md:text-5xl font-bold text-white mb-4">
          By The Numbers
        </h2>
        <p class="text-gray-300 text-lg max-w-2xl mx-auto">
          See why thousands of businesses trust us for their printing needs
        </p>
      </div>

      <!-- Grid -->
      <div class="grid gap-8 grid-cols-1 sm:gap-12 md:grid-cols-3 lg:gap-12">
        <!-- Stat Card -->
        <div
          data-aos="fade-up"
          v-for="(stat, index) in stats"
          :key="index"
          class="relative group"
          :style="{ '--animation-delay': `${index * 0.1}s` }"
        >
          <div
            class="absolute inset-0 bg-gradient-to-r from-[#5cc6d0]/20 to-purple-500/20 rounded-2xl opacity-0 group-hover:opacity-100 transition-opacity duration-300"
          ></div>

          <div
            class="relative bg-white/5 backdrop-blur-sm border border-white/10 rounded-2xl p-8 hover:border-[#5cc6d0]/50 transition-all duration-300 text-center"
          >
            <div
              class="mb-6 inline-flex items-center justify-center w-16 h-16 rounded-xl bg-gradient-to-br from-[#5cc6d0]/30 to-purple-500/30 border border-[#5cc6d0]/50"
            >
              <Icon :name="stat.icon" class="text-3xl text-[#5cc6d0]" />
            </div>

            <p
              class="text-5xl sm:text-6xl font-bold bg-gradient-to-r from-[#5cc6d0] to-purple-400 bg-clip-text text-transparent mb-3"
            >
              {{ stat.displayValue }}
            </p>

            <h4 class="text-xl font-semibold text-white mb-2">
              {{ stat.label }}
            </h4>

            <p class="text-gray-400 text-sm">
              {{ stat.description }}
            </p>
          </div>
        </div>
        <!-- End Stat Card -->
      </div>
    </div>
  </main>
</template>

<script setup>
import { ref, onMounted } from "vue";

const stats = ref([
  {
    label: "Accuracy Rate",
    value: 99,
    suffix: "%",
    description: "in fulfilling orders",
    displayValue: "0%",
    icon: "tabler:target",
  },
  {
    label: "Happy Clients",
    value: 2500,
    suffix: "+",
    description: "partner with us",
    displayValue: "0+",
    icon: "tabler:users",
  },
  {
    label: "Success Rate",
    value: 98,
    suffix: "%",
    description: "customer satisfaction",
    displayValue: "0%",
    icon: "tabler:star-filled",
  },
]);

// Count-up animation
const animateValue = (obj, start, end, duration, suffix = "") => {
  let startTimestamp = null;
  const step = (timestamp) => {
    if (!startTimestamp) startTimestamp = timestamp;
    const progress = Math.min((timestamp - startTimestamp) / duration, 1);
    const value = start + (end - start) * progress;
    obj.displayValue =
      end % 1 !== 0 ? value.toFixed(0) + suffix : Math.floor(value) + suffix;
    if (progress < 1) {
      requestAnimationFrame(step);
    }
  };
  requestAnimationFrame(step);
};

onMounted(() => {
  stats.value.forEach((stat) => {
    animateValue(stat, 0, stat.value, 2000, stat.suffix);
  });
});
</script>

<style scoped>
[data-aos] {
  animation-delay: var(--animation-delay, 0s);
}
</style>
