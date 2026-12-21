<script setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { books } from '../data/books'
import { bookDetails } from '../data/bookDetails'

const route = useRoute()
const book = computed(() => books.find((b) => b.id === Number(route.params.id)))
const info = computed(() => bookDetails[route.params.id])
</script>

<template>
  <RouterLink to="/products">&larr; Back to books</RouterLink>

  <div v-if="book" class="detail">
    <img v-if="book.image" :src="book.image" :alt="book.title" class="cover" />
    <div v-else class="cover" :style="{ background: book.color }">{{ book.title }}</div>

    <div class="info">
      <h1>{{ book.title }}</h1>
      <p>Author: {{ book.author }}</p>
      <p>Category: {{ book.category }}</p>
      <h2>${{ book.price.toFixed(2) }}</h2>

      <div v-if="info">
        <p :class="info.stock > 0 ? 'in' : 'out'">
          {{ info.stock > 0 ? `In stock (${info.stock})` : 'Out of stock' }}
        </p>
        <h3>Description</h3>
        <p>{{ info.description }}</p>
        <ul>
          <li><strong>Publisher:</strong> {{ info.publisher }}</li>
          <li><strong>Year:</strong> {{ info.year }}</li>
          <li><strong>Pages:</strong> {{ info.pages }}</li>
          <li><strong>Language:</strong> {{ info.language }}</li>
        </ul>
      </div>
    </div>
  </div>
  <p v-else>Book not found.</p>
</template>

<style scoped>
.detail {
  display: flex;
  flex-wrap: wrap;
  gap: 32px;
  margin-top: 24px;
}
.cover {
  display: grid;
  place-items: center;
  width: 260px;
  max-width: 100%;
  height: 360px;
  border-radius: 12px;
  color: white;
  font-size: 24px;
  text-align: center;
  object-fit: cover;
}
.info {
  flex: 1 1 280px;
  max-width: 480px;
  line-height: 1.7;
}
.in { color: #2e7d32; }
.out { color: #c62828; }
</style>