<template>
  <div>
    <h2>Список книг</h2>
    <CategoryFilter
      :selectedCategory="selectedCategory"
      @changeCategory="changeCategory"
    />

    <AddBook
      @addBook="addBook"
    />

    <BookList
      :books="filteredBooks"
    />
  </div>
</template>

<script>
  import BookList from '../components/BookList.vue'
  import AddBook from '../components/AddBook.vue'
  import CategoryFilter from '../components/CategoryFilter.vue'

  export default {

    components: {
        BookList,
        AddBook,
        CategoryFilter
    },

    data() {
        return {
          selectedCategory: 'Все категории',

          books: [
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
        }
    },

    computed: {
        filteredBooks() {
          if (this.selectedCategory === 'Все категории') {
            return this.books
          }

          return this.books.filter(
            book => book.category === this.selectedCategory
          )
        }
    },

    methods: {
      changeCategory(category) {
          this.selectedCategory = category
      },

      addBook(book) {
        book.id = this.books.length + 1
        this.books.push(book)
      }
    }
  }
</script>