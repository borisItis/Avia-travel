<script setup></script>

<template>
  <section class="booking">
    <div class="booking__container">
      <div class="booking__content">
        <div class="booking__top">
          <h6 class="booking__subtitle">Easy and Fast</h6>
          <h3 class="booking__title">
            Book Your Next Trip <br />
            In 3 Easy Steps
          </h3>
        </div>
        <div class="booking__list">
          <div class="booking__list-item">
            <div class="booking__list-image">
              <img src="../assets/Group7.svg" alt="Choose Destination" />
            </div>
            <div class="booking__list-content">
              <h6 class="booking__list-title">Choose Destination</h6>
              <p class="booking__list-description">
                Lorem ipsum dolor sit amet, consectetur adipiscing elit. Urna,
                tortor tempus.
              </p>
            </div>
          </div>
          <div class="booking__list-item">
            <div class="booking__list-image">
              <img src="../assets/Group12.svg" alt="Make payment" />
            </div>
            <div class="booking__list-content">
              <h6 class="booking__list-title">Make Payment</h6>
              <p class="booking__list-description">
                Lorem ipsum dolor sit amet, consectetur adipiscing elit. Urna,
                tortor tempus.
              </p>
            </div>
          </div>
          <div class="booking__list-item">
            <div class="booking__list-image">
              <img src="../assets/Group11.svg" alt="Reach airport" />
            </div>
            <div class="booking__list-content">
              <h6 class="booking__list-title">
                Reach Airport on Selected Date
              </h6>
              <p class="booking__list-description">
                Lorem ipsum dolor sit amet, consectetur adipiscing elit. Urna,
                tortor tempus.
              </p>
            </div>
          </div>
        </div>
      </div>
      <div class="booking__image">
        <img src="../assets/Image.png" alt="" />
      </div>
    </div>
  </section>
</template>

<style scoped>
.booking {
  padding: 0 10.625rem;
}

.booking__container {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 2rem;
}

.booking__content {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.booking__top {
  display: flex;
  flex-direction: column;
  gap: 0.938rem;
}

.booking__subtitle {
  color: #5e6282;
  font-size: 1.125rem;
  font-weight: 600;
  line-height: 100%;
}

.booking__title {
  color: #14183e;
  font-weight: 700;
  font-size: 3.125rem;
  line-height: 100%;
}

.booking__list {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.booking__list-item {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.booking__list-image {
  width: 2.938rem;
  height: 2.938rem;
}

.booking__list-content {
  display: flex;
  flex-direction: column;
  gap: 0.625rem;
}

.booking__list-title {
  font-family: "Poppins";
  color: #5e6282;
  font-weight: 700;
  font-size: 1rem;
  line-height: 125%;
}

.booking__list-description {
  font-family: "Poppins";
  color: #5e6282;
  font-size: 1rem;
  font-weight: 400;
  line-height: 125%;
}

.booking__image {
  width: 30.313rem;
  height: 28.688rem;
}
</style>
