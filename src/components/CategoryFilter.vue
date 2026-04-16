<template>
  <div>
    <label>
      Категория:

      <select
        :value="selectedCategory"
        @change="change"
      >

        <option>
          Все категории
        </option>

        <option>
          Программирование
        </option>

        <option>
          Художественная литература
        </option>

      </select>
    </label>
  </div>
</template>

<script>
  export default {
    props: ['selectedCategory'],
    methods: {
      change(event) {
        this.$emit(
          'changeCategory',
          event.target.value
        )
      }
    }
  }
</script>