<template>
  <div>
    <nav>
      <router-link to="/">
        Главная
      </router-link>
      |
      <router-link to="/books">
        Список книг
      </router-link>
    </nav>
    <hr>
    <router-view />
  </div>
</template>

<style>
  nav {
    background-color: #f5f5f5;
    padding: 12px;
    border-bottom: 1px solid #ddd;
  }

  nav a {
    margin: 0 10px;
    text-decoration: none;
    font-weight: bold;
    color: #333;
  }

  nav a.router-link-active {
    color: #aa3bff;
  }

  h1, h2 {
    margin-top: 20px;
  }

  input,
  select {
    padding: 6px;
    margin: 5px;
    font-size: 14px;
  }

  button {
    padding: 6px 12px;
    margin: 5px;
    background-color: #aa3bff;
    color: white;
    border: none;
    cursor: pointer;
  }

  button:hover {
    background-color: #8d2ed1;
  }

  .book-item {
    border: 1px solid #ddd;
    padding: 10px;
    margin: 10px auto;
    width: 400px;
    text-align: left;
    border-radius: 6px;
    background-color: #fafafa;
  }

  .book-item a {
    color: #aa3bff;
    text-decoration: none;
  }

  .book-item a:hover {
    text-decoration: underline;
  }
</style>