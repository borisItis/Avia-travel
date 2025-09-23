<script setup></script>

<template>
  <section class="booking">
    <div class="booking__top">
      <h6 class="booking__subtitle">Easy and Fast</h6>
      <h3 class="booking__title">Book your next trip in 3 easy steps</h3>
    </div>
    <div class="booking__item">
      <div class="booking__items">
        <div class="booking__item-image">
          <img src="../assets/Group7.svg" alt="" />
        </div>
        <div class="booking__item-content">
          <h6 class="booking__item-title">Choose Destination</h6>
          <p class="booking__item-description">
            Lorem ipsum dolor sit amet, consectetur adipiscing elit. Urna,
            tortor tempus.
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.booking {
  margin-bottom: 7.75rem;
  padding: 0 10.625rem;
}

.booking__subtitle {
  font-family: "Poppins";
  font-weight: 600;
  font-size: 1.125rem;
  color: #5e6282;
  margin-bottom: 0.938rem;
}

.booking__title {
  color: #14183e;
  font-weight: 700;
  font-size: 3.125rem;
  line-height: 100%;
  margin-bottom: 1.875rem;
}

.booking__items {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1.25rem;
}

.booking__item-content {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.booking__item-title {
  font-family: "Poppins";
  color: #5e6282;
  font-weight: 700;
  font-size: 1rem;
  line-height: 125%;
}

.booking__item-description {
  font-family: "Poppins";
  color: #5e6282;
  font-weight: 400;
  font-size: 1rem;
  line-height: 125%;
}
</style>
