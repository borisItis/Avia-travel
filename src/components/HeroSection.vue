<script setup></script>

<template>
  <section class="hero">
    <div class="hero__content">
      <h6 class="hero__subtitle">Best Destinations around the world</h6>
      <h1 class="hero__title">Travel, enjoy and live a new and full life</h1>
      <p class="hero__description">
        Built Wicket longer admire do barton vanity itself do in it. Preferred
        to sportsmen it engrossed listening. Park gate sell they west hard for
        the.
      </p>

      <div class="hero__buttons">
        <button class="button button--primary">Find out more</button>
        <button class="button button--secondary">
          <span class="play">▶</span>Play Demo
        </button>
      </div>
    </div>
    <div class="hero__image">
      <img src="../assets/Traveller.svg" alt="Traveler" />
    </div>
  </section>
</template>

<style>
.hero {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 4rem 2rem;
  max-width: 120rem;
  margin: 0 auto;
}

.hero__content {
  max-width: 39.375rem;
  padding-left: 9.25rem;
}

.hero__subtitle {
  font-size: 1.25rem;
  font-weight: 700;
  text-transform: uppercase;
  color: #df6951;
  margin-bottom: 1.5rem;
}

.hero__title {
  font-size: 5.25rem;
  font-weight: 700;
  line-height: 5.563rem;
  color: #181e4b;
  letter-spacing: -4%;
  margin-bottom: 1.875rem;
}

.hero__description {
  color: #5e6282;
  line-height: 1.875rem;
  font-size: 1rem;
  margin-bottom: 2.125rem;
}

.hero__buttons {
  display: flex;
  align-items: center;
  gap: 2.75rem;
}

.button {
  padding: 0.938rem 1.563rem;
  font-size: 1.125rem;
  border-radius: 0.5rem;
  cursor: pointer;
  border: none;
  font-weight: 500;
}

.button--primary {
  background-color: #f1a501;
  color: white;
}

.button--primary:hover {
  background-color: #ffae00;
}

.button--secondary {
  position: relative;
  background: none;
  border: none;
  font-size: 1.063rem;
  font-weight: 400;
  color: #686d77;
}

.play {
  display: inline-flex;
  color: #fff;
  margin: 1rem;
  background: #df6951;
  border: 0.938rem solid #df6951;
  border-radius: 50%;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.2s ease;
}

.play:hover {
  transform: scale(1.04);
  background-color: #e48977;
}

.hero__image img {
  max-width: 47.813rem;
}
</style>
