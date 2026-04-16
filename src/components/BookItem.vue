<template>
  <div class="book-item">
    <p>Название книги: {{ book.title }}</p>
    <p>Категория: {{ book.category }}</p>

    <router-link :to="`/books/${book.id}`">
      Подробнее
    </router-link>
    <hr>
  </div>
</template>

<script>
  export default {
    props: ['book']
  }
</script>