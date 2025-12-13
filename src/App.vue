<script setup>
import { onMounted, ref, watch } from 'vue';
import menuDataJson from './assets/api/data.json';
import multiMenuDataJson from './assets/api/data2.json';
import Ball from './components/Ball.vue';
import CombineBall from './components/CombineBall.vue';
import Header from './components/Header.vue';
import Menu from './components/Menu.vue';
import MultiMenu from './components/MultiMenu.vue';
import TabArea from './components/TabArea.vue';

const STORAGE_KEY_MODE = 'menu_mode';

const isMenuOpen = ref(false);
const menuData = ref(menuDataJson);
const multiMenuData = ref(multiMenuDataJson);

// 從 localStorage 讀取模式，預設為 'basic'
const mode = ref('basic');

// 初始化時從 localStorage 讀取
onMounted(() => {
  const savedMode = localStorage.getItem(STORAGE_KEY_MODE);
  if (savedMode) mode.value = savedMode;
});

// 監聽 mode 變化並保存到 localStorage
watch(mode, (newMode) => {
  localStorage.setItem(STORAGE_KEY_MODE, newMode);
});

// 切換選單函數
const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value;
};
</script>

<template>
  <Header @toggle-menu="toggleMenu" />
  <TabArea v-model="mode" />
  
  <!-- 基礎模式：顯示 Menu -->
  <Menu 
    v-if="mode === 'basic'"
    :is-open="isMenuOpen" 
    :menu-data="menuData" 
    @close="isMenuOpen = false"
  />
  
  <!-- 進階模式：顯示 MultiMenu -->
  <MultiMenu 
    v-if="mode === 'advanced'"
    :is-open="isMenuOpen" 
    :menu-data="multiMenuData" 
    @close="isMenuOpen = false"
  />
  
  <Ball v-if="mode === 'basic'" />
  <CombineBall v-if="mode === 'advanced'" />
</template>
