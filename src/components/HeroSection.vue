<template>
  <section class="hero">
    <div class="text">
      <span class="tag">Welcome to our bookstore</span>
      <h1>Find your next favorite book</h1>
      <p>
        Explore stories, study guides and children's books in English and Khmer.
        Something good to read for everyone.
      </p>
      <div class="actions">
        <RouterLink to="/products" class="btn primary">Browse books</RouterLink>
        <RouterLink to="/about" class="btn outline">About us</RouterLink>
      </div>
    </div>

    <div class="books" aria-hidden="true">
      <span class="book one"></span>
      <span class="book two"></span>
      <span class="book three"></span>
      <span class="book four"></span>
    </div>
  </section>
</template>

<style scoped>
.hero {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 40px;
  padding: 56px 40px;
  border-radius: 16px;
  background: #fbf5ea;
  color: #2b2118;
}
.text {
  flex: 1 1 320px;
}
.tag {
  color: #b4532a;
  font-weight: bold;
}
h1 {
  margin: 12px 0;
  font-size: clamp(32px, 5vw, 52px);
  line-height: 1.15;
  color: #2b2118;
}
p {
  max-width: 480px;
  line-height: 1.7;
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 24px;
}
.btn {
  padding: 12px 24px;
  border: 2px solid #b4532a;
  border-radius: 8px;
  text-decoration: none;
  font-weight: bold;
}
.primary {
  background: #b4532a;
  color: white;
}
.outline {
  color: #b4532a;
}
.books {
  display: flex;
  align-items: flex-end;
  gap: 8px;
  margin: 0 auto;
  border-bottom: 10px solid #6b4a32;
  padding: 0 16px;
}
.book {
  width: 42px;
  border-radius: 4px 4px 0 0;
}
.one { height: 180px; background: #2f5d62; }
.two { height: 220px; background: #b4532a; }
.three { height: 160px; background: #d9a441; }
.four { height: 200px; background: #5b3a5e; }
</style>