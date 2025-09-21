<script setup></script>

<template>
  <nav class="nav">
    <a class="nav__logo" href="">
      <img class="nav__logo-img" src="../assets/Logo.svg" alt="" />
    </a>
    <div class="nav__right">
      <ul class="nav__list">
        <li class="nav__list-item">Desitnations</li>
        <li class="nav__list-item">Hotels</li>
        <li class="nav__list-item">Flights</li>
        <li class="nav__list-item">Bookings</li>
      </ul>
      <div class="nav__buttons">
        <button class="nav__button">Login</button>
        <button class="nav__button nav__button--signup">Sign up</button>
      </div>
      <div class="nav__lang">EN</div>
    </div>
  </nav>
</template>

<style scoped>
.nav {
  color: #212832;
  display: flex;
  justify-content: space-between;
  align-items: center;
  max-width: 72.5rem;
  width: 100%;
  margin: 0 auto;
  gap: 1rem;
}

.nav__logo {
  max-width: 7.125rem;
  width: 100%;
}

.nav__logo-img {
  width: 100%;
}

.nav__right {
  display: flex;
  gap: 2rem;
  align-items: center;
}

.nav__list {
  display: flex;
  list-style: none;
  gap: 4rem;
}

.nav__list-item {
  cursor: pointer;
  font-size: 1.0625rem;
  padding: 0.25rem;
}

.nav__list-item:hover {
  background: #e4eaf1;
  color: #18212e;
}

.nav__buttons {
  display: flex;
  gap: 2rem;
}

.nav__button {
  font-weight: 500;
  font-size: 1.0625rem;
  padding: 0.5625rem 1.375rem;
  border-radius: 0.3125rem;
  background: none;
  border: none;
}

.nav__button--signup {
  border: 1px solid #212832;
}

.nav__lang {
  padding: 0.25rem 0.5rem;
}

.nav__button,
.nav__lang,
.nav__button--signup:hover {
  cursor: pointer;
}
</style>
