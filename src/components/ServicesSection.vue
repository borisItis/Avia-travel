<script setup>
import ServiceCard from "./ServiceCard.vue";
import cardImage1 from "../assets/Group48.svg";
import cardImage2 from "../assets/Group51.svg";
import cardImage3 from "../assets/Group50.svg";
import cardImage4 from "../assets/Group49.svg";
</script>

<template>
  <section class="services">
    <div class="services__top">
      <h6 class="services__subtitle">CATEGORY</h6>
      <h2 class="services__title">We Offer Best Services</h2>
    </div>
    <div class="services__cards">
      <ServiceCard
        :image="cardImage1"
        title="Calculated Weather"
        description="Built Wicket longer admire do barton vanity itself do in it."
      />
      <ServiceCard
        :image="cardImage2"
        title="Best Flights"
        description="Engrossed listening. Park gate sell they west hard for the."
      />
      <ServiceCard
        :image="cardImage3"
        title="Local Events"
        description="Barton vanity itself do in it. Preferd to men it engrossed listening."
      />
      <ServiceCard
        :image="cardImage4"
        title="Customization"
        description="We deliver outsourced
aviation services for
military customers"
      />
    </div>
  </section>
</template>

<style scoped>
.services {
  margin-bottom: 7.75rem;
  padding: 0 10.625rem;
  text-align: center;
}

.services__top {
  display: flex;
  flex-direction: column;
  gap: 0.625rem;
  margin-bottom: 3.25rem;
}

.services__subtitle {
  color: #5e6282;
  font-size: 1.125rem;
  font-weight: 600;
  line-height: 150%;
}

.services__title {
  color: #14183e;
  font-weight: bold;
  font-size: 3.125rem;
  line-height: 130%;
}

.services__cards {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
}
</style>
