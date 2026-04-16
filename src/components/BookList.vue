<template>
  <div>
    <h3>
      Список книг
    </h3>

    <BookItem
      v-for="book in books"
      :key="book.id"
      :book="book"
    />
  </div>
</template>

<script>
  import BookItem from './BookItem.vue'

  export default {
    components: {
      BookItem
    },
    props: ['books']
  }
</script>