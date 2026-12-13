<template>
  <div>
    <header>
      <Header />
    </header>
    <main>
      <Services />
      <section>
        <Reasons />
        <Count />
        <About />
      </section>
      <Contact />
    </main>
  </div>
</template>

<script setup>
useSeoMeta({
  title: "Printing & Branding Services in Mombasa",
  description:
    "Skywork Printing & Branding creates business cards, banners, signage, packaging, apparel, and custom branding for businesses in Mombasa.",
  ogTitle: "Skywork Printing & Branding",
  ogDescription:
    "Professional printing and branding solutions designed to help your business stand out.",
  ogType: "website",
  ogImage: "/logo/skywork.png",
  twitterCard: "summary_large_image",
});
</script>
