<script setup></script>

<template>
  <section class="destination">
    <div class="destination__top">
      <h6 class="destination__subtitle">Top Selling</h6>
      <h2 class="destination__title">Top Destinations</h2>
    </div>
    <div class="destination__cards">
      <div class="destination__card">
        <div class="destination__card-image-wrapper">
          <img
            src="../assets/Rome.png"
            alt="Rome"
            class="destination__card-image"
          />
        </div>
        <div class="destination__card-content">
          <div class="destination__card-info">
            <h6 class="destination__card-title">Rome, Italy</h6>
            <p class="destination__card-price">$5,42k</p>
          </div>
        </div>
        <div class="destination__card-details">
          <img src="../assets/Vector.svg" alt="Vector" />
          <p class="destination__card-text">10 Days Trip</p>
        </div>
      </div>
      <div class="destination__card">
        <div class="destination__card-image-wrapper">
          <img
            src="../assets/London.png"
            alt="Rome"
            class="destination__card-image"
          />
        </div>
        <div class="destination__card-content">
          <div class="destination__card-info">
            <h6 class="destination__card-title">London, UK</h6>
            <p class="destination__card-price">$4.2k</p>
          </div>
        </div>
        <div class="destination__card-details">
          <img src="../assets/Vector.svg" alt="Vector" />
          <p class="destination__card-text">12 Days Trip</p>
        </div>
      </div>
      <div class="destination__card">
        <div class="destination__card-image-wrapper">
          <img
            src="../assets/Europe.png"
            alt="Rome"
            class="destination__card-image"
          />
        </div>
        <div class="destination__card-content">
          <div class="destination__card-info">
            <h6 class="destination__card-title">Full Europe</h6>
            <p class="destination__card-price">$15k</p>
          </div>
        </div>
        <div class="destination__card-details">
          <img src="../assets/Vector.svg" alt="Vector" />
          <p class="destination__card-text">28 Days Trip</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.destination {
  margin-bottom: 7.75rem;
  padding: 0 10.625rem;
  text-align: center;
}

.destination__top {
  display: flex;
  flex-direction: column;
  gap: 0.625rem;
  margin-bottom: 3.25rem;
}

.destination__subtitle {
  color: #5e6282;
  font-size: 1.125rem;
  font-weight: 600;
  line-height: 150%;
}

.destination__title {
  color: #14183e;
  font-weight: bold;
  font-size: 3.125rem;
  line-height: 130%;
}

.destination__cards {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
}

.destination__card {
  display: flex;
  flex-direction: column;
  background: #fff;
  width: 19.625rem;
  border-radius: 1rem;
  box-shadow: 0 0.25rem 1.25rem rgba(0, 0, 0, 0.08);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.destination__card:hover {
  transform: translateY(-0.2rem);
  box-shadow: 0 0.375rem 1.875rem rgba(0, 0, 0, 0.1);
}

.destination__card-image-wrapper {
  height: 21rem;
  overflow: hidden;
  border-top-left-radius: 1.25rem;
  border-top-right-radius: 1.25rem;
}

.destination__card-image {
  width: 100%;
  object-fit: cover;
}

.destination__card-content {
  display: flex;
  flex-direction: column;
  gap: 0.625rem;
  padding: 0.938rem;
}

.destination__card-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.destination__card-title,
.destination__card-price {
  font-family: "Poppins";
  font-size: 1.125rem;
  font-weight: 400;
  line-height: 125%;
  color: #5e6282;
}

.destination__card-details {
  display: flex;
  align-items: center;
  gap: 0.938rem;
  padding: 0.938rem;
  font-size: 1rem;
  font-weight: 400;
  line-height: 125%;
  font-family: "Poppins";
  color: #5e6282;
}
</style>
