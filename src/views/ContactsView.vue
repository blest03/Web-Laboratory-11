<template>
  <div class="contacts">
    <h1>Контакты</h1>
    <p>Свяжитесь с нами любым способом:</p>
    <div class="contact-item">Телефон: +7 (123) 456-78-90</div>
    <div class="contact-item">Email: student@tpu.ru </div>
    <button @click="showAlert">Нажми, чтобы поздороваться</button>
    <p v-if="clicked">Спасибо за внимание!</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const clicked = ref(false)

function showAlert() {
  clicked.value = true
  alert('Привет! Рады тебя видеть.')
}
</script>

<style scoped>
.contacts {
  text-align: center;
}
.contact-item {
  margin: 0.5rem 0;
  font-size: 1.1rem;
}
button {
  margin-top: 1rem;
  padding: 0.5rem 1rem;
  background: #42b983;
  border: none;
  color: white;
  border-radius: 6px;
  cursor: pointer;
}
</style>