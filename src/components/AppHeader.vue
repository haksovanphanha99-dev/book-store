<script setup>
import { ref } from 'vue'

const open = ref(false)
</script>

<template>
  <header class="header">
    <h2>BOOK STORE</h2>
    <button type="button" class="toggle" aria-label="Menu" :aria-expanded="open" @click="open = !open">
      ☰
    </button>
    <nav :class="{ open }" @click="open = false">
      <RouterLink to="/">Home</RouterLink>
      <RouterLink to="/about">About</RouterLink>
      <RouterLink to="/contact">Contact</RouterLink>
      <RouterLink to="/products">Products</RouterLink>
    </nav>
  </header>
</template>

<style scoped>
.header {
  position: sticky;
  top: 0;
  z-index: 1000;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  padding: 0 24px;
  background: #222;
  color: white;
}
nav {
  display: flex;
  gap: 16px;
}
a {
  color: white;
  text-decoration: none;
}
a.router-link-exact-active {
  color: #42b883;
}
.toggle {
  display: none;
  border: none;
  background: none;
  color: white;
  font-size: 28px;
  cursor: pointer;
}

@media (max-width: 640px) {
  .header { padding: 0 16px; }
  .toggle { display: block; }
  nav {
    display: none;
    position: absolute;
    top: 100%;
    left: 0;
    right: 0;
    flex-direction: column;
    padding: 8px 16px 16px;
    background: #222;
  }
  nav.open { display: flex; }
}
</style>