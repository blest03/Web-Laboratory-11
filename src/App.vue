<template>
  <div id="app">
    <SimpleHeader />
    <main>
      <router-view />
    </main>
    <footer style="text-align: center; margin-top: 2rem;">
      <p>© 2026 Моё приложение</p>
    </footer>
  </div>
</template>

<script setup>
import SimpleHeader from './components/SimpleHeader.vue'
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}
main {
  min-height: 70vh;
  padding: 1rem;
}
</style>