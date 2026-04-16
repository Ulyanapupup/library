<template>
  <div>
    <h2>
      Детали книги
    </h2>
    <p>ID: {{ id }}</p>
    <p>Название книги: {{ book.title }}</p>
    <p>Категория: {{ book.category }}</p>
  </div>
</template>

<script>
  export default {
    props: ['id'],

    data() {
      return {
        book: {
          title: '',
          category: '' 
        }
      }
    },
    
    created() {
      const books = [
        {
          id: 1,
          title: 'JavaScript основы',
          category: 'Программирование'
        },
        {
          id: 2,
          title: 'Война и мир',
          category: 'Художественная литература'
        }
      ]
      
      this.book = books.find(b => b.id == this.id)
    }
  }
</script>