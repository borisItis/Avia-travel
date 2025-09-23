<script setup>
import Header from "./components/Header.vue";
import Hero from "./components/HeroSection.vue";
import ServicesSection from "./components/ServicesSection.vue";
import ServiceCard from "./components/ServiceCard.vue";
import Destination from "./components/Destination.vue";
import Booking from "./components/Booking.vue";
</script>

<template>
  <Header />
  <main>
    <Hero />
    <ServicesSection />
    <Destination />
  </main>
  <ServiceCard />
  <Booking />
</template>

<style scoped></style>
