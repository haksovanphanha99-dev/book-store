<script setup>
const year = new Date().getFullYear()
</script>

<template>
  <footer class="footer">
    <p>&copy; {{ year }} My Shop</p>
  </footer>
</template>

<style scoped>
.footer {
  text-align: center;
  padding: 16px;
  background: #222;
  color: white;
}
</style>