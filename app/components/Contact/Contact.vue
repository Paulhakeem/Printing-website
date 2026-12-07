<template>
  <div
    class="bg-gradient-to-b from-gray-50 to-white dark:from-gray-800 dark:to-gray-900 py-16 lg:py-24"
  >
    <!-- Container -->
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Header -->
      <div class="text-center mb-16" data-aos="fade-up">
        <span
          class="inline-block px-4 py-2 bg-gradient-to-r from-[#5cc6d0]/20 to-purple-500/20 rounded-full text-[#5cc6d0] font-semibold text-sm mb-4"
        >
          GET IN TOUCH
        </span>
        <h2
          class="text-4xl md:text-5xl font-bold bg-gradient-to-r from-gray-900 via-[#5cc6d0] to-purple-600 bg-clip-text text-transparent dark:from-white dark:via-[#5cc6d0] dark:to-purple-400 mb-4"
        >
          Let's Create Something Amazing
        </h2>
        <p class="text-gray-600 dark:text-gray-300 text-lg max-w-2xl mx-auto">
          Have a question or ready to get started? We'd love to hear from you!
        </p>
      </div>

      <!-- Grid -->
      <div class="grid md:grid-cols-2 gap-12 lg:gap-16">
        <!-- Contact Information -->
        <div data-aos="fade-up" class="space-y-8">
          <div>
            <h3 class="text-2xl font-bold text-gray-900 dark:text-white mb-6">
              Contact Information
            </h3>
            <p class="text-gray-600 dark:text-gray-300 mb-8">
              Get in touch with us through any of these channels. We're
              available Monday to Friday, 9 AM to 6 PM.
            </p>
          </div>

          <!-- Contact Items -->
          <div class="space-y-6">
            <!-- Phone -->
            <div
              class="flex items-start gap-4 p-6 bg-white dark:bg-gray-800 rounded-xl border border-gray-200 dark:border-gray-700 hover:border-[#5cc6d0] hover:shadow-lg transition-all duration-300"
            >
              <div class="flex-shrink-0">
                <div
                  class="flex items-center justify-center w-12 h-12 rounded-lg bg-gradient-to-br from-[#5cc6d0]/20 to-purple-500/20"
                >
                  <Icon name="tabler:phone" class="text-2xl text-[#5cc6d0]" />
                </div>
              </div>
              <div>
                <h4 class="font-semibold text-gray-900 dark:text-white mb-1">
                  Phone
                </h4>
                <a
                  href="tel:+254719283858"
                  class="text-gray-600 dark:text-gray-300 hover:text-[#5cc6d0] transition-colors"
                >
                  +254 719 283 858
                </a>
              </div>
            </div>

            <!-- Email -->
            <div
              class="flex items-start gap-4 p-6 bg-white dark:bg-gray-800 rounded-xl border border-gray-200 dark:border-gray-700 hover:border-[#5cc6d0] hover:shadow-lg transition-all duration-300"
            >
              <div class="flex-shrink-0">
                <div
                  class="flex items-center justify-center w-12 h-12 rounded-lg bg-gradient-to-br from-[#5cc6d0]/20 to-purple-500/20"
                >
                  <Icon name="tabler:mail" class="text-2xl text-[#5cc6d0]" />
                </div>
              </div>
              <div>
                <h4 class="font-semibold text-gray-900 dark:text-white mb-1">
                  Email
                </h4>
                <a
                  href="mailto:skywork021@gmail.com"
                  class="text-gray-600 dark:text-gray-300 hover:text-[#5cc6d0] transition-colors"
                >
                  skywork021@gmail.com
                </a>
              </div>
            </div>

            <!-- Location -->
            <div
              class="flex items-start gap-4 p-6 bg-white dark:bg-gray-800 rounded-xl border border-gray-200 dark:border-gray-700 hover:border-[#5cc6d0] hover:shadow-lg transition-all duration-300"
            >
              <div class="flex-shrink-0">
                <div
                  class="flex items-center justify-center w-12 h-12 rounded-lg bg-gradient-to-br from-[#5cc6d0]/20 to-purple-500/20"
                >
                  <Icon name="tabler:map-pin" class="text-2xl text-[#5cc6d0]" />
                </div>
              </div>
              <div>
                <h4 class="font-semibold text-gray-900 dark:text-white mb-1">
                  Location
                </h4>
                <p class="text-gray-600 dark:text-gray-300">
                  Mombasa, Tononoka Opp. Noble Ballroom Hall<br />
                  Wajir Road, Moons
                </p>
              </div>
            </div>
          </div>

          <!-- Social Links -->
          <div
            data-aos="fade-up"
            class="pt-6 border-t border-gray-200 dark:border-gray-700"
          >
            <h4 class="font-semibold text-gray-900 dark:text-white mb-4">
              Follow Us
            </h4>
            <div class="flex gap-4">
              <a
                href="#"
                class="w-12 h-12 flex items-center justify-center rounded-lg bg-gradient-to-br from-[#5cc6d0]/10 to-purple-500/10 text-[#5cc6d0] hover:bg-gradient-to-br hover:from-[#5cc6d0] hover:to-purple-500 hover:text-white transition-all duration-300"
              >
                <Icon name="tabler:brand-twitter" class="text-xl" />
              </a>
              <a
                href="#"
                class="w-12 h-12 flex items-center justify-center rounded-lg bg-gradient-to-br from-[#5cc6d0]/10 to-purple-500/10 text-[#5cc6d0] hover:bg-gradient-to-br hover:from-[#5cc6d0] hover:to-purple-500 hover:text-white transition-all duration-300"
              >
                <Icon name="tabler:brand-instagram" class="text-xl" />
              </a>
              <a
                href="#"
                class="w-12 h-12 flex items-center justify-center rounded-lg bg-gradient-to-br from-[#5cc6d0]/10 to-purple-500/10 text-[#5cc6d0] hover:bg-gradient-to-br hover:from-[#5cc6d0] hover:to-purple-500 hover:text-white transition-all duration-300"
              >
                <Icon name="tabler:brand-tiktok" class="text-xl" />
              </a>
            </div>
          </div>
        </div>

        <!-- Contact Form -->
        <div
          data-aos="fade-up"
          class="bg-white dark:bg-gray-800 p-8 lg:p-10 rounded-2xl border border-gray-200 dark:border-gray-700 shadow-lg hover:shadow-xl transition-shadow duration-300"
        >
          <form class="space-y-6">
            <!-- Name -->
            <div>
              <label
                class="block text-sm font-semibold text-gray-900 dark:text-white mb-2"
              >
                Full Name
              </label>
              <input
                type="text"
                placeholder="John Doe"
                class="input-field w-full"
              />
            </div>

            <!-- Email -->
            <div>
              <label
                class="block text-sm font-semibold text-gray-900 dark:text-white mb-2"
              >
                Email Address
              </label>
              <input
                type="email"
                placeholder="john@example.com"
                class="input-field w-full"
              />
            </div>

            <!-- Phone -->
            <div>
              <label
                class="block text-sm font-semibold text-gray-900 dark:text-white mb-2"
              >
                Phone Number
              </label>
              <input
                type="tel"
                placeholder="+254 7XX XXX XXX"
                class="input-field w-full"
              />
            </div>

            <!-- File Upload -->
            <div>
              <label
                class="block text-sm font-semibold text-gray-900 dark:text-white mb-2"
              >
                Upload Design File
              </label>
              <div class="relative">
                <input
                  type="file"
                  class="input-field w-full cursor-pointer file:mr-4 file:py-2 file:px-4 file:rounded-lg file:border-0 file:text-sm file:font-semibold file:bg-gradient-to-r file:from-[#5cc6d0] file:to-purple-500 file:text-white hover:file:opacity-90"
                />
              </div>
            </div>

            <!-- Message -->
            <div>
              <label
                class="block text-sm font-semibold text-gray-900 dark:text-white mb-2"
              >
                Message
              </label>
              <textarea
                placeholder="Tell us about your project..."
                rows="5"
                class="input-field w-full resize-none"
              ></textarea>
            </div>

            <!-- Submit Button -->
            <button type="submit" class="btn-primary w-full group">
              <span class="flex items-center justify-center gap-2">
                Send Message
                <Icon
                  name="tabler:send"
                  class="text-lg group-hover:translate-x-1 transition-transform"
                />
              </span>
            </button>

            <!-- Consent -->
            <p class="text-xs text-gray-600 dark:text-gray-400 text-center">
              By submitting this form, you agree to our privacy policy
            </p>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup></script>

<style lang="scss" scoped></style>
