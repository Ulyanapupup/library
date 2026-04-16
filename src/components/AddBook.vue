<template>
  <div>
    <input v-model="title" placeholder="Название книги" />

    <select v-model="category">

      <option disabled value="">
        Выберите категорию
      </option>

      <option value="Программирование">
        Программирование
      </option>

      <option value="Художественная литература">
        Художественная литература
      </option>

    </select>

    <button @click="add"> Добавить книгу </button>
  </div>
</template>

<script>
  export default {
    data() {
      return {
        title: '',
        category: ''
      }
    },
    
    methods: {
      add() {
        if (!this.title || !this.category) {
          return
        }
      
        this.$emit('addBook',
          {
            title: this.title,
            category: this.category
          }
        )
        
        this.title = ''
        this.category = ''
      }
    }
  }
</script>