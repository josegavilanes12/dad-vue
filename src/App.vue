<template>
  <main class="container">
    <section class="card">
      <h1 class="title">Log in</h1>
      <TheLoginForm @submit="onSubmit" :loading="loading" />
    </section>
  </main>
</template>
<script setup>
import { ref } from "vue";
import TheLoginForm from "./components/TheLoginForm.vue";
const loading = ref(false);
function onSubmit(payload) {
  loading.value = true;
  setTimeout(() => {
    loading.value = false;
    alert(
      `Email: ${payload.email}\nPassword: ${"*".repeat(
        payload.password.length
      )}\nRemember: ${payload.remember}`
    );
  }, 800);
}
</script>
<style scoped></style>
