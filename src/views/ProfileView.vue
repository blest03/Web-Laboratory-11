<template>
  <div class="profile">
    <h1>Профиль пользователя</h1>
    <div class="card">
      <p><strong>Имя:</strong> {{ userName }}</p>
      <p><strong>Роль:</strong> {{ role }}</p>
      <p><strong>Любимый фреймворк:</strong> {{ framework }}</p>
      <button @click="updateFramework">Изменить фреймворк</button>
      <p v-if="updated">Вы обновили информацию!</p>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      userName: 'Матвей',
      role: 'Студент',
      framework: 'Vue.js',
      updated: false
    }
  },
  methods: {
    updateFramework() {
      this.framework = 'React (шучу, люблю Vue!)'
      this.updated = true
      setTimeout(() => {
        this.updated = false
      }, 2000)
    }
  },
  mounted() {
    console.log('Страница профиля загружена (Options API)')
  }
}
</script>

<style scoped>
.profile {
  max-width: 500px;
  margin: 0 auto;
  background: #eef;
  padding: 1.5rem;
  border-radius: 20px;
}
.card {
  background: white;
  padding: 1rem;
  border-radius: 12px;
  margin-top: 1rem;
}
button {
  background: #2c3e50;
  color: white;
  border: none;
  padding: 0.4rem 0.8rem;
  border-radius: 5px;
  cursor: pointer;
}
</style>