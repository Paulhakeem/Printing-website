<template>
  <main class="relative isolate overflow-hidden bg-[#f4f8f8] dark:bg-gray-950">
    <section
      class="relative border-b border-slate-200/70 bg-[#102b33] bg-cover bg-center text-white dark:border-slate-800"
      style="background-image: linear-gradient(rgba(16, 43, 51, 0.78), rgba(16, 43, 51, 0.78)), url('/images/logo2.jpg')"
    >
      <div class="relative mx-auto max-w-7xl px-4 py-16 sm:px-6 sm:py-20 lg:px-8">
        <div class="max-w-3xl" data-aos="fade-up">
          <div class="mb-5 flex items-center gap-3">
            <span class="h-px w-10 bg-[#79d4dc]"></span>
            <p class="text-sm font-bold uppercase tracking-[0.24em] text-[#79d4dc]">Contact PrintHub</p>
          </div>
          <h1 class="text-4xl font-black leading-[1.05] tracking-tight sm:text-5xl lg:text-6xl">
            Great ideas start with <span class="text-[#79d4dc]">a conversation.</span>
          </h1>
          <p class="mt-6 max-w-2xl text-lg leading-8 text-slate-300">
            Tell us what you’re creating. We’ll help with the details, pricing, and the perfect print finish.
          </p>
        </div>
      </div>
    </section>

    <section class="py-12 sm:py-16 lg:py-20">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div
          class="overflow-hidden rounded-[2rem] border border-white bg-white shadow-[0_24px_80px_-32px_rgba(15,23,42,0.35)] dark:border-slate-800 dark:bg-slate-900"
          data-aos="fade-up"
        >
          <div class="grid lg:grid-cols-[0.78fr_1.22fr]">
            <aside class="relative overflow-hidden bg-[#173841] px-6 py-9 text-white sm:px-9 sm:py-10 lg:px-10">
              <div class="relative">
                <p class="text-xs font-bold uppercase tracking-[0.22em] text-[#79d4dc]">Talk to our team</p>
                <h2 class="mt-3 text-3xl font-bold">Here when you need us.</h2>
                <p class="mt-3 leading-7 text-slate-300">Choose the quickest way to reach us.</p>

                <div class="mt-8 space-y-3">
                  <a href="tel:+254719283858" class="channel-card group">
                    <span class="channel-icon"><Icon name="tabler:phone" class="text-xl" /></span>
                    <span>
                      <span class="channel-label">Call us</span>
                      <span class="channel-value">+254 719 283 858</span>
                    </span>
                    <Icon name="tabler:arrow-up-right" class="channel-arrow" />
                  </a>

                  <a href="mailto:skywork021@gmail.com" class="channel-card group">
                    <span class="channel-icon"><Icon name="tabler:mail" class="text-xl" /></span>
                    <span class="min-w-0">
                      <span class="channel-label">Email us</span>
                      <span class="channel-value truncate">skywork021@gmail.com</span>
                    </span>
                    <Icon name="tabler:arrow-up-right" class="channel-arrow" />
                  </a>

                  <a
                    href="https://maps.google.com/?q=Mombasa+Tononoka+Wajir+Road"
                    target="_blank"
                    rel="noopener"
                    class="channel-card group"
                  >
                    <span class="channel-icon"><Icon name="tabler:map-pin" class="text-xl" /></span>
                    <span>
                      <span class="channel-label">Visit our studio</span>
                      <span class="channel-value leading-5">Tononoka, Wajir Road, Mombasa</span>
                    </span>
                    <Icon name="tabler:arrow-up-right" class="channel-arrow" />
                  </a>
                </div>

                <div class="mt-8 grid grid-cols-2 gap-3">
                  <div class="rounded-2xl border border-white/10 bg-white/[0.06] p-4">
                    <Icon name="tabler:clock" class="text-xl text-[#79d4dc]" />
                    <p class="mt-3 text-xs uppercase tracking-wider text-slate-400">Weekdays</p>
                    <p class="mt-1 text-sm font-bold">8 AM – 6 PM</p>
                  </div>
                  <div class="rounded-2xl border border-white/10 bg-white/[0.06] p-4">
                    <Icon name="tabler:calendar-off" class="text-xl text-[#79d4dc]" />
                    <p class="mt-3 text-xs uppercase tracking-wider text-slate-400">Saturday</p>
                    <p class="mt-1 text-sm font-bold">9 AM – 2 PM</p>
                  </div>
                </div>

                <div class="mt-8 border-t border-white/10 pt-7">
                  <p class="mb-4 text-sm font-semibold text-slate-300">Follow our latest work</p>
                  <div class="flex gap-3">
                    <a v-for="social in socialIcons" :key="social.label" :href="social.link" :aria-label="social.label" class="social-button">
                      <Icon :name="social.name" class="text-lg" />
                    </a>
                  </div>
                </div>
              </div>
            </aside>

            <div class="px-6 py-9 sm:px-9 sm:py-10 lg:px-12 lg:py-12">
              <div class="mb-7 flex items-end justify-between">
                <div>
                  <p class="text-xs font-bold uppercase tracking-[0.18em] text-[#16818a] dark:text-[#79d4dc]">Project details</p>
                  <h2 class="mt-1 text-2xl font-bold text-slate-950 sm:text-3xl dark:text-white">Send us a message</h2>
                </div>
                <span class="hidden items-center gap-2 rounded-full bg-emerald-50 px-3 py-2 text-xs font-bold text-emerald-700 sm:flex dark:bg-emerald-950/40 dark:text-emerald-300">
                  <span class="h-2 w-2 rounded-full bg-emerald-500"></span>
                  Replies within 24h
                </span>
              </div>
              <ContactFormPage />
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>
</template>

<script setup>
const socialIcons = [
  { label: "Facebook", name: "mdi:facebook", link: "#" },
  { label: "X", name: "line-md:twitter-x", link: "#" },
  { label: "TikTok", name: "logos:tiktok-icon", link: "#" },
  { label: "Instagram", name: "mdi:instagram", link: "#" },
];
</script>

<style scoped>
@reference "../../assets/css/index.css";

.channel-card {
  @apply flex items-center gap-4 rounded-2xl border border-white/10 bg-white/[0.07] p-4 transition duration-300 hover:-translate-y-0.5 hover:border-[#79d4dc]/40 hover:bg-white/[0.11];
}

.channel-icon {
  @apply flex h-11 w-11 shrink-0 items-center justify-center rounded-xl bg-[#5cc6d0] text-[#102b33];
}

.channel-label {
  @apply block text-xs font-semibold uppercase tracking-wider text-slate-400;
}

.channel-value {
  @apply mt-1 block font-bold text-white;
}

.channel-arrow {
  @apply ml-auto shrink-0 text-slate-500 transition group-hover:text-[#79d4dc];
}

.social-button {
  @apply flex h-10 w-10 items-center justify-center rounded-full border border-white/15 text-slate-300 transition duration-300 hover:border-[#79d4dc] hover:bg-[#79d4dc] hover:text-[#102b33];
}
</style>
