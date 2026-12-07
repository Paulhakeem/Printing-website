<template>
  <div>
    <!-- Category filters -->
    <div class="mb-8 flex flex-wrap items-center gap-2 sm:mb-10 sm:gap-3">
      <button
        v-for="category in categories"
        :key="category"
        type="button"
        class="rounded-full border px-4 py-2 text-xs font-semibold transition sm:text-sm"
        :class="
          activeCategory === category
            ? 'border-transparent bg-gradient-to-r from-[#5cc6d0] to-[#4aa9d8] text-white shadow-md shadow-cyan-500/25'
            : 'border-gray-200 bg-white text-gray-600 hover:border-[#5cc6d0] hover:text-[#2b9aa2] dark:border-white/10 dark:bg-gray-900 dark:text-gray-300'
        "
        :aria-pressed="activeCategory === category"
        @click="activeCategory = category"
      >
        {{ category }}
      </button>
    </div>

    <!-- Masonry gallery -->
    <TransitionGroup
      tag="div"
      name="gallery"
      class="columns-1 gap-5 sm:columns-2 lg:columns-3"
    >
      <div
        v-for="(item, index) in filtered"
        :key="item.src"
        class="mb-5 break-inside-avoid"
      >
        <button
          type="button"
          class="group relative block w-full overflow-hidden rounded-2xl bg-gray-100 text-left shadow-sm ring-1 ring-black/5 transition duration-300 hover:-translate-y-0.5 hover:shadow-xl focus:outline-none focus-visible:ring-2 focus-visible:ring-[#5cc6d0] focus-visible:ring-offset-2 dark:bg-gray-800 dark:ring-white/10"
          :aria-label="`View ${item.title} larger`"
          @click="openLightbox(index)"
        >
          <div :class="item.ratio" class="overflow-hidden">
            <NuxtImg
              :src="item.src"
              :alt="item.title"
              loading="lazy"
              class="h-full w-full object-cover transition duration-700 ease-out group-hover:scale-105"
            />
          </div>

          <!-- Readability + caption -->
          <div
            class="pointer-events-none absolute inset-0 bg-gradient-to-t from-black/80 via-black/20 to-transparent opacity-70 transition duration-300 group-hover:opacity-100"
          ></div>
          <div
            class="pointer-events-none absolute inset-x-0 bottom-0 translate-y-2 p-4 opacity-95 transition duration-300 group-hover:translate-y-0 sm:p-5"
          >
            <span
              class="inline-block rounded-full bg-white/15 px-2.5 py-1 text-[10px] font-semibold uppercase tracking-wider text-white backdrop-blur-sm sm:text-xs"
            >
              {{ item.category }}
            </span>
            <h3 class="mt-2 text-base font-semibold text-white sm:text-lg">
              {{ item.title }}
            </h3>
          </div>

          <!-- Zoom hint -->
          <span
            class="pointer-events-none absolute right-3 top-3 flex h-9 w-9 items-center justify-center rounded-full bg-white/15 text-white opacity-0 backdrop-blur-sm transition duration-300 group-hover:opacity-100"
          >
            <Icon name="material-symbols:zoom-in-rounded" class="h-5 w-5" />
          </span>
        </button>
      </div>
    </TransitionGroup>

    <p
      v-if="!filtered.length"
      class="py-20 text-center text-gray-500 dark:text-gray-400"
    >
      No projects in this category yet.
    </p>

    <!-- Lightbox -->
    <Teleport to="body">
      <Transition name="lightbox">
        <div
          v-if="activeItem"
          class="fixed inset-0 z-[100] flex items-center justify-center bg-black/85 p-4 backdrop-blur-sm sm:p-8"
          role="dialog"
          aria-modal="true"
          :aria-label="activeItem.title"
          @click.self="closeLightbox"
        >
          <button
            ref="closeBtn"
            type="button"
            class="absolute right-4 top-4 z-20 flex h-11 w-11 items-center justify-center rounded-full bg-white/10 text-white ring-1 ring-white/20 transition hover:bg-white/25"
            aria-label="Close image viewer"
            @click="closeLightbox"
          >
            <Icon name="material-symbols:close-rounded" class="h-6 w-6" />
          </button>

          <button
            type="button"
            class="absolute left-3 top-1/2 z-20 flex h-11 w-11 -translate-y-1/2 items-center justify-center rounded-full bg-white/10 text-white ring-1 ring-white/20 transition hover:bg-white/25 sm:left-6"
            aria-label="Previous image"
            @click.stop="prevImage"
          >
            <Icon
              name="material-symbols:chevron-left-rounded"
              class="h-7 w-7"
            />
          </button>

          <button
            type="button"
            class="absolute right-3 top-1/2 z-20 flex h-11 w-11 -translate-y-1/2 items-center justify-center rounded-full bg-white/10 text-white ring-1 ring-white/20 transition hover:bg-white/25 sm:right-6"
            aria-label="Next image"
            @click.stop="nextImage"
          >
            <Icon
              name="material-symbols:chevron-right-rounded"
              class="h-7 w-7"
            />
          </button>

          <figure
            class="relative flex w-full max-w-5xl flex-col items-center"
            @click.stop
          >
            <NuxtImg
              :src="activeItem.src"
              :alt="activeItem.title"
              class="max-h-[76vh] w-auto max-w-full rounded-2xl object-contain shadow-2xl"
            />
            <figcaption class="mt-4 flex flex-col items-center gap-1 text-center">
              <span
                class="text-xs font-semibold uppercase tracking-[0.18em] text-[#5cc6d0]"
              >
                {{ activeItem.category }}
              </span>
              <span class="text-lg font-semibold text-white">
                {{ activeItem.title }}
              </span>
            </figcaption>
          </figure>
        </div>
      </Transition>
    </Teleport>
  </div>
</template>

<script setup>
const defaultGallery = [
  {
    src: "/images/services/boxes.jpg",
    title: "Branded Packaging Boxes",
    category: "Packaging",
    ratio: "aspect-[4/3]",
  },
  {
    src: "/images/services/car.png",
    title: "Vehicle Wrap & Branding",
    category: "Signage",
    ratio: "aspect-[4/3]",
  },
  {
    src: "/images/services/tshirt.jpeg",
    title: "Custom Apparel Printing",
    category: "Apparel",
    ratio: "aspect-[4/5]",
  },
  {
    src: "/images/services/event.jpg",
    title: "Event & Exhibition Print",
    category: "Signage",
    ratio: "aspect-[4/5]",
  },
  {
    src: "/images/services/cards.jpeg",
    title: "Business Cards",
    category: "Print",
    ratio: "aspect-[4/3]",
  },
  {
    src: "/images/services/bottles.jpg",
    title: "Custom Bottle Labels",
    category: "Packaging",
    ratio: "aspect-[4/5]",
  },
  {
    src: "/images/services/large.jpeg",
    title: "Large Format Displays",
    category: "Signage",
    ratio: "aspect-[4/5]",
  },
  {
    src: "/images/services/sticker.jpg",
    title: "Die-Cut Stickers",
    category: "Packaging",
    ratio: "aspect-square",
  },
  {
    src: "/images/services/flyers.jpeg",
    title: "Flyers & Brochures",
    category: "Print",
    ratio: "aspect-square",
  },
  {
    src: "/images/services/logo.jpg",
    title: "Logo & Brand Identity",
    category: "Branding",
    ratio: "aspect-[4/5]",
  },
];

const categories = ["All", "Print", "Packaging", "Signage", "Apparel", "Branding"];

const activeCategory = ref("All");
const filtered = computed(() =>
  activeCategory.value === "All"
    ? defaultGallery
    : defaultGallery.filter((item) => item.category === activeCategory.value),
);

const activeIndex = ref(null);
const activeItem = computed(() =>
  activeIndex.value === null ? null : (filtered.value[activeIndex.value] ?? null),
);
const closeBtn = ref(null);

function openLightbox(index) {
  activeIndex.value = index;
  nextTick(() => closeBtn.value?.focus());
}

function closeLightbox() {
  activeIndex.value = null;
}

function prevImage() {
  const count = filtered.value.length;
  if (!count) return;
  activeIndex.value = (activeIndex.value - 1 + count) % count;
}

function nextImage() {
  const count = filtered.value.length;
  if (!count) return;
  activeIndex.value = (activeIndex.value + 1) % count;
}

function onKeydown(event) {
  if (activeIndex.value === null) return;
  if (event.key === "Escape") closeLightbox();
  else if (event.key === "ArrowLeft") prevImage();
  else if (event.key === "ArrowRight") nextImage();
}

watch(activeCategory, closeLightbox);

watch(activeIndex, (value) => {
  if (typeof document === "undefined") return;
  document.body.style.overflow = value === null ? "" : "hidden";
});

onMounted(() => window.addEventListener("keydown", onKeydown));

onUnmounted(() => {
  window.removeEventListener("keydown", onKeydown);
  if (typeof document !== "undefined") document.body.style.overflow = "";
});
</script>

<style scoped>
.gallery-enter-active,
.gallery-leave-active {
  transition:
    opacity 0.3s ease,
    transform 0.3s ease;
}

.gallery-enter-from,
.gallery-leave-to {
  opacity: 0;
  transform: scale(0.96);
}

.gallery-leave-active {
  position: absolute;
}

.lightbox-enter-active,
.lightbox-leave-active {
  transition: opacity 0.25s ease;
}

.lightbox-enter-from,
.lightbox-leave-to {
  opacity: 0;
}

@media (prefers-reduced-motion: reduce) {
  .gallery-enter-active,
  .gallery-leave-active,
  .lightbox-enter-active,
  .lightbox-leave-active {
    transition: none;
  }
}
</style>
