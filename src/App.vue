<template>
  <div class="app-layout">

    <WebImplementation @navigate="currentPage = $event" />

    <Header :title="pageTitles[currentPage]" />

    <div class="content">
      <Home v-if="currentPage === 'home'" />

      <About v-if="currentPage === 'about'" />

      <Gallery v-if="currentPage === 'gallery'" />
    </div>

    <Footer />

  </div>
</template>

<script setup>
  import { ref } from 'vue'

  import WebImplementation from "./components/WebImplementation.vue"
  import Home from "./components/pages/Home.vue"
  import About from "./components/pages/About.vue"
  import Gallery from "./components/pages/Gallery.vue"
  import Header from './components/Header.vue'
  import Footer from './components/Footer.vue'

  const currentPage = ref("home")

  const pageTitles = {
  home: "Home",
  about: "About",
  gallery: "Gallery"
}
</script>

<style scoped>
.app-layout {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.content {
  flex: 1;
}
</style>