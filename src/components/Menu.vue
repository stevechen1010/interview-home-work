<script setup>
import { onMounted, ref, watch } from 'vue';

defineProps({
  isOpen: Boolean,
  menuData: Array
});

defineEmits(['close']);

// localStorage 的 key 名稱
const STORAGE_KEY_EXPANDED = 'menu_expanded_state';
const STORAGE_KEY_SELECTED = 'menu_selected_item';

// key 是層級 ID (例如 'level1'), value 是該層級當前展開的項目 key
const expandedState = ref({});

// 記錄被點擊選中的葉子節點（沒有 children 的項目）
const selectedItem = ref(null);

// 從 localStorage 讀取狀態
const loadStateFromStorage = () => {
  try {
    const savedExpanded = localStorage.getItem(STORAGE_KEY_EXPANDED);
    const savedSelected = localStorage.getItem(STORAGE_KEY_SELECTED);
    
    if (savedExpanded) {
      expandedState.value = JSON.parse(savedExpanded);
    }
    
    if (savedSelected) {
      selectedItem.value = JSON.parse(savedSelected);
    }
  } catch (error) {
    console.error('載入選單狀態失敗:', error);
  }
};

// 儲存展開狀態到 localStorage
const saveExpandedState = () => {
  try {
    localStorage.setItem(STORAGE_KEY_EXPANDED, JSON.stringify(expandedState.value));
  } catch (error) {
    console.error('儲存展開狀態失敗:', error);
  }
};

// 儲存選中項目到 localStorage
const saveSelectedItem = () => {
  try {
    localStorage.setItem(STORAGE_KEY_SELECTED, JSON.stringify(selectedItem.value));
  } catch (error) {
    console.error('儲存選中項目失敗:', error);
  }
};

// 組件掛載時載入狀態
onMounted(() => {
  loadStateFromStorage();
});

// 監聽狀態變化，自動儲存
watch(expandedState, () => {
  saveExpandedState();
}, { deep: true });

watch(selectedItem, () => {
  saveSelectedItem();
});

const toggleExpand = (level, key) => {
  // 如果點擊的是已經展開的項目，則收合 (移除該層及更深層的狀態)
  if (expandedState.value[level] === key) {
    const newState = { ...expandedState.value };
    delete newState[level];
    
    // 清除更深層的展開狀態 (例如收合第一層時，第二層也要清掉)
    // 這裡簡單假設層級命名為 level1, level2, level3
    if (level === 'level1') {
      delete newState['level2'];
      delete newState['level3'];
    } else if (level === 'level2') {
      delete newState['level3'];
    }
    
    expandedState.value = newState;
  } else {
    // 展開新項目 (會自動取代同層級的其他項目)
    const newState = { ...expandedState.value };
    newState[level] = key;
    
    // 如果切換了上層項目，下層的展開狀態應該要重置
    if (level === 'level1') {
      delete newState['level2'];
      delete newState['level3'];
    } else if (level === 'level2') {
      delete newState['level3'];
    }
    
    expandedState.value = newState;
  }
};

const isExpanded = (level, key) => {
  return expandedState.value[level] === key;
};

// 處理葉子節點（無 children 的項目）點擊
const selectItem = (key) => {
  selectedItem.value = key;
};

// 檢查項目是否被選中
const isItemSelected = (key) => {
  return selectedItem.value === key;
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
        <div 
          v-for="item in menuData" 
          :key="item.key" 
          class="menu-item-container"
        >
          <!-- 第一層 (Level 1) -->
          <div 
            class="menu-item level-1"
            :class="{ 
              'active': isExpanded('level1', item.key),
              'active-text': !item.children ? isItemSelected(item.key) : isExpanded('level1', item.key)
            }"
            @click="item.children ? toggleExpand('level1', item.key) : selectItem(item.key)"
          >
            {{ item.text }}
          </div>

          <!-- 第二層 (Level 2) -->
          <div v-if="item.children && isExpanded('level1', item.key)" class="children-container level-2-container">
            <div
              v-for="child in item.children"
              :key="child.key"
              class="menu-item-child-container"
            >
              <div 
                class="menu-item level-2"
                :class="{
                  'active': isExpanded('level1', item.key),
                  'active-text': !child.children ? isItemSelected(child.key) : isExpanded('level2', child.key)
                }"
                @click.stop="child.children ? toggleExpand('level2', child.key) : selectItem(child.key)"
              >
                {{ child.text }}
              </div>

              <!-- 第三層 (Level 3) -->
              <div v-if="child.children && isExpanded('level2', child.key)" class="children-container level-3-container">
                 <div
                   v-for="grandchild in child.children"
                   :class="{
                    'active': isExpanded('level1', item.key),
                    'active-text': isItemSelected(grandchild.key)
                    }"
                   :key="grandchild.key"
                   class="menu-item level-3"
                   @click.stop="selectItem(grandchild.key)"
                 >
                   {{ grandchild.text }}
                 </div>
              </div>
            </div>
          </div>
        </div>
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

/* 共用樣式 */
.menu-item {
  text-align: left;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: background-color 0.2s;
  &:hover {
    background-color: rgba(255, 255, 255, 0.1);
  }
  &.active {
    background-color: #808080;
  }
  &.active-text {
    color: yellow !important;
  }
  &.level-1 {
    font-size: 1.5rem;
    padding: 15px 20px;
    border-bottom: 1px solid rgba(255,255,255,0.05);
  }
  &.level-2 {
    font-size: 1.2rem;
    padding: 12px 20px 12px 40px; /* 縮排 */
    border-bottom: 1px solid rgba(255,255,255,0.02);
  }
  &.level-3 {
    font-size: 1rem;
    padding: 10px 20px 10px 60px; /* 更深縮排 */
    color: #fff;
  }
}
</style>
