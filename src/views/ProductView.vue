<script setup>
import { ref, computed } from 'vue'
import BookCard from '../components/BookCard.vue'
import { books } from '../data/books'

const search = ref('')
const category = ref('All')
const categories = ['All', 'Study', 'Story', 'Kids']

const filtered = computed(() => {
  const keyword = search.value.trim().toLowerCase()

  return books.filter((book) => {
    const matchText =
      book.title.toLowerCase().includes(keyword) ||
      book.author.toLowerCase().includes(keyword)
    const matchCategory = category.value === 'All' || book.category === category.value

    return matchText && matchCategory
  })
})
</script>

<template>
  <h1>All books</h1>

  <div class="filters">
    <input v-model="search" type="search" placeholder="Search by title or author..." />
    <select v-model="category">
      <option v-for="item in categories" :key="item">{{ item }}</option>
    </select>
  </div>

  <div v-if="filtered.length" class="grid">
    <BookCard
      v-for="book in filtered"
      :key="book.id"
      :id="book.id"
      :title="book.title"
      :author="book.author"
      :price="book.price"
      :color="book.color"
      :image="book.image"
    />
  </div>
  <p v-else>No books found.</p>
</template>

<style scoped>
.filters {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 24px;
}
input,
select {
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 16px;
}
input {
  flex: 1 1 220px;
}
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 20px;
}

@media (max-width: 640px) {
  .grid { grid-template-columns: repeat(2, 1fr); gap: 12px; }
  select { width: 100%; }
}
</style>