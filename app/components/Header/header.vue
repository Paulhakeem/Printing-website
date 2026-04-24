<template>
  <div
    class="relative w-full mx-auto overflow-hidden bg-white dark:bg-gray-900"
  >
    <!-- Animated Background -->
    <div class="absolute inset-0 opacity-10">
      <div
        class="absolute top-0 left-0 w-96 h-96 bg-[#5cc6d0] rounded-full mix-blend-multiply filter blur-3xl animate-blob"
      ></div>
      <div
        class="absolute top-0 right-0 w-96 h-96 bg-purple-500 rounded-full mix-blend-multiply filter blur-3xl animate-blob animation-delay-2000"
      ></div>
      <div
        class="absolute bottom-0 left-1/2 w-96 h-96 bg-pink-500 rounded-full mix-blend-multiply filter blur-3xl animate-blob animation-delay-4000"
      ></div>
    </div>

    <!-- Slides wrapper -->
    <div
      class="flex transition-transform duration-700 ease-in-out"
      :style="{ transform: `translateX(-${currentIndex * 100}%)` }"
    >
      <div
        v-for="(slide, index) in slides"
        :key="index"
        class="w-full flex-shrink-0 h-[50vh] sm:h-[65vh] lg:h-[80vh] bg-center bg-cover relative overflow-hidden"
        :style="{ backgroundImage: `url(${slide.image})` }"
      >
        <!-- Gradient Overlay -->
        <div
          class="absolute inset-0 bg-gradient-to-r from-black/60 via-black/40 to-transparent"
        ></div>

        <!-- Content -->
        <div
          class="relative h-full w-full flex flex-col justify-center items-start text-left text-white px-4 sm:px-8 lg:px-16 max-w-7xl mx-auto"
        >
          <div class="space-y-6 animate-fade-in-up">
            <NuxtImg
              v-if="slide.src"
              :src="slide.src"
              alt="logo"
              class="mb-6 size-24 md:size-40 object-contain drop-shadow-lg"
            />
            <div>
              <h2
                class="text-4xl sm:text-5xl lg:text-7xl font-bold mb-4 text-white drop-shadow-lg leading-tight"
              >
                {{ slide.title }}
              </h2>
              <div class="h-1 w-20 gradient-primary rounded-full mb-6"></div>
            </div>
            <p
              class="text-lg sm:text-xl lg:text-2xl mb-8 max-w-2xl text-gray-100 font-light drop-shadow-md"
            >
              {{ slide.description }}
            </p>
            <a :href="slide.buttonLink" class="btn-primary inline-block w-fit">
              {{ slide.buttonText }}
            </a>
          </div>
        </div>
      </div>
    </div>

    <!-- Navigation dots -->
    <div class="absolute bottom-8 left-8 flex gap-3 z-20">
      <button
        v-for="(slide, index) in slides"
        :key="index"
        @click="currentIndex = index"
        :class="[
          'transition-all duration-300',
          currentIndex === index
            ? 'w-8 h-3 bg-[#5cc6d0]'
            : 'w-3 h-3 bg-white/50 hover:bg-white/75',
        ]"
        class="rounded-full"
      ></button>
    </div>

    <!-- Navigation arrows -->
    <button
      @click="previousSlide"
      class="absolute left-4 top-1/2 -translate-y-1/2 z-20 bg-white/20 hover:bg-white/40 text-white p-3 rounded-full transition-all duration-300 backdrop-blur-sm"
    >
      <Icon name="tabler:chevron-left" class="w-6 h-6" />
    </button>
    <button
      @click="nextSlide"
      class="absolute right-4 top-1/2 -translate-y-1/2 z-20 bg-white/20 hover:bg-white/40 text-white p-3 rounded-full transition-all duration-300 backdrop-blur-sm"
    >
      <Icon name="tabler:chevron-right" class="w-6 h-6" />
    </button>
  </div>
</template>

<script setup>
const slides = [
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

const currentIndex = ref(0);
let interval;

const nextSlide = () => {
  currentIndex.value = (currentIndex.value + 1) % slides.length;
};

const previousSlide = () => {
  currentIndex.value = (currentIndex.value - 1 + slides.length) % slides.length;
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
