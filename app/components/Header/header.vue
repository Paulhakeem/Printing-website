<template>
  <div
    class="relative w-full mx-auto overflow-hidden bg-white dark:bg-gray-900"
  >
    <!-- Animated Background -->
    <div class="absolute inset-0 opacity-5 sm:opacity-10">
      <div
        class="absolute top-0 left-0 w-40 h-40 sm:w-80 sm:h-80 lg:w-96 lg:h-96 bg-[#5cc6d0] rounded-full mix-blend-multiply filter blur-3xl animate-blob"
      ></div>
      <div
        class="absolute top-0 right-0 w-40 h-40 sm:w-80 sm:h-80 lg:w-96 lg:h-96 bg-purple-500 rounded-full mix-blend-multiply filter blur-3xl animate-blob animation-delay-2000"
      ></div>
      <div
        class="absolute bottom-0 left-1/2 w-40 h-40 sm:w-80 sm:h-80 lg:w-96 lg:h-96 bg-pink-500 rounded-full mix-blend-multiply filter blur-3xl animate-blob animation-delay-4000"
      ></div>
    </div>

    <!-- Slides wrapper -->
    <div
      class="flex ease-in-out"
      :class="{ 'transition-transform duration-700': !isResetting }"
      :style="{ transform: `translateX(-${currentIndex * 100}%)` }"
    >
      <div
        v-for="(slide, index) in slides"
        :key="index"
        class="w-full flex-shrink-0 h-screen min-h-[50vh] sm:min-h-[65vh] lg:min-h-[80vh] bg-center bg-cover relative overflow-hidden"
        :style="{ backgroundImage: `url(${slide.image})` }"
      >
        <!-- Gradient Overlay -->
        <div
          class="absolute inset-0 bg-gradient-to-r from-black/60 via-black/40 to-transparent"
        ></div>

        <!-- Content -->
        <div
          class="relative h-full w-full flex flex-col justify-center items-start text-left text-white px-3 sm:px-6 md:px-8 lg:px-16 py-4 sm:py-6 md:py-8 max-w-7xl mx-auto"
        >
          <div class="space-y-3 sm:space-y-4 md:space-y-6 animate-fade-in-up">
            <NuxtImg
              v-if="slide.src"
              :src="slide.src"
              alt="logo"
              class="mb-3 sm:mb-4 md:mb-6 size-24 sm:size-28 md:size-36 lg:size-40 object-contain drop-shadow-lg"
            />
            <div>
              <h2
                class="text-3xl sm:text-4xl md:text-5xl lg:text-7xl font-bold mb-2 sm:mb-3 md:mb-4 text-white drop-shadow-lg leading-tight"
              >
                {{ slide.title }}
              </h2>
              <div
                class="h-0.5 sm:h-1 w-12 sm:w-16 lg:w-20 gradient-primary rounded-full mb-3 sm:mb-4 md:mb-6"
              ></div>
            </div>
            <p
              class="text-sm sm:text-base md:text-lg lg:text-2xl mb-4 sm:mb-6 md:mb-8 max-w-sm sm:max-w-md md:max-w-xl lg:max-w-2xl text-gray-100 font-light drop-shadow-md"
            >
              {{ slide.description }}
            </p>
            <a
              :href="slide.buttonLink"
              class="btn-primary inline-block w-fit text-xs sm:text-sm md:text-base"
            >
              {{ slide.buttonText }}
            </a>
          </div>
        </div>
      </div>
    </div>

    <!-- Navigation dots -->
    <div
      class="absolute bottom-3 sm:bottom-4 md:bottom-6 lg:bottom-8 left-3 sm:left-4 md:left-6 lg:left-8 flex gap-1.5 sm:gap-2 md:gap-3 z-20"
    >
      <button
        v-for="(slide, index) in slidesData"
        :key="index"
        @click="currentIndex = index"
        :class="[
          'transition-all duration-300',
          currentIndex % slidesData.length === index
            ? 'w-6 sm:w-7 md:w-8 h-2 sm:h-2.5 md:h-3 bg-[#5cc6d0]'
            : 'w-2 sm:w-2.5 md:w-3 h-2 sm:h-2.5 md:h-3 bg-white/50 hover:bg-white/75',
        ]"
        class="rounded-full"
        :aria-label="`Go to slide ${index + 1}`"
      ></button>
    </div>

    <!-- Navigation arrows -->
    <button
      @click="previousSlide"
      class="absolute left-2 sm:left-3 md:left-4 top-1/2 -translate-y-1/2 z-20 bg-white/20 hover:bg-white/40 text-white p-1.5 sm:p-2 md:p-3 rounded-full transition-all duration-300 backdrop-blur-sm"
      aria-label="Previous slide"
    >
      <Icon
        name="tabler:chevron-left"
        class="w-4 sm:w-5 md:w-6 h-4 sm:h-5 md:h-6"
      />
    </button>
    <button
      @click="nextSlide"
      class="absolute right-2 sm:right-3 md:right-4 top-1/2 -translate-y-1/2 z-20 bg-white/20 hover:bg-white/40 text-white p-1.5 sm:p-2 md:p-3 rounded-full transition-all duration-300 backdrop-blur-sm"
      aria-label="Next slide"
    >
      <Icon
        name="tabler:chevron-right"
        class="w-4 sm:w-5 md:w-6 h-4 sm:h-5 md:h-6"
      />
    </button>
  </div>
</template>

<script setup>
const slidesData = [
  {
    image: "/images/logo2.jpg",
    src: "/logo/logo.png",
    title: "Logo Printing",
    description:
      "Professional logo printing services to elevate your brand identity",
    buttonText: "Get Started",
    buttonLink: "/contacts",
  },
  {
    image: "/images/large_format_printer.jpg",
    src: "/logo/logo.png",
    title: "Large Format Printing",
    description:
      "High-quality large format printing for banners, posters, and displays",
    buttonText: "Get Started",
    buttonLink: "/contacts",
  },
  {
    image: "/images/label_printer.jpeg",
    src: "/logo/logo.png",
    title: "Labels & Stickers",
    description:
      "Custom labels and stickers designed to make your brand stand out",
    buttonText: "Get Started",
    buttonLink: "/contacts",
  },
  {
    image: "/images/t-shirt_printer.jpg",
    src: "/logo/logo.png",
    title: "T-shirts & Bags Printing",
    description:
      "Premium custom apparel and merchandise printing for any occasion",
    buttonText: "Get Started",
    buttonLink: "/contacts",
  },
];

// Create infinite carousel by adding first slide at the end
const slides = computed(() => [...slidesData, slidesData[0]]);

const currentIndex = ref(0);
const isResetting = ref(false);
let interval;

const nextSlide = () => {
  currentIndex.value++;
  // When reaching the cloned slide, instantly reset without showing other slides
  if (currentIndex.value === slides.value.length - 1) {
    setTimeout(() => {
      isResetting.value = true;
      // Use requestAnimationFrame to ensure the no-transition state is applied before the reset
      requestAnimationFrame(() => {
        currentIndex.value = 0;
        requestAnimationFrame(() => {
          isResetting.value = false;
        });
      });
    }, 700); // Match the slide transition duration
  }
};

const previousSlide = () => {
  if (currentIndex.value === 0) {
    currentIndex.value = slidesData.length - 1;
  } else {
    currentIndex.value--;
  }
};

onMounted(() => {
  interval = setInterval(() => {
    nextSlide();
  }, 4000);
});

onUnmounted(() => {
  clearInterval(interval);
});
</script>

<style scoped>
@keyframes animate-fade-in-up {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in-up {
  animation: animate-fade-in-up 0.6s ease-out;
}

@keyframes animate-blob {
  0%,
  100% {
    transform: translate(0, 0) scale(1);
  }
  33% {
    transform: translate(30px, -50px) scale(1.1);
  }
  66% {
    transform: translate(-20px, 20px) scale(0.9);
  }
}

.animate-blob {
  animation: animate-blob 7s infinite;
}

.animation-delay-2000 {
  animation-delay: 2s;
}

.animation-delay-4000 {
  animation-delay: 4s;
}
</style>
