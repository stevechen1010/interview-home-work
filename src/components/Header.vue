<script setup>
defineEmits(['toggle-menu', 'toggle-multi-menu'])
</script>

<template>
  <header class="header">
    <button class="menu-btn" @click="$emit('toggle-menu')">
      <div class="bar"></div>
      <div class="bar"></div>
      <div class="bar"></div>
    </button>
  </header>
</template>

<style scoped>
.header {
  position: fixed;
  top: 0;
  z-index: 1000;
  width: 100%;
  height: 60px;
  background-color: white;
  display: flex;
  justify-content: flex-end; /* 將按鈕靠右 */
  align-items: center;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.menu-btn {
  width: 40px;
  height: 40px;
  margin-right: 0.5rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  background: transparent;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 4px;
  padding: 8px;
}

.bar {
  width: 20px;
  margin: 1px 0;
  height: 1px;
  background-color: #333;
}
</style>

