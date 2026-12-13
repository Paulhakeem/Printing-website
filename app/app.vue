<template>
  <div>
    <NuxtRouteAnnouncer />
    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>
    <NuxtLoadingIndicator />
  </div>
</template>

<script setup lang="ts">
useHead({
  script: [
    {
      type: "application/ld+json",
      innerHTML: JSON.stringify({
        "@context": "https://schema.org",
        "@type": "LocalBusiness",
        name: "Skywork Printing & Branding",
        description:
          "Printing, branding, signage, packaging, apparel, and graphic design services in Mombasa.",
        telephone: "+254719283858",
        email: "skywork021@gmail.com",
        image: "/logo/skywork.png",
        address: {
          "@type": "PostalAddress",
          streetAddress: "Tononoka, Wajir Road",
          addressLocality: "Mombasa",
          addressCountry: "KE",
        },
        openingHoursSpecification: [
          {
            "@type": "OpeningHoursSpecification",
            dayOfWeek: ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
            opens: "08:00",
            closes: "18:00",
          },
          {
            "@type": "OpeningHoursSpecification",
            dayOfWeek: "Saturday",
            opens: "09:00",
            closes: "14:00",
          },
        ],
      }),
    },
  ],
});
</script>

