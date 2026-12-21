<script setup>
defineProps({
  title: String,
  author: String,
  price: Number,
  color: String,
  image: String,
  id: Number,
})
</script>

<template>
  <article class="card">
    <img v-if="image" :src="image" :alt="title" class="cover" />
    <div v-else class="cover" :style="{ background: color }">{{ title }}</div>

    <h3>{{ title }}</h3>
    <p class="author">{{ author }}</p>
    <div class="bottom">
      <strong>${{ price.toFixed(2) }}</strong>
      <button type="button">Add to cart</button>
    </div>
    <RouterLink :to="`/products/${id}`" class="details">View details</RouterLink>
  </article>
</template>

<style scoped>
.card {
  display: flex;
  flex-direction: column;
  padding: 16px;
  border: 1px solid #e5ddd0;
  border-radius: 12px;
  background: white;
  color: #2b2118;
}
.cover {
  display: grid;
  place-items: center;
  height: 220px;
  padding: 16px;
  border-radius: 8px;
  color: white;
  font-size: 20px;
  text-align: center;
}
img.cover {
  width: 100%;
  padding: 0;
  object-fit: cover;
}
h3 {
  margin: 12px 0 4px;
  color: #2b2118;
}
.author {
  margin: 0 0 12px;
  color: #6f6257;
}
.bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: auto;
}
button {
  padding: 8px 12px;
  border: none;
  border-radius: 6px;
  background: #b4532a;
  color: white;
  cursor: pointer;
}

@media (max-width: 640px) {
  .card { padding: 10px; }
  .cover { height: 160px; font-size: 16px; }
  .bottom { flex-direction: column; gap: 8px; }
  button { width: 100%; }
}
</style>