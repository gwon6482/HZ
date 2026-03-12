<template>
  <div id="app">
    <!-- 버튼 영역 — roulette-clip 바깥에 있어 overflow:hidden 영향 없음 -->
    <div class="btn-bar">
      <div v-if="currentKeyword" class="keyword-display">{{ currentKeyword }}</div>
      <button class="keyword-btn" @click="drawKeyword">제시어 뽑기</button>
      <button class="spin-btn" @click="spin" :disabled="isSpinning">
        {{ isSpinning ? '돌아가는 중...' : '룰렛 돌리기' }}
      </button>
      <button v-if="!isHidden" class="hide-btn" @click="hideRoulette" :disabled="isSpinning">가리기</button>
      <button v-if="isHidden" class="confirm-btn" @click="confirmNeedle">확정</button>
    </div>

    <!-- 룰렛 클립 영역 (overflow:hidden으로 아래 반만 보임) -->
    <div class="roulette-clip" ref="clipEl"
      @mousedown="startDrag" @mousemove="onDrag" @mouseup="stopDrag" @mouseleave="stopDrag"
      @touchstart.prevent="startDragTouch" @touchmove.prevent="onDragTouch" @touchend="stopDrag"
    >
      <!-- 룰렛 -->
      <div
        class="roulette-container"
        :style="{
          transform: `translateX(-50%) rotate(${currentAngle}deg)`,
          transition: isSpinning ? `transform ${spinDuration}s cubic-bezier(0.17, 0.67, 0.12, 0.99)` : 'none'
        }"
      >
        <svg :width="WHEEL_SIZE" :height="WHEEL_SIZE" :viewBox="`0 0 ${WHEEL_SIZE} ${WHEEL_SIZE}`">
          <circle :cx="CENTER" :cy="CENTER" :r="RADIUS" fill="#3a3a5c" />
          <template v-if="showScoreZones">
            <path :d="zone2Path" fill="#4fc3f7" />
            <path :d="zone3Path" fill="#ff9800" />
            <path :d="zone4Path" fill="#f44336" />
            <path :d="zone2PathOpp" fill="#4fc3f7" />
            <path :d="zone3PathOpp" fill="#ff9800" />
            <path :d="zone4PathOpp" fill="#f44336" />
          </template>
          <circle :cx="CENTER" :cy="CENTER" :r="RADIUS" fill="none" stroke="rgba(255,255,255,0.15)" stroke-width="3" />
          <line v-for="n in 36" :key="n"
            :x1="CENTER + (RADIUS - 20) * Math.cos((n * 10 - 90) * Math.PI / 180)"
            :y1="CENTER + (RADIUS - 20) * Math.sin((n * 10 - 90) * Math.PI / 180)"
            :x2="CENTER + RADIUS * Math.cos((n * 10 - 90) * Math.PI / 180)"
            :y2="CENTER + RADIUS * Math.sin((n * 10 - 90) * Math.PI / 180)"
            stroke="rgba(255,255,255,0.25)" stroke-width="1.5"
          />
          <circle :cx="CENTER" :cy="CENTER" r="50" fill="#1a1a2e" stroke="rgba(255,255,255,0.2)" stroke-width="2" />
          <circle :cx="CENTER" :cy="CENTER" r="8" fill="#fff" />
        </svg>
      </div>

      <!-- 시계바늘 (가리기 이후 계속 표시) -->
      <div v-if="needleVisible" class="needle-pivot">
        <div class="needle-wrap" :style="{ transform: `rotate(${needleAngle}deg)` }">
          <div class="needle-line" />
          <div class="needle-tip" />
        </div>
        <div class="needle-center" />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import KEYWORDS from './keywords.json'

const WHEEL_SIZE = 960
const CENTER = WHEEL_SIZE / 2
const RADIUS = WHEEL_SIZE / 2 - 10

const currentAngle = ref(0)
const isSpinning = ref(false)
const spinDuration = ref(4)
const targetAngle = ref(45)

const Z1_range = 3
const Z2_range = 8.5
const Z3_range = 14.5


const zone2Path = computed(() => {
  const c = targetAngle.value - 90
  return describeArc(CENTER, CENTER, RADIUS, c - Z3_range, c + Z3_range)
})
const zone3Path = computed(() => {
  const c = targetAngle.value - 90
  return describeArc(CENTER, CENTER, RADIUS, c - Z2_range, c + Z2_range)
})
const zone4Path = computed(() => {
  const c = targetAngle.value - 90
  return describeArc(CENTER, CENTER, RADIUS, c - Z1_range, c + Z1_range)
})
const zone2PathOpp = computed(() => {
  const c = targetAngle.value - 90 + 180
  return describeArc(CENTER, CENTER, RADIUS, c - Z3_range, c + Z3_range)
})
const zone3PathOpp = computed(() => {
  const c = targetAngle.value - 90 + 180
  return describeArc(CENTER, CENTER, RADIUS, c - Z2_range, c + Z2_range)
})
const zone4PathOpp = computed(() => {
  const c = targetAngle.value - 90 + 180
  return describeArc(CENTER, CENTER, RADIUS, c - Z1_range, c + Z1_range)
})

function describeArc(cx: number, cy: number, r: number, startDeg: number, endDeg: number): string {
  const start = polarToCartesian(cx, cy, r, endDeg)
  const end = polarToCartesian(cx, cy, r, startDeg)
  const largeArcFlag = endDeg - startDeg <= 180 ? '0' : '1'
  return [`M ${cx} ${cy}`, `L ${start.x} ${start.y}`, `A ${r} ${r} 0 ${largeArcFlag} 0 ${end.x} ${end.y}`, 'Z'].join(' ')
}

function polarToCartesian(cx: number, cy: number, r: number, deg: number) {
  const rad = (deg * Math.PI) / 180
  return { x: cx + r * Math.cos(rad), y: cy + r * Math.sin(rad) }
}

const currentKeyword = ref('')
function drawKeyword() {
  const idx = Math.floor(Math.random() * KEYWORDS.length)
  currentKeyword.value = KEYWORDS[idx]
}

function spin() {
  if (isSpinning.value) return
  isSpinning.value = true
  spinDuration.value = 3 + Math.random() * 2
  targetAngle.value = Math.random() * 360
  const extraSpins = (5 + Math.floor(Math.random() * 5)) * 360
  currentAngle.value += extraSpins
  setTimeout(() => { isSpinning.value = false }, spinDuration.value * 1000)
}

const clipEl = ref<HTMLElement | null>(null)
const isHidden = ref(false)
const showScoreZones = ref(true)
const needleVisible = ref(false)
const needleAngle = ref(0)
const dragging = ref(false)

function hideRoulette() {
  isHidden.value = true
  showScoreZones.value = false
  needleVisible.value = true
  needleAngle.value = 0
}

function confirmNeedle() {
  dragging.value = false
  isHidden.value = false
  showScoreZones.value = true
  // needleVisible은 유지 → 바늘이 점수 공개 후에도 남아있음
}

function getAngle(clientX: number, clientY: number): number {
  if (!clipEl.value) return 0
  const rect = clipEl.value.getBoundingClientRect()
  const cx = rect.left + rect.width / 2
  const cy = rect.bottom
  const dx = clientX - cx
  const dy = clientY - cy
  return Math.atan2(dx, -dy) * (180 / Math.PI)
}

function startDrag(e: MouseEvent) {
  dragging.value = true
  needleAngle.value = getAngle(e.clientX, e.clientY)
}
function onDrag(e: MouseEvent) {
  if (!dragging.value) return
  needleAngle.value = getAngle(e.clientX, e.clientY)
}
function stopDrag() {
  dragging.value = false
}
function startDragTouch(e: TouchEvent) {
  dragging.value = true
  needleAngle.value = getAngle(e.touches[0].clientX, e.touches[0].clientY)
}
function onDragTouch(e: TouchEvent) {
  if (!dragging.value) return
  needleAngle.value = getAngle(e.touches[0].clientX, e.touches[0].clientY)
}
</script>

<style scoped>
#app {
  display: flex;
  flex-direction: column;
  align-items: center;
  height: 100vh;
  background: #1a1a2e;
  color: #fff;
  padding: 24px 20px 0;
  gap: 16px;
  overflow: hidden;
}

h1 {
  font-size: 1.8rem;
  letter-spacing: 0.05em;
  color: #e0c3fc;
  flex-shrink: 0;
}

.btn-bar {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  flex-shrink: 0;
  white-space: nowrap;
}

.keyword-display {
  font-size: 1.6rem;
  font-weight: bold;
  color: #fff;
  background: rgba(255,255,255,0.1);
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: 16px;
  padding: 10px 28px;
  letter-spacing: 0.1em;
  backdrop-filter: blur(8px);
}

.keyword-btn {
  padding: 14px 48px;
  font-size: 1.2rem;
  font-weight: bold;
  border: none;
  border-radius: 50px;
  background: linear-gradient(135deg, #43e97b, #38f9d7);
  color: #1a1a2e;
  cursor: pointer;
  transition: opacity 0.2s, transform 0.1s;
  letter-spacing: 0.05em;
}
.keyword-btn:hover { opacity: 0.9; transform: scale(1.03); }

.spin-btn {
  padding: 14px 48px;
  font-size: 1.2rem;
  font-weight: bold;
  border: none;
  border-radius: 50px;
  background: linear-gradient(135deg, #6ab0f5, #e070f5);
  color: #fff;
  cursor: pointer;
  transition: opacity 0.2s, transform 0.1s;
  letter-spacing: 0.05em;
}
.spin-btn:hover:not(:disabled) { opacity: 0.9; transform: scale(1.03); }
.spin-btn:disabled { opacity: 0.5; cursor: not-allowed; }

.hide-btn {
  padding: 14px 48px;
  font-size: 1.2rem;
  font-weight: bold;
  border: none;
  border-radius: 50px;
  background: linear-gradient(135deg, #f7971e, #ffd200);
  color: #1a1a2e;
  cursor: pointer;
  transition: opacity 0.2s, transform 0.1s;
  letter-spacing: 0.05em;
}
.hide-btn:hover:not(:disabled) { opacity: 0.9; transform: scale(1.03); }
.hide-btn:disabled { opacity: 0.5; cursor: not-allowed; }

.confirm-btn {
  padding: 14px 48px;
  font-size: 1.2rem;
  font-weight: bold;
  border: none;
  border-radius: 50px;
  background: linear-gradient(135deg, #f44336, #ff9800);
  color: #fff;
  cursor: pointer;
  transition: opacity 0.2s, transform 0.1s;
  letter-spacing: 0.05em;
}
.confirm-btn:hover { opacity: 0.9; transform: scale(1.03); }

/* 룰렛 클립 */
.roulette-clip {
  flex: 1;
  width: 100%;
  overflow: hidden;
  position: relative;
  cursor: default;
}

.roulette-container {
  position: absolute;
  bottom: -480px;
  left: 50%;
  transform-origin: center center;
}

/* 시계바늘 — pivot: roulette-clip 하단 중앙 (= 룰렛 중심) */
.needle-pivot {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  z-index: 20;
  pointer-events: none;
}

.needle-wrap {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform-origin: bottom center;
  width: 6px;
  margin-left: -3px;
}

.needle-line {
  width: 6px;
  height: 360px;
  background: linear-gradient(to top, rgba(255,255,255,0.3), #fff);
  border-radius: 3px 3px 0 0;
}

.needle-tip {
  position: absolute;
  top: -8px;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 0;
  border-left: 8px solid transparent;
  border-right: 8px solid transparent;
  border-bottom: 20px solid #fff;
}

.needle-center {
  position: absolute;
  bottom: -14px;
  left: 50%;
  transform: translateX(-50%);
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: #fff;
  border: 3px solid #1a1a2e;
}
</style>

<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
body {
  font-family: 'Apple SD Gothic Neo', 'Noto Sans KR', sans-serif;
  background: #1a1a2e;
  overflow: hidden;
}
</style>
