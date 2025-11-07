<template>
  <form @submit.prevent="handle" novalidate>
    <label class="label">
      Email
      <input
        class="input"
        type="email"
        v-model.trim="email"
        inputmode="email"
        autocomplete="email"
        required
      />
    </label>
    <label class="label">
      Password
      <div class="password">
        <input
          class="input"
          :type="show ? 'text' : 'password'"
          v-model="password"
          autocomplete="current-password"
          required
          minlength="6"
        />
        <button class="toggle" type="button" @click="show = !show">
          {{ show ? "Hide" : "Show" }}
        </button>
      </div>
    </label>
    <div class="row">
      <label class="checkbox">
        <input type="checkbox" v-model="remember" />
        <span>Remember me</span>
      </label>
      <a class="link" href="#">Forgot your password?</a>
    </div>
    <button class="button" :disabled="!valid || loading">
      <span v-if="loading">Signing in…</span>
      <span v-else>Sign in</span>
    </button>
  </form>
</template>

<script setup>
import { computed, ref } from "vue";
const props = defineProps({ loading: { type: Boolean, default: false } });
const emit = defineEmits(["submit"]);
const email = ref("");
const password = ref("");
const remember = ref(false);
const show = ref(false);
const valid = computed(
  () =>
    email.value.length > 3 &&
    email.value.includes("@") &&
    password.value.length >= 6
);
function handle() {
  if (!valid.value) return;
  emit("submit", {
    email: email.value,
    password: password.value,
    remember: remember.value,
  });
}
</script>

<style scoped>
.password {
  position: relative;
}
.toggle {
  position: absolute;
  right: 0.5rem;
  top: 50%;
  transform: translateY(-50%);
  background: transparent;
  border: 0;
  font: inherit;
  padding: 0.25rem 0.5rem;
  cursor: pointer;
}
.row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 1rem;
}
.checkbox {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}
.link {
  font-size: 0.875rem;
  text-decoration: underline;
  color: cornflowerblue;
}
</style>
