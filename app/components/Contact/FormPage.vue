<template>
  <form @submit.prevent="submitForm" class="space-y-5">
    <div class="grid gap-5 sm:grid-cols-2">
      <div>
        <label for="page-name" class="form-label">Full name</label>
        <input id="page-name" v-model="form.name" type="text" required placeholder="John Doe" class="form-input" />
      </div>
      <div>
        <label for="page-email" class="form-label">Email address</label>
        <input id="page-email" v-model="form.email" type="email" required placeholder="john@example.com" class="form-input" />
      </div>
    </div>

    <div class="grid gap-5 sm:grid-cols-2">
      <div>
        <label for="page-phone" class="form-label">Phone number</label>
        <input id="page-phone" v-model="form.phone" type="tel" placeholder="+254 7XX XXX XXX" class="form-input" />
      </div>
      <div>
        <label for="page-service" class="form-label">I’m interested in</label>
        <select id="page-service" v-model="form.service" class="form-input">
          <option value="">Select a service</option>
          <option>Business cards</option>
          <option>Banners & signage</option>
          <option>Branded merchandise</option>
          <option>Logo & branding</option>
          <option>Packaging</option>
          <option>Other</option>
        </select>
      </div>
    </div>

    <div>
      <label for="page-message" class="form-label">Tell us about your project</label>
      <textarea
        id="page-message"
        v-model="form.message"
        rows="5"
        required
        placeholder="Size, quantity, deadline, and any other details..."
        class="form-input resize-none"
      ></textarea>
    </div>

    <label class="upload-box">
      <input type="file" class="sr-only" @change="handleFile" />
      <span class="flex h-11 w-11 shrink-0 items-center justify-center rounded-xl bg-[#e5f7f8] text-[#16818a] dark:bg-slate-800 dark:text-[#79d4dc]">
        <Icon name="tabler:paperclip" class="text-xl" />
      </span>
      <span class="min-w-0">
        <span class="block font-bold text-slate-800 dark:text-slate-100">{{ fileName || "Attach a design file" }}</span>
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
