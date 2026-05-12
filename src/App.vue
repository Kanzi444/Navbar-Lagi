<script setup lang="ts">
import Navbar from './components/Navbar.vue'
import Login from './components/Login.vue'
import Foto from './components/foto.jpg'
</script>

<template>
  <header>
    <img alt="Vue logo" class="logo" src="./assets/po0.jpg" width="125" height="125" />
    <div class="wrapper">
      <Navbar msg="You did it!" />
    </div>
    
  </header>
<login/>
<div class="apa">
<About/>
<router-view />
</div>
</template>

<style scoped>
header {
  line-height: 1.5;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
  border-radius:50%;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    
    background:black;
  }

  .logo {
    margin: 0 ;
    
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }
}
</style>
