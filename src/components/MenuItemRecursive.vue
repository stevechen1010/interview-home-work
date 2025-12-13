<script setup>
import { computed } from 'vue';

const props = defineProps({
  item: Object,
  level: Number,
  expandedItems: Object,
  selectedItem: String
});

const emit = defineEmits(['toggle-expand', 'select-item']);

// 檢查當前項目是否展開
const isExpanded = computed(() => {
  return props.expandedItems[props.item.key] || false;
});

// 檢查當前項目是否被選中
const isSelected = computed(() => {
  return props.selectedItem === props.item.key;
});

// 計算縮排（每層增加 20px）
const paddingLeft = computed(() => {
  return 20 + (props.level - 1) * 20 + 'px';
});

// 計算字體大小（第一層最大，逐層遞減）
const fontSize = computed(() => {
  const baseSize = 1.5; // 第一層 1.5rem
  const decrease = 0.15; // 每層遞減 0.15rem
  const minSize = 0.9; // 最小字體 0.9rem
  return Math.max(minSize, baseSize - (props.level - 1) * decrease) + 'rem';
});

// 處理點擊
const handleClick = () => {
  if (props.item.children && props.item.children.length > 0) {
    // 有子項目，切換展開狀態
    emit('toggle-expand', props.item.key);
  } else {
    // 沒有子項目，選中該項目
    emit('select-item', props.item.key);
  }
};
</script>

<template>
  <div class="menu-item-wrapper">
    <!-- 當前項目 -->
    <div 
      class="menu-item"
      :class="{ 
        'active': isExpanded && item.children && item.children.length > 0,
        'active-text': isSelected || (isExpanded && item.children && item.children.length > 0)
      }"
      :style="{ paddingLeft, fontSize }"
      @click="handleClick"
    >
      {{ item.text }}
    </div>

    <!-- 遞歸渲染子項目 -->
    <div v-if="item.children && item.children.length > 0 && isExpanded" class="children-container">
      <MenuItemRecursive
        v-for="child in item.children"
        :key="child.key"
        :item="child"
        :level="level + 1"
        :expanded-items="expandedItems"
        :selected-item="selectedItem"
        @toggle-expand="emit('toggle-expand', $event)"
        @select-item="emit('select-item', $event)"
      />
    </div>
  </div>
</template>

<style lang="scss" scoped>
.menu-item-wrapper {
  display: flex;
  flex-direction: column;
}

.menu-item {
  text-align: left;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: background-color 0.2s;
  padding-top: 12px;
  padding-bottom: 12px;
  padding-right: 20px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  
  &:hover {
    background-color: rgba(255, 255, 255, 0.1);
  }
  
  &.active {
    background-color: #808080;
  }
  
  &.active-text {
    color: yellow !important;
  }
}

.children-container {
  display: flex;
  flex-direction: column;
}
</style>

