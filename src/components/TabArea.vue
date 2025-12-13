<script setup>
  defineProps({
    modelValue: String
  });

  defineEmits(['update:modelValue']);
</script>
<template>
  <!-- 模式選單 -->
  <div class="mode-selector">
    <button 
      class="mode-btn" 
      :class="{ active: modelValue === 'basic' }"
      @click="$emit('update:modelValue', 'basic')"
    >
      基礎
    </button>
    <button 
      class="mode-btn" 
      :class="{ active: modelValue === 'advanced' }"
      @click="$emit('update:modelValue', 'advanced')"
    >
      進階
    </button>
  </div>  
</template>
<style scoped>
.mode-selector {
  position: fixed;
  top: 60px;
  left: 0;
  right: 0;
  z-index: 999;
  display: flex;
  justify-content: space-between;
  padding: 15px 20px;
  background-color: #2a2a2a;
  border-bottom: 1px solid #3a3a3a;
}

.mode-btn {
  flex: 1;
  padding: 8px 24px;
  border: 1px solid #4a4a4a;
  background-color: #1a1a1a;
  color: #999;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.2s ease;
  font-size: 14px;
  
  &:hover {
    background-color: #333;
    color: #fff;
  }
  
  &.active {
    background-color: #4a90e2;
    color: #fff;
    border-color: #4a90e2;
  }
}
</style>