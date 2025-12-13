<script setup>
import { ref } from 'vue';

defineProps({
  msg: String,
})

// 用陣列記錄要閃爍的格子索引
const blinkIndexes = ref([2, 4, 8])
// 要放球的格子索引
const ballIndexes = ref([0, 6])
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
      <!-- 放球 -->
      <template v-if="ballIndexes.includes(index)">
        <div
          class="ball front"
          :class="{
            'ball-top': index === 0,
            'ball-bottom': index === 6,
          }"
        ></div>
        <!-- 第二顆球，延遲一半時間，形成輪流效果 -->
        <div
          class="ball back"
          :class="{
            'ball-top': index === 0,
            'ball-bottom': index === 6,
          }"
        ></div>
      </template>
    </div>
  </div>
</template>

<style lang="scss" scoped>

  .grid {
    padding: 0.5rem;
    margin-top: 130px;
    overflow: hidden;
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
    overflow: hidden;
  }

  /* 閃爍格 */
  @keyframes blink {
    0%, 100% { opacity: 100%; }
    50% { opacity: 60%; }
  }
  .blink {
    animation: blink 1s infinite;
  }

  /* 球 */
  .ball {
    z-index: 999;
    position: absolute;
    width: 30px;
    height: 30px;
    border-radius: 50%;
    background: #A5F12B;
    left: 0;
    &.front {
      animation: floatBall 2s infinite !important;
    }
    &.back {
      animation: floatBallBack 2s infinite !important;
    }
  }

  .ball.ball-top {
    top: 12%;
  }

  .ball.ball-bottom {
    top: 80%;
  }


  /* 漂浮動畫 (原地上下浮動) */
  @keyframes floatBall {
    0% {
      left: 20%;
    }
    100% {
      left: 85%;
      display: none;
    }
  }

  @keyframes floatBallBack {
    0% {
      left: 85%;
    }
    100% {
      left: 150%;
    }
  }
</style>
