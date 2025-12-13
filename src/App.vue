<script setup>
import { ref } from 'vue';
import menuDataJson from './assets/api/data.json';
import Ball from './components/Ball.vue';
import Header from './components/Header.vue';
import Menu from './components/Menu.vue';

const isMenuOpen = ref(false);
const menuData = ref(menuDataJson);

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value;
};
</script>

<template>
  <Header @toggle-menu="toggleMenu" />
  <Menu 
    :is-open="isMenuOpen" 
    :menu-data="menuData" 
    @close="isMenuOpen = false"
  />
  <Ball />
</template>
