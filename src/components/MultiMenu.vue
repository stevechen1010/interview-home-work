<script setup>
import { ref } from 'vue';
import MenuItemRecursive from './MenuItemRecursive.vue';

defineProps({
  isOpen: Boolean,
  menuData: Array
});

defineEmits(['close']);

// localStorage 的 key 名稱
const STORAGE_KEY_EXPANDED = 'menu_expanded_state';
const STORAGE_KEY_SELECTED = 'menu_selected_item';

// key 是項目的 key，value 是 true/false 表示是否展開
// 這樣可以支持任意層級的展開狀態
const expandedItems = ref({});

// 記錄被點擊選中的葉子節點（沒有 children 的項目）
const selectedItem = ref(null);

// 從 localStorage 讀取狀態
const loadStateFromStorage = () => {
  try {
    const savedExpanded = localStorage.getItem(STORAGE_KEY_EXPANDED);
    const savedSelected = localStorage.getItem(STORAGE_KEY_SELECTED);
    
    if (savedExpanded) {
      expandedItems.value = JSON.parse(savedExpanded);
    }
    
    if (savedSelected) {
      selectedItem.value = JSON.parse(savedSelected);
    }
  } catch (error) {
    console.error('載入選單狀態失敗:', error);
  }
};

// 切換展開狀態
const toggleExpand = (itemKey) => {
  // 如果已經展開，則收合（並清除其所有子項目的展開狀態）
  if (expandedItems.value[itemKey]) {
    const newState = { ...expandedItems.value };
    
    // 清除當前項目及其所有子項目的展開狀態
    clearChildrenExpanded(newState, itemKey);
    
    expandedItems.value = newState;
  } else {
    // 展開項目
    expandedItems.value = {
      ...expandedItems.value,
      [itemKey]: true
    };
  }
};

// 遞歸清除子項目的展開狀態
const clearChildrenExpanded = (state, parentKey) => {
  delete state[parentKey];
  
  // 查找並清除所有子項目的展開狀態
  Object.keys(state).forEach(key => {
    if (isChildOf(key, parentKey)) {
      delete state[key];
    }
  });
};

// 簡單判斷是否為子項目（根據 key 的命名規則）
const isChildOf = (childKey, parentKey) => {
  // 這裡根據實際的 key 命名規則來判斷
  // 如果需要更精確的判斷，可以遍歷整個菜單樹
  return childKey.startsWith(parentKey + '_');
};

// 處理葉子節點（無 children 的項目）點擊
const selectItem = (key) => {
  selectedItem.value = key;
};
</script>

<template>
  <div>
    <!-- 遮罩層 -->
    <div 
      class="overlay" 
      :class="{ 'is-open': isOpen }" 
      @click="$emit('close')"
    ></div>

    <!-- 側邊選單 -->
    <div class="side-menu" :class="{ 'is-open': isOpen }">
      <div class="menu-content">
        <!-- 使用遞歸組件渲染所有層級 -->
        <MenuItemRecursive
          v-for="item in menuData"
          :key="item.key"
          :item="item"
          :level="1"
          :expanded-items="expandedItems"
          :selected-item="selectedItem"
          @toggle-expand="toggleExpand"
          @select-item="selectItem"
        />
      </div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background-color: rgba(0, 0, 0, 0.5);
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.3s ease;
  z-index: 1001;
  &.is-open {
    opacity: 1;
    pointer-events: auto;
  }
}

.side-menu {
  position: fixed;
  top: 0;
  right: -310px;
  width: 300px;
  height: 100vh;
  background-color: #1a1a1a;
  color: white;
  z-index: 1002;
  transition: right 0.3s ease;
  padding-top: 60px;
  box-shadow: -2px 0 5px rgba(0,0,0,0.2);
  overflow-y: auto;
  &.is-open {
    right: 0;
  }
}

.menu-content {
  display: flex;
  flex-direction: column;
}
</style>