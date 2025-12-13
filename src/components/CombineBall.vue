<script setup>
import { ref } from 'vue';

defineProps({
  msg: String,
})

// 用陣列記錄要閃爍的格子索引
const blinkIndexes = ref([2, 4, 8])
// 要放球的格子索引
const ballIndexes = ref([0, 2 , 6, 8])
</script>

<template>
  <div id="grid" class="grid">
    <div
      v-for="(cell, index) in 9"
      :key="index"
      class="cell"
      :class="{
        blink: blinkIndexes.includes(index),
      }"
    >
    </div>
    <div
      v-for="index in ballIndexes"
      :key="'ball-' + index"
      class="ball"
      :class="{
        'move-from-0': index === 0,
        'move-from-2': index === 2,
        'move-from-6': index === 6,
        'stay': index === 8,
      }"
      :style="{
        '--start-row': Math.floor(index / 3),
        '--start-col': index % 3,
      }"
    ></div>
  </div>
</template>

<style lang="scss" scoped>

  .grid {
    padding: 0.5rem;
    margin-top: 130px;
    overflow: visible;
    position: relative;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 8px;
    width: calc(100% - 1rem);
  }

  .cell {
    aspect-ratio: 1;
    background: radial-gradient(circle, rgba(113,81,95,1) 81%, rgba(0,0,0,1) 100%);
    border: black solid 2px;
    transition: opacity 0.3s;
  }

  /* 閃爍格 */
  @keyframes blink {
    0%, 100% { opacity: 100%; }
    50% { opacity: 60%; }
  }
  .blink {
    animation: blink 1s infinite;
  }

  /* 球 - 相對於 grid 定位 */
  .ball {
    z-index: 999;
    position: absolute;
    width: 30px;
    height: 30px;
    border-radius: 50%;
    background: #A5F12B;
  }

  /* 從索引0移動到索引8 (向右2格，向下2格) */
  .ball.move-from-0 {
    animation: moveFrom0To8 2s ease-in-out infinite;
  }

  /* 從索引2移動到索引8 (向下2格) */
  .ball.move-from-2 {
    animation: moveFrom2To8 2s ease-in-out infinite;
  }

  /* 從索引6移動到索引8 (向右2格) */
  .ball.move-from-6 {
    animation: moveFrom6To8 2s ease-in-out infinite;
  }

  /* 索引8的球保持不動 */
  .ball.stay {
    left: calc(100% / 3 / 2 + 100% / 3 * 2);
    top: calc(100% / 3 / 2 + 100% / 3 * 2);
  }

  /* 動畫定義 - 直接設定目標位置 (索引8的中心位置) */
  @keyframes moveFrom0To8 {
    0% {
      left: calc((100% / 3 / 2));
      top: calc((100% / 3 / 2));
    }
    100% {
      left: calc(100% / 3 / 2 + 100% / 3 * 2);
      top: calc(100% / 3 / 2 + 100% / 3 * 2);
    }
  }

  @keyframes moveFrom2To8 {
    0% {
      left: calc(2 * (100% / 3) + (100% / 3 / 2));
      top: calc((100% / 3 / 2));
    }
    100% {
      left: calc(100% / 3 / 2 + 100% / 3 * 2);
      top: calc(100% / 3 / 2 + 100% / 3 * 2);
    }
  }

  @keyframes moveFrom6To8 {
    0% {
      left: calc(100% / 3 / 2);
      top: calc(2 * (100% / 3) + (100% / 3 / 2));
    }
    100% {
      left: calc(100% / 3 / 2 + 100% / 3 * 2);
      top: calc(100% / 3 / 2 + 100% / 3 * 2);
    }
  }
</style>
