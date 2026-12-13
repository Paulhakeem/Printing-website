<template>
  <section class="relative isolate overflow-hidden py-16 lg:py-24">
    <div class="absolute inset-0 -z-20 bg-[#f4f8f8] dark:bg-gray-950"></div>
    <div class="absolute left-0 top-0 -z-10 h-72 w-72 -translate-x-1/2 -translate-y-1/3 rounded-full bg-[#5cc6d0]/20 blur-3xl"></div>
    <div class="absolute bottom-0 right-0 -z-10 h-80 w-80 translate-x-1/3 translate-y-1/3 rounded-full bg-[#ffb703]/15 blur-3xl"></div>

    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <div class="mb-10 max-w-3xl" data-aos="fade-up">
        <div class="mb-4 flex items-center gap-3">
          <span class="h-px w-10 bg-[#5cc6d0]"></span>
          <p class="text-sm font-bold uppercase tracking-[0.24em] text-[#16818a] dark:text-[#75dae3]">
            Start a conversation
          </p>
        </div>
        <h2 class="text-4xl font-black leading-tight tracking-tight text-slate-950 sm:text-5xl lg:text-6xl dark:text-white">
          Let’s turn your <span class="text-[#23a8b2]">idea into print.</span>
        </h2>
        <p class="mt-5 max-w-2xl text-lg leading-8 text-slate-600 dark:text-slate-300">
          Share your brief, upload a design, or ask for a quick quote. Our team is ready to help.
        </p>
      </div>

      <div
        class="overflow-hidden rounded-[2rem] border border-white/80 bg-white shadow-[0_24px_80px_-32px_rgba(15,23,42,0.35)] dark:border-slate-800 dark:bg-slate-900"
        data-aos="fade-up"
        data-aos-delay="100"
      >
        <div class="grid lg:grid-cols-[0.85fr_1.15fr]">
          <aside class="relative overflow-hidden bg-[#102b33] px-6 py-9 text-white sm:px-9 sm:py-10 lg:px-10">
            <div class="absolute -right-16 -top-16 h-52 w-52 rounded-full border-[34px] border-[#5cc6d0]/10"></div>
            <div class="absolute -bottom-24 -left-20 h-64 w-64 rounded-full bg-[#5cc6d0]/10 blur-xl"></div>

            <div class="relative">
              <p class="text-xs font-bold uppercase tracking-[0.22em] text-[#79d4dc]">Contact us</p>
              <h3 class="mt-3 text-3xl font-bold">We’d love to hear from you.</h3>
              <p class="mt-3 max-w-md leading-7 text-slate-300">
                Monday to Friday, 8:00 AM – 6:00 PM
              </p>

              <div class="mt-8 space-y-3">
                <a
                  href="tel:+254719283858"
                  class="contact-card group"
                >
                  <span class="contact-icon">
                    <Icon name="tabler:phone" class="text-xl" />
                  </span>
                  <span>
                    <span class="block text-xs font-semibold uppercase tracking-wider text-slate-400">Call us</span>
                    <span class="mt-1 block font-bold text-white">+254 719 283 858</span>
                  </span>
                  <Icon name="tabler:arrow-up-right" class="ml-auto text-slate-500 transition group-hover:text-[#79d4dc]" />
                </a>

                <a
                  href="mailto:skywork021@gmail.com"
                  class="contact-card group"
                >
                  <span class="contact-icon">
                    <Icon name="tabler:mail" class="text-xl" />
                  </span>
                  <span class="min-w-0">
                    <span class="block text-xs font-semibold uppercase tracking-wider text-slate-400">Email us</span>
                    <span class="mt-1 block truncate font-bold text-white">skywork021@gmail.com</span>
                  </span>
                  <Icon name="tabler:arrow-up-right" class="ml-auto shrink-0 text-slate-500 transition group-hover:text-[#79d4dc]" />
                </a>

                <a
                  href="https://maps.google.com/?q=Mombasa+Tononoka+Wajir+Road"
                  target="_blank"
                  rel="noopener"
                  class="contact-card group"
                >
                  <span class="contact-icon">
                    <Icon name="tabler:map-pin" class="text-xl" />
                  </span>
                  <span>
                    <span class="block text-xs font-semibold uppercase tracking-wider text-slate-400">Visit us</span>
                    <span class="mt-1 block font-bold leading-5 text-white">Tononoka, Wajir Road, Mombasa</span>
                  </span>
                  <Icon name="tabler:arrow-up-right" class="ml-auto shrink-0 text-slate-500 transition group-hover:text-[#79d4dc]" />
                </a>
              </div>

              <div class="mt-9 border-t border-white/10 pt-7">
                <p class="mb-4 text-sm font-semibold text-slate-300">Follow our work</p>
                <div class="flex gap-3">
                  <a href="#" aria-label="Twitter" class="social-button">
                    <Icon name="tabler:brand-twitter" class="text-lg" />
                  </a>
                  <a href="#" aria-label="Instagram" class="social-button">
                    <Icon name="tabler:brand-instagram" class="text-lg" />
                  </a>
                  <a href="#" aria-label="TikTok" class="social-button">
                    <Icon name="tabler:brand-tiktok" class="text-lg" />
                  </a>
                </div>
              </div>
            </div>
          </aside>

          <div class="px-6 py-9 sm:px-9 sm:py-10 lg:px-12 lg:py-12">
            <div class="mb-7 flex items-center justify-between">
              <div>
                <p class="text-xs font-bold uppercase tracking-[0.18em] text-[#16818a] dark:text-[#79d4dc]">Project details</p>
                <h3 class="mt-1 text-2xl font-bold text-slate-950 dark:text-white">Send us a message</h3>
              </div>
              <span class="hidden items-center gap-2 rounded-full bg-emerald-50 px-3 py-2 text-xs font-bold text-emerald-700 sm:flex dark:bg-emerald-950/40 dark:text-emerald-300">
                <span class="h-2 w-2 rounded-full bg-emerald-500"></span>
                Replies within 24h
              </span>
            </div>

            <form class="space-y-5" @submit.prevent="submitForm">
              <div class="grid gap-5 sm:grid-cols-2">
                <div>
                  <label for="contact-name" class="form-label">Full name</label>
                  <input id="contact-name" v-model="form.name" type="text" required placeholder="John Doe" class="form-input" />
                </div>
                <div>
                  <label for="contact-email" class="form-label">Email address</label>
                  <input id="contact-email" v-model="form.email" type="email" required placeholder="john@example.com" class="form-input" />
                </div>
              </div>

              <div class="grid gap-5 sm:grid-cols-2">
                <div>
                  <label for="contact-phone" class="form-label">Phone number</label>
                  <input id="contact-phone" v-model="form.phone" type="tel" placeholder="+254 7XX XXX XXX" class="form-input" />
                </div>
                <div>
                  <label for="contact-service" class="form-label">I’m interested in</label>
                  <select id="contact-service" v-model="form.service" class="form-input">
                    <option value="">Select a service</option>
                    <option>Business cards</option>
                    <option>Marketing materials</option>
                    <option>Banners & signage</option>
                    <option>Branded merchandise</option>
                    <option>Logo & branding</option>
                    <option>Other</option>
                  </select>
                </div>
              </div>

              <div>
                <label for="contact-message" class="form-label">Tell us about your project</label>
                <textarea
                  id="contact-message"
                  v-model="form.message"
                  required
                  placeholder="Size, quantity, deadline, and any other details..."
                  rows="4"
                  class="form-input resize-none"
                ></textarea>
              </div>

              <label class="upload-box">
                <input type="file" class="sr-only" @change="handleFile" />
                <span class="flex h-11 w-11 shrink-0 items-center justify-center rounded-xl bg-[#e5f7f8] text-[#16818a] dark:bg-slate-800 dark:text-[#79d4dc]">
                  <Icon name="tabler:paperclip" class="text-xl" />
                </span>
                <span class="min-w-0">
                  <span class="block font-bold text-slate-800 dark:text-slate-100">
                    {{ fileName || "Attach a design file" }}
                  </span>
                  <span class="mt-0.5 block text-xs text-slate-500 dark:text-slate-400">PDF, PNG or JPG up to 10MB</span>
                </span>
                <Icon name="tabler:upload" class="ml-auto text-slate-400" />
              </label>

              <button type="submit" class="send-button group">
                <span>{{ submitted ? "Message sent!" : "Send message" }}</span>
                <span class="flex h-9 w-9 items-center justify-center rounded-full bg-white/15">
                  <Icon :name="submitted ? 'tabler:check' : 'tabler:arrow-up-right'" class="text-lg transition-transform group-hover:translate-x-0.5 group-hover:-translate-y-0.5" />
                </span>
              </button>
            </form>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const form = ref({
  name: "",
  email: "",
  phone: "",
  service: "",
  message: "",
});

const fileName = ref("");
const submitted = ref(false);

function handleFile(event) {
  fileName.value = event.target.files?.[0]?.name || "";
}

function submitForm() {
  submitted.value = true;
  window.setTimeout(() => {
    form.value = { name: "", email: "", phone: "", service: "", message: "" };
    fileName.value = "";
    submitted.value = false;
  }, 2500);
}
</script>

<style scoped>
@reference "../../assets/css/index.css";

.contact-card {
  @apply flex items-center gap-4 rounded-2xl border border-white/10 bg-white/[0.07] p-4 transition duration-300 hover:-translate-y-0.5 hover:border-[#79d4dc]/40 hover:bg-white/[0.11];
}

.contact-icon {
  @apply flex h-11 w-11 shrink-0 items-center justify-center rounded-xl bg-[#5cc6d0] text-[#102b33];
}

.social-button {
  @apply flex h-10 w-10 items-center justify-center rounded-full border border-white/15 text-slate-300 transition duration-300 hover:border-[#79d4dc] hover:bg-[#79d4dc] hover:text-[#102b33];
}

.form-label {
  @apply mb-2 block text-sm font-bold text-slate-700 dark:text-slate-200;
}

.form-input {
  @apply w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3.5 text-sm text-slate-900 outline-none transition duration-200 placeholder:text-slate-400 focus:border-[#5cc6d0] focus:bg-white focus:ring-4 focus:ring-[#5cc6d0]/10 dark:border-slate-700 dark:bg-slate-800 dark:text-white dark:focus:border-[#5cc6d0] dark:focus:bg-slate-800;
}

.upload-box {
  @apply flex cursor-pointer items-center gap-3 rounded-xl border border-dashed border-slate-300 bg-slate-50/70 px-4 py-3 transition hover:border-[#5cc6d0] hover:bg-[#f1fbfb] dark:border-slate-700 dark:bg-slate-800/50 dark:hover:border-[#5cc6d0];
}

.send-button {
  @apply flex w-full items-center justify-between rounded-xl bg-[#16818a] px-5 py-3 font-bold text-white shadow-lg shadow-[#16818a]/20 transition duration-300 hover:bg-[#102f36] hover:shadow-xl active:scale-[0.99] dark:bg-[#5cc6d0] dark:text-[#102b33];
}
</style>
