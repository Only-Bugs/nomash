<template>
  <div class="container mt-5">
    <div class="row">
      <div class="col-md-6 offset-md-3">
        <h1 class="text-center">Login</h1>
        <form @submit.prevent="handleLogin">
          <div class="mb-3">
            <label for="username" class="form-label">Username</label>
            <input v-model="username" type="text" id="username" class="form-control" required />
          </div>
          <div class="mb-3">
            <label for="password" class="form-label">Password</label>
            <input v-model="password" type="password" id="password" class="form-control" required />
          </div>
          <div class="text-center">
            <button type="submit" class="btn btn-primary">Login</button>
          </div>
          <div v-if="error" class="text-danger text-center mt-2">{{ error }}</div>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter, useRoute } from 'vue-router'

const validUser = { username: 'admin', password: 'password123' }

const username = ref('')
const password = ref('')
const error = ref(null)

const router = useRouter()
const route = useRoute()

const handleLogin = () => {
  if (username.value === validUser.username && password.value === validUser.password) {
    localStorage.setItem('isAuthenticated', 'true')

    // redirect back to where they wanted, default to Home
    const redirectPath = route.query.redirect || '/'
    router.push(redirectPath)
  } else {
    error.value = 'Invalid username or password'
  }
}
</script>
