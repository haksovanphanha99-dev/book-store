<script setup>
import BookCard from './BookCard.vue'

const books = [
  { id: 1, title: 'Learn Vue', author: 'Sample Author', price: 12, color: '#2f5d62' },
  { id: 2, title: 'Khmer Stories', author: 'Sample Author', price: 8.5, color: '#b4532a' },
  { id: 3, title: 'English Grammar', author: 'Sample Author', price: 10, color: '#5b3a5e' },
  { id: 4, title: 'Kids Adventure', author: 'Sample Author', price: 6, color: '#8a6d1d' },
]
</script>

<template>
  <section class="list">
    <h2>Popular books</h2>
    <div class="grid">
      <BookCard
        v-for="book in books"
        :key="book.id"
        :title="book.title"
        :author="book.author"
        :price="book.price"
        :color="book.color"
      />
    </div>
  </section>
</template>

<style scoped>
.list {
  margin-top: 48px;
}
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 20px;
}
</style>