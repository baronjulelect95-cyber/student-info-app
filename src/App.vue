<template>
  <div id="app">
    <HeaderComponent />
    <router-view />
  </div>
</template>

<script>
import HeaderComponent from './components/HeaderComponent.vue'
export default { components: { HeaderComponent } }
</script>

<style>
body {
  font-family: Arial, sans-serif;
  margin: 0;
  background: #eef2f5;
}
#app {
  min-height: 100vh;
}
</style>
