<script setup>
import { computed } from 'vue';

const props = defineProps({
  item: Object,
  level: Number,
  expandedKeys: Set,
  selectedItem: String
});

const emit = defineEmits(['toggle', 'select']);

const isExpanded = computed(() => props.expandedKeys.has(props.item.key));
const isSelected = computed(() => props.selectedItem === props.item.key);
const hasChildren = computed(() => props.item.children && props.item.children.length > 0);

const handleClick = () => {
  if (hasChildren.value) {
    emit('toggle', props.item.key);
  } else {
    emit('select', props.item.key);
  }
};

const getIndentStyle = () => {
  return {
    paddingLeft: `${20 + (props.level - 1) * 20}px`
  };
};

const getFontSize = () => {
  // 根據層級調整字體大小，最小 0.8rem
  const size = Math.max(1.5 - (props.level - 1) * 0.1, 0.8);
  return `${size}rem`;
};
</script>

<template>
  <div class="menu-item-container">
    <div 
      class="menu-item"
      :class="{ 
        'active': isExpanded,
        'active-text': isSelected
      }"
      :style="{ 
        ...getIndentStyle(), 
        fontSize: getFontSize() 
      }"
      @click="handleClick"
    >
      <span>{{ item.text }}</span>
      <span v-if="hasChildren" class="arrow" :class="{ 'expanded': isExpanded }">▶</span>
    </div>
    
    <transition name="slide">
      <div v-if="hasChildren && isExpanded" class="children-container">
        <MenuItem
          v-for="child in item.children"
          :key="child.key"
          :item="child"
          :level="level + 1"
          :expanded-keys="expandedKeys"
          :selected-item="selectedItem"
          @toggle="$emit('toggle', $event)"
          @select="$emit('select', $event)"
        />
      </div>
    </transition>
  </div>
</template>

<style lang="scss" scoped>
.menu-item-container {
  width: 100%;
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
  border-bottom: 1px solid rgba(255,255,255,0.05);
  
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

.arrow {
  font-size: 0.8em;
  transition: transform 0.3s ease;
  display: inline-block;
  
  &.expanded {
    transform: rotate(90deg);
  }
}

.children-container {
  overflow: hidden;
}

// 展開/收合動畫
.slide-enter-active,
.slide-leave-active {
  transition: all 0.3s ease;
  max-height: 2000px;
}

.slide-enter-from,
.slide-leave-to {
  max-height: 0;
  opacity: 0;
}
</style>

