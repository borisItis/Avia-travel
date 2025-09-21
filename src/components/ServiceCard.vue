<script setup>
const props = defineProps({
  image: String,
  title: String,
  description: String,
});
</script>

<template>
  <div class="services__card">
    <img class="services__card-img" :src="props.image" alt="" />
    <h6 class="services__card-title">{{ props.title }}</h6>
    <p class="services__card-description">{{ props.description }}</p>
  </div>
</template>

<style scoped>
.services__card {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin: 0 auto;
  gap: 1rem;
  padding: 2rem 0.75rem 1.75rem;
  border-radius: 2.25rem;
  max-width: 12.75rem;
  width: 100%;
}

.services__card:hover {
  box-shadow: 0px 1.85px 3.15px 0px #111111;
}

.services__card-img {
  width: 7.5rem;
}

.services__card-title {
  color: #1e1d14;
  font-weight: 600;
  font-size: 1.25rem;
}

.services__card-description {
  color: #5e6282;
  font-size: 1rem;
  line-height: 150%;
}
</style>
