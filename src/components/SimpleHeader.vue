<template>
  <header style="background: #42b983; padding: 1rem;">
    <nav style="display: flex; gap: 1.5rem; justify-content: center;"flex-wrap: nowrap;>
      <router-link to="/" style="color: white; text-decoration: none; font-weight: bold;">Главная</router-link>
      <router-link to="/about" style="color: white; text-decoration: none; font-weight: bold;">О нас</router-link>
      <router-link to="/contacts" style="color: white; text-decoration: none; font-weight: bold;">Контакты</router-link>
      <router-link to="/profile" style="color: white; text-decoration: none; font-weight: bold;">Профиль</router-link>
    </nav>
  </header>
</template>

<style scoped>
.router-link-active {
  text-decoration: underline;
  background: #2c6e4f;
  padding: 0.2rem 0.5rem;
  border-radius: 5px;
}

</style>