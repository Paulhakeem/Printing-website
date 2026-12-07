<template>
  <section
    class="relative overflow-hidden bg-gradient-to-b from-white via-[#eefbfc] to-white dark:from-gray-950 dark:via-gray-900 dark:to-gray-950"
  >
    <!-- Decorative background -->
    <div
      class="pointer-events-none absolute inset-0 overflow-hidden"
      aria-hidden="true"
    >
      <div
        class="absolute -left-24 -top-24 h-72 w-72 rounded-full bg-[#5cc6d0]/20 blur-3xl sm:h-96 sm:w-96"
      ></div>
      <div
        class="absolute -right-24 top-1/3 h-72 w-72 rounded-full bg-purple-500/15 blur-3xl sm:h-96 sm:w-96"
      ></div>
    </div>

    <div
      class="relative mx-auto max-w-7xl px-5 py-14 sm:px-8 sm:py-16 lg:px-12 lg:py-24"
    >
      <div class="grid items-center gap-14 lg:grid-cols-2 lg:gap-16">
        <!-- Copy -->
        <div data-aos="fade-up">
          <!-- Brand chip -->
          <div
            class="inline-flex items-center gap-2 rounded-full bg-white px-3 py-1.5 shadow-sm ring-1 ring-gray-200 dark:bg-gray-800 dark:ring-white/10"
          >
            <NuxtImg
              src="/logo/logo.png"
              alt="Success Prints logo"
              class="h-6 w-6 object-contain"
            />
            <span
              class="text-xs font-semibold uppercase tracking-[0.18em] text-gray-600 dark:text-gray-300"
            >
              Success Prints
            </span>
          </div>

          <h1
            class="mt-6 text-[clamp(2.1rem,5vw,3.75rem)] font-bold leading-[1.08] tracking-tight text-gray-900 dark:text-white"
          >
            Printing that makes your brand
            <span
              class="bg-gradient-to-r from-[#5cc6d0] via-[#4aa9d8] to-purple-600 bg-clip-text text-transparent"
            >
              stand out
            </span>
          </h1>

          <p
            class="mt-5 max-w-xl text-base leading-relaxed text-gray-600 dark:text-gray-300 sm:text-lg"
          >
            From logo printing and large-format banners to labels, stickers and
            custom apparel — we bring your brand to life with sharp, vibrant
            results every time.
          </p>

          <div class="mt-8 flex flex-wrap items-center gap-3 sm:gap-4">
            <NuxtLink
              to="/contacts"
              class="btn-primary inline-flex items-center gap-2 text-sm sm:text-base"
            >
              Get a Free Quote
              <Icon name="tabler:arrow-right" class="h-4 w-4 sm:h-5 sm:w-5" />
            </NuxtLink>
            <NuxtLink
              to="/Services"
              class="inline-flex items-center gap-2 rounded-lg border-2 border-[#5cc6d0] px-5 py-3 text-sm font-semibold text-[#2b9aa2] transition hover:bg-[#5cc6d0] hover:text-white active:scale-95 dark:text-[#7fd7df] sm:px-6 sm:text-base"
            >
              Explore Services
            </NuxtLink>
          </div>

          <!-- Trust row -->
          <div
            class="mt-10 flex flex-wrap items-center gap-x-6 gap-y-4 sm:gap-x-8"
          >
            <div class="flex items-center gap-2">
              <div class="flex text-[#f5a623]">
                <Icon
                  v-for="n in 5"
                  :key="n"
                  name="tabler:star-filled"
                  class="h-4 w-4"
                />
              </div>
              <span class="text-sm text-gray-600 dark:text-gray-300">
                <strong class="text-gray-900 dark:text-white">4.8/5</strong>
                from 1,000+ reviews
              </span>
            </div>
            <div
              class="hidden h-8 w-px bg-gray-200 dark:bg-white/10 sm:block"
            ></div>
            <div
              class="flex items-center gap-2 text-sm text-gray-600 dark:text-gray-300"
            >
              <Icon name="tabler:users" class="h-5 w-5 text-[#5cc6d0]" />
              <span>
                <strong class="text-gray-900 dark:text-white">2,500+</strong>
                happy clients
              </span>
            </div>
          </div>
        </div>

        <!-- Image mosaic -->
        <div data-aos="fade-left" class="relative">
          <div class="grid grid-cols-2 gap-3 sm:gap-4">
            <!-- Main image -->
            <div
              class="group relative col-span-2 aspect-[16/10] overflow-hidden rounded-2xl shadow-xl"
            >
              <NuxtImg
                src="/images/large_format_printer.jpg"
                alt="Large format printing machine"
                class="h-full w-full object-cover transition duration-700 group-hover:scale-105"
                loading="eager"
                fetchpriority="high"
              />
              <div
                class="absolute inset-0 bg-gradient-to-t from-black/65 via-black/10 to-transparent"
              ></div>
              <p
                class="absolute bottom-3 left-3 text-sm font-semibold text-white drop-shadow sm:bottom-4 sm:left-4 sm:text-base"
              >
                Large Format Printing
              </p>
            </div>

            <!-- Secondary image -->
            <div
              class="group relative aspect-square overflow-hidden rounded-2xl shadow-lg"
            >
              <NuxtImg
                src="/images/label_printer.jpeg"
                alt="Custom label printing"
                class="h-full w-full object-cover transition duration-700 group-hover:scale-105"
                loading="lazy"
              />
              <div
                class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent"
              ></div>
              <p
                class="absolute bottom-2.5 left-2.5 text-xs font-semibold text-white drop-shadow sm:bottom-3 sm:left-3 sm:text-sm"
              >
                Labels & Stickers
              </p>
            </div>

            <!-- Secondary image -->
            <div
              class="group relative aspect-square overflow-hidden rounded-2xl shadow-lg"
            >
              <NuxtImg
                src="/images/t-shirt_printer.jpg"
                alt="Custom t-shirt printing"
                class="h-full w-full object-cover transition duration-700 group-hover:scale-105"
                loading="lazy"
              />
              <div
                class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent"
              ></div>
              <p
                class="absolute bottom-2.5 left-2.5 text-xs font-semibold text-white drop-shadow sm:bottom-3 sm:left-3 sm:text-sm"
              >
                T-shirts & Bags
              </p>
            </div>
          </div>

          <!-- Floating experience card -->
          <div
            class="absolute -bottom-6 right-2 flex items-center gap-3 rounded-2xl bg-white p-3.5 shadow-2xl ring-1 ring-gray-100 dark:bg-gray-900 dark:ring-white/10 sm:-right-4 sm:p-4"
          >
            <div
              class="grid h-11 w-11 place-items-center rounded-xl bg-gradient-to-br from-[#5cc6d0] to-purple-500 text-white"
            >
              <Icon name="tabler:award" class="h-6 w-6" />
            </div>
            <div>
              <p
                class="text-base font-bold leading-none text-gray-900 dark:text-white sm:text-lg"
              >
                10+ Years
              </p>
              <p class="mt-1 text-xs text-gray-500 dark:text-gray-400">
                Industry experience
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup></script>
