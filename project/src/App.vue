<script setup>
import { RouterLink, RouterView } from 'vue-router'

</script>

<template>
  <header>
    <nav>
      <RouterLink to="/">Página Principal</RouterLink>
      <br>
      <RouterLink to="/about">Catálogo</RouterLink>
    </nav>
  </header>

  <RouterView />
</template>

<style scoped>

</style>
