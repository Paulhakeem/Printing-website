<template>
  <main class="bg-white dark:bg-gray-950">
    <!-- Video hero -->
    <section
      class="relative flex min-h-[92svh] w-full items-center overflow-hidden bg-gray-900"
    >
      <!-- Poster / fallback background -->
      <div
        class="absolute inset-0 bg-cover bg-center"
        style="background-image: url('/images/big_machine.jpg')"
        aria-hidden="true"
      ></div>

      <!-- Background video -->
      <video
        ref="videoRef"
        class="absolute inset-0 h-full w-full object-cover transition-opacity duration-700"
        :class="videoReady ? 'opacity-100' : 'opacity-0'"
        :autoplay="!reducedMotion"
        loop
        muted
        playsinline
        preload="auto"
        poster="/images/big_machine.jpg"
        aria-label="Behind the scenes of our printing work"
        @loadeddata="videoReady = true"
        @play="isPlaying = true"
        @pause="isPlaying = false"
        @error="videoReady = false"
      >
        <source src="/videos/video4.mp4" type="video/mp4" />
      </video>

      <!-- Readability overlays -->
      <div
        class="absolute inset-0 bg-gradient-to-t from-black/85 via-black/45 to-black/30"
      ></div>
      <div
        class="absolute inset-0 bg-gradient-to-r from-black/70 via-black/20 to-transparent"
      ></div>

      <!-- Content -->
      <div
        class="relative z-10 mx-auto w-full max-w-7xl px-5 py-24 sm:px-8 lg:px-12"
      >
        <div class="max-w-2xl text-white" data-aos="fade-up">
          <span
            class="inline-flex items-center gap-2 rounded-full border border-white/20 bg-white/10 px-4 py-1.5 text-xs font-semibold uppercase tracking-[0.16em] text-white/90 backdrop-blur-sm"
          >
            <Icon
              name="material-symbols:play-circle-rounded"
              class="h-4 w-4 text-[#7fd7df]"
            />
            Videos &amp; Images
          </span>

          <h1
            class="mt-6 text-[clamp(2.2rem,6vw,4.5rem)] font-bold leading-[1.05] tracking-tight drop-shadow-lg"
          >
            See our craft
            <span
              class="bg-gradient-to-r from-[#8fe3ea] via-[#7fd7df] to-[#c4a7ff] bg-clip-text text-transparent"
            >
              in motion
            </span>
          </h1>

          <p
            class="mt-5 max-w-xl text-base leading-relaxed text-white/85 drop-shadow sm:text-lg"
          >
            A behind-the-scenes look at the printing, branding and design work
            we deliver for businesses every day — from large-format installations
            to custom apparel and packaging.
          </p>

          <div class="mt-8 flex flex-wrap items-center gap-3 sm:gap-4">
            <NuxtLink
              to="/Services"
              class="btn-primary inline-flex items-center gap-2 text-sm sm:text-base"
            >
              Explore Services
              <Icon
                name="material-symbols:arrow-right-alt-rounded"
                class="h-5 w-5"
              />
            </NuxtLink>
            <NuxtLink
              to="/contacts"
              class="inline-flex items-center gap-2 rounded-lg border border-white/50 bg-white/5 px-5 py-3 text-sm font-semibold text-white backdrop-blur-sm transition hover:bg-white hover:text-gray-900 active:scale-95 sm:text-base"
            >
              Start a Project
            </NuxtLink>
          </div>
        </div>
      </div>

      <!-- Video controls -->
      <div
        class="absolute bottom-4 right-4 z-20 flex items-center gap-2 sm:bottom-6 sm:right-6"
      >
        <button
          type="button"
          :aria-label="isMuted ? 'Unmute background video' : 'Mute background video'"
          class="flex h-11 w-11 items-center justify-center rounded-full border border-white/25 bg-black/30 text-white backdrop-blur-md transition hover:bg-black/50"
          @click="toggleMute"
        >
          <Icon
            :name="isMuted ? 'material-symbols:volume-off' : 'material-symbols:volume-up'"
            class="h-5 w-5"
          />
        </button>
        <button
          type="button"
          :aria-label="isPlaying ? 'Pause background video' : 'Play background video'"
          class="flex h-11 w-11 items-center justify-center rounded-full border border-white/25 bg-black/30 text-white backdrop-blur-md transition hover:bg-black/50"
          @click="togglePlay"
        >
          <Icon
            :name="isPlaying ? 'material-symbols:pause-rounded' : 'material-symbols:play-arrow-rounded'"
            class="h-5 w-5"
          />
        </button>
      </div>

      <!-- Scroll cue -->
      <a
        href="#gallery"
        class="group absolute bottom-6 left-1/2 z-20 hidden -translate-x-1/2 flex-col items-center gap-1 text-xs font-medium uppercase tracking-[0.2em] text-white/70 transition hover:text-white sm:flex"
      >
        Scroll to gallery
        <Icon
          name="material-symbols:keyboard-arrow-down-rounded"
          class="h-5 w-5 animate-bounce"
        />
      </a>
    </section>

    <!-- Gallery -->
    <section
      id="gallery"
      class="relative scroll-mt-24 overflow-hidden bg-gradient-to-b from-white via-gray-50 to-white py-16 dark:from-gray-950 dark:via-gray-900 dark:to-gray-950 sm:py-20 lg:py-24"
    >
      <div
        class="pointer-events-none absolute -left-32 top-24 h-72 w-72 rounded-full bg-[#5cc6d0]/10 blur-3xl"
        aria-hidden="true"
      ></div>
      <div
        class="pointer-events-none absolute -right-32 bottom-24 h-72 w-72 rounded-full bg-purple-500/10 blur-3xl"
        aria-hidden="true"
      ></div>

      <div class="relative mx-auto max-w-7xl px-5 sm:px-8 lg:px-12">
        <div class="mb-10 text-center sm:mb-14" data-aos="fade-up">
          <span
            class="inline-block rounded-full bg-gradient-to-r from-[#5cc6d0]/20 to-purple-500/20 px-4 py-2 text-sm font-semibold text-[#2b9aa2] dark:text-[#7fd7df]"
          >
            Portfolio
          </span>
          <h2
            class="mt-4 text-3xl font-bold tracking-tight text-gray-900 dark:text-white sm:text-4xl md:text-5xl"
          >
            Recent projects we're proud of
          </h2>
          <p
            class="mx-auto mt-4 max-w-2xl text-base text-gray-600 dark:text-gray-300 sm:text-lg"
          >
            Browse a selection of our favourite printing, packaging, signage and
            branding work. Tap any image to view it in detail.
          </p>
        </div>

        <ImagesVideos data-aos="fade-up" />
      </div>
    </section>

    <!-- Closing CTA -->
    <section class="bg-white pb-20 dark:bg-gray-950">
      <div class="mx-auto max-w-7xl px-5 sm:px-8 lg:px-12">
        <div
          class="relative overflow-hidden rounded-3xl bg-gradient-to-r from-[#5cc6d0] to-[#7b6cf6] p-8 text-white sm:p-12"
        >
          <div
            class="pointer-events-none absolute -right-10 -top-10 h-40 w-40 rounded-full bg-white/15 blur-2xl"
            aria-hidden="true"
          ></div>
          <div
            class="relative flex flex-col items-start gap-5 sm:flex-row sm:items-center sm:justify-between"
          >
            <div>
              <h3 class="text-2xl font-bold sm:text-3xl">
                Have a project in mind?
              </h3>
              <p class="mt-2 max-w-xl text-white/90">
                Tell us what you're planning and we'll help you choose the right
                print, materials and finish.
              </p>
            </div>
            <div class="flex flex-wrap gap-3">
              <NuxtLink
                to="/contacts"
                class="rounded-xl bg-white px-5 py-3 text-sm font-semibold text-gray-900 transition hover:bg-gray-100 sm:text-base"
              >
                Get a Free Quote
              </NuxtLink>
              <NuxtLink
                to="/Services"
                class="rounded-xl bg-black/20 px-5 py-3 text-sm font-semibold text-white ring-1 ring-white/30 transition hover:bg-black/30 sm:text-base"
              >
                View Services
              </NuxtLink>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>
</template>

<script setup>
import ImagesVideos from "~/components/Images/imagesVideos.vue";

useSeoMeta({
  title: "Videos and Print Portfolio",
  description:
    "View Skywork Printing & Branding behind-the-scenes videos and project images from our printing and branding work in Mombasa.",
  ogTitle: "Printing Work, Videos & Portfolio",
  ogDescription:
    "Explore our printing, signage, apparel, packaging, and branding portfolio.",
  ogType: "website",
  ogImage: "/images/big_machine.jpg",
  twitterCard: "summary_large_image",
});

const videoRef = ref(null);
const videoReady = ref(false);
const isPlaying = ref(true);
const isMuted = ref(true);
const reducedMotion = ref(false);

let pausedByVisibility = false;

function togglePlay() {
  const video = videoRef.value;
  if (!video) return;
  if (video.paused) {
    video.play().catch(() => {});
  } else {
    video.pause();
  }
}

function toggleMute() {
  const video = videoRef.value;
  if (!video) return;
  video.muted = !video.muted;
  isMuted.value = video.muted;
}

function onVisibilityChange() {
  const video = videoRef.value;
  if (!video) return;
  if (document.hidden) {
    if (!video.paused) {
      pausedByVisibility = true;
      video.pause();
    }
  } else if (pausedByVisibility && !reducedMotion.value) {
    pausedByVisibility = false;
    video.play().catch(() => {});
  }
}

onMounted(() => {
  reducedMotion.value = window.matchMedia(
    "(prefers-reduced-motion: reduce)",
  ).matches;

  const video = videoRef.value;
  if (video) {
    if (reducedMotion.value) {
      video.pause();
      isPlaying.value = false;
    } else {
      isPlaying.value = !video.paused;
    }
  }
  document.addEventListener("visibilitychange", onVisibilityChange);
});

onUnmounted(() => {
  document.removeEventListener("visibilitychange", onVisibilityChange);
});
</script>
