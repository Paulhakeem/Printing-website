<template>
  <div class="fixed bottom-3 right-3 sm:bottom-6 sm:right-6 z-50">
    <!-- Floating Button -->
    <button
      @click="toggleChat"
      class="bg-green-500 text-white p-2.5 sm:p-4 flex rounded-full shadow-lg hover:bg-green-600 transition"
    >
      <Icon name="mdi:whatsapp" size="24" class="sm:w-7 sm:h-7" />
    </button>

    <!-- Chat Popup -->
    <div
      v-if="showChat"
      class="absolute bottom-14 sm:bottom-16 right-0 w-[calc(100vw-1.5rem)] sm:w-72 max-w-sm bg-white rounded-2xl shadow-lg border border-gray-200 p-3 sm:p-4"
    >
      <h3 class="font-bold text-gray-800 mb-2 text-sm sm:text-base">
        Chat on WhatsApp
      </h3>
      <textarea
        v-model="message"
        rows="3"
        placeholder="Type your message..."
        class="w-full p-2 border rounded-md text-xs sm:text-sm focus:outline-none focus:ring-2 focus:ring-green-400"
      ></textarea>
      <button
        @click="sendMessage"
        class="mt-3 w-full bg-green-500 text-white py-2 rounded-lg hover:bg-green-600 transition text-sm"
      >
        Send
      </button>
    </div>
  </div>
</template>

<script setup>
const showChat = ref(false);
const message = ref(
  "Hello 👋, I'm interested in your printing and branding services. Could you share more details?",
);

const phoneNumber = "254719283858"; // Replace with your WhatsApp number

function toggleChat() {
  showChat.value = !showChat.value;
}

function sendMessage() {
  if (!message.value) return;
  const url = `https://wa.me/${phoneNumber}?text=${encodeURIComponent(
    message.value,
  )}`;
  window.open(url, "_blank");
  message.value = "";
  showChat.value = false;
}
</script>
