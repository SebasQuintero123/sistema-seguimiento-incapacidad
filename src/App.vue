<template>
  <h1>App funcionando 🚀</h1>
</template>

<script setup>
import { registerUser } from './services/authService'

// SOLO para pruebas (luego bórralo)
registerUser("test3@test.com", "123456")
  .then(user => console.log("Usuario creado:", user))
  .catch(err => console.error(err))
</script>