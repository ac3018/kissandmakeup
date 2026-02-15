<script setup>
import { ref, computed, watch, nextTick } from 'vue'

const yesScale = ref(1)
const noPos = ref({ left: 0, top: 0 })
const noEscaped = ref(false)
const isForgiven = ref(false)
const isClicked = ref(false)
const noHoverCount = ref(0)
const buttonSize = { width: 110, height: 50 }

const options = [
  "Natural History Museum 🦕", "Full Spa Day 🧖‍♀️", "Escape Room Adventure 🔐",
  "Concert Tickets 🎵", "Dream Dinner 🍽️", "Shopping Spree 🛍️",
  "Arcade & Games Night 🎮", "Axe Throwing 🪓",
  "Karaoke Night 🎤", "Ice Skating Date ⛸️"
]

const segments = options.length
const degreesPerSegment = 360 / segments
const isSpinning = ref(false)
const rotation = ref(0)
const result = ref(null)

const SVG_SIZE = 440
const CX = SVG_SIZE / 2
const CY = SVG_SIZE / 2
const R = SVG_SIZE / 2 - 6

function polarToCartesian(cx, cy, r, angleDeg) {
  const rad = (angleDeg - 90) * (Math.PI / 180)
  return { x: cx + r * Math.cos(rad), y: cy + r * Math.sin(rad) }
}

function slicePath(index) {
  const startAngle = index * degreesPerSegment
  const endAngle = (index + 1) * degreesPerSegment
  const start = polarToCartesian(CX, CY, R, startAngle)
  const end = polarToCartesian(CX, CY, R, endAngle)
  const largeArc = degreesPerSegment > 180 ? 1 : 0
  return [`M ${CX} ${CY}`, `L ${start.x} ${start.y}`, `A ${R} ${R} 0 ${largeArc} 1 ${end.x} ${end.y}`, 'Z'].join(' ')
}

const sliceColors = ['#deeeff', '#f0f8ff', '#c8e6ff', '#f0f8ff', '#d8f0ff', '#e8f4ff']

const slices = computed(() => options.map((opt, i) => {
  const midAngle = i * degreesPerSegment + degreesPerSegment / 2
  const textR = R * 0.60
  const textPos = polarToCartesian(CX, CY, textR, midAngle)
  return {
    path: slicePath(i),
    fill: sliceColors[i % sliceColors.length],
    label: opt,
    textX: textPos.x,
    textY: textPos.y,
    textRotate: midAngle - 90
  }
}))

const hearts = Array.from({ length: 14 }, (_, i) => ({
  id: i,
  left: Math.random() * 100,
  delay: Math.random() * 6,
  duration: 6 + Math.random() * 6,
  size: 10 + Math.random() * 18,
  char: ['❤️','❤️','❤️‍🔥','💕','❤️','💗'][Math.floor(Math.random() * 6)]
}))

const questionBlockRef = ref(null)
const yesBtnRef = ref(null)
const questionMarginTop = ref(-8) // in vh units

// Watch yes button scale — push question up if it would overlap
watch(yesScale, async () => {
  await nextTick()
  if (!questionBlockRef.value || !yesBtnRef.value) return
  const qRect = questionBlockRef.value.getBoundingClientRect()
  const yRect = yesBtnRef.value.getBoundingClientRect()
  const gap = yRect.top - qRect.bottom
  const minMargin = -45 // vh — hard top limit
  if (gap < 24 && questionMarginTop.value > minMargin) {
    const needed = (24 - gap) / window.innerHeight * 100
    questionMarginTop.value = Math.max(minMargin, questionMarginTop.value - needed)
  }
})

function getBlockedZones() {
  const zones = []
  const margin = 20
  for (const el of [questionBlockRef.value, yesBtnRef.value]) {
    if (!el) continue
    const r = el.getBoundingClientRect()
    zones.push({
      x1: r.left - margin, y1: r.top - margin,
      x2: r.right + margin, y2: r.bottom + margin
    })
  }
  return zones
}

function overlapsZone(left, top, zones) {
  const bw = buttonSize.width
  const bh = buttonSize.height
  return zones.some(z =>
    left < z.x2 && left + bw > z.x1 &&
    top  < z.y2 && top  + bh > z.y1
  )
}

function moveNoButton() {
  noEscaped.value = true
  noHoverCount.value++
  const padding = 24
  const bw = buttonSize.width
  const bh = buttonSize.height
  const maxX = Math.max(padding, window.innerWidth - bw - padding)
  const maxY = Math.max(padding, window.innerHeight - bh - padding)
  const zones = getBlockedZones()

  let newLeft, newTop, attempts = 0
  do {
    newLeft = padding + Math.random() * (maxX - padding)
    newTop  = padding + Math.random() * (maxY - padding)
    attempts++
  } while (
    attempts < 40 && (
      overlapsZone(newLeft, newTop, zones) ||
      (Math.abs(newLeft - noPos.value.left) < 60 &&
       Math.abs(newTop  - noPos.value.top)  < 60)
    )
  )
  noPos.value = { left: newLeft, top: newTop }
  yesScale.value += 0.12
}

const acceptForgiveness = () => {
  isClicked.value = true
  setTimeout(() => { isForgiven.value = true }, 400)
}

const spinWheel = () => {
  if (isSpinning.value) return
  isSpinning.value = true
  result.value = null
  const extraSpins = 5 * 360
  const randomStop = Math.floor(Math.random() * 360)
  rotation.value += extraSpins + randomStop
  setTimeout(() => {
    isSpinning.value = false
    const finalDegree = rotation.value % 360
    const landingDegree = (360 - finalDegree) % 360
    const index = Math.floor(landingDegree / degreesPerSegment) % segments
    result.value = options[index]
  }, 3500)
}

const yesStyle = computed(() => ({
  width: '120px',
  transform: `scale(${yesScale.value})`,
  transition: 'all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275)'
}))

const noStyle = computed(() => !noEscaped.value ? {} : {
  position: 'fixed',
  left: `${noPos.value.left}px`,
  top: `${noPos.value.top}px`,
  zIndex: 9999,
  pointerEvents: 'auto'
})

const wheelTransform = computed(() => `rotate(${rotation.value}deg)`)
</script>

<template>
  <div class="page">
    <component :is="'style'">
      @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;800&family=DM+Sans:wght@400;500;700&display=swap');
    </component>

    <div class="hearts-bg" aria-hidden="true">
      <span
        v-for="h in hearts" :key="h.id"
        class="heart"
        :style="{
          left: h.left + '%',
          fontSize: h.size + 'px',
          animationDelay: h.delay + 's',
          animationDuration: h.duration + 's'
        }"
      >{{ h.char }}</span>
    </div>

    <!-- WHEEL SCREEN -->
    <div v-if="isForgiven" class="container success-screen">
      <p class="eyebrow">you said yes 🥺</p>
      <h1 class="thank-you-text">Thank you, my love 💙</h1>
      <p class="subtext">Spin to see how I'll make it up to you</p>

      <div class="wheel-wrapper" :class="{ 'can-spin': !isSpinning }" @click="spinWheel">
        <div class="wheel-pointer">💙</div>
        <div class="wheel-spin-layer" :style="{ transform: wheelTransform }">
          <svg :width="SVG_SIZE" :height="SVG_SIZE" :viewBox="`0 0 ${SVG_SIZE} ${SVG_SIZE}`" class="wheel-svg">
            <circle :cx="CX" :cy="CY" :r="R+4" fill="none" stroke="#bde0ff" stroke-width="4" opacity="0.6"/>
            <circle :cx="CX" :cy="CY" :r="R" fill="none" stroke="#3b9eff" stroke-width="7"/>
            <path
              v-for="(s, i) in slices" :key="'slice-'+i"
              :d="s.path" :fill="s.fill"
              stroke="#a8d4f5" stroke-width="1.5"
            />
            <circle :cx="CX" :cy="CY" r="14" fill="#3b9eff"/>
            <circle :cx="CX" :cy="CY" r="8" fill="#e8f4ff"/>
            <text
              v-for="(s, i) in slices" :key="'label-'+i"
              :x="s.textX" :y="s.textY"
              text-anchor="middle" dominant-baseline="middle"
              font-size="10.8" font-weight="700" fill="#0f2d5e"
              font-family="DM Sans, sans-serif"
              :transform="`rotate(${s.textRotate}, ${s.textX}, ${s.textY})`"
            >{{ s.label }}</text>
          </svg>
        </div>
      </div>

      <div v-if="result" class="result-box">
        <span class="result-label">✨ Your reward</span>
        <strong class="result-value">{{ result }}</strong>
      </div>
      <p v-else-if="!isSpinning" class="tap-hint">tap the wheel to spin 💫</p>
      <p v-else class="tap-hint">spinning...</p>
    </div>

    <!-- FORGIVENESS SCREEN -->
    <div v-else class="main-screen">
      <!-- Question at top -->
      <div class="question-block" ref="questionBlockRef" :style="{ marginTop: questionMarginTop + 'vh' }">
        <div class="emoji-header">🙇‍♂️</div>
        <h1 class="question">I'm so sorry…<br>Will you forgive me?</h1>
        <p class="card-sub">pretty please 🥺</p>
      </div>
      <!-- Buttons at bottom -->
      <div class="buttons-block">
        <div class="buttons-row">
          <button class="btn-yes" ref="yesBtnRef" :class="{ 'active': isClicked }" :style="yesStyle" @click="acceptForgiveness">
            {{ isClicked ? "❤️ Yes!" : (noHoverCount >= 20 ? "I'll think about it..." : "Yes ❤️") }}
          </button>
          <button v-if="!noEscaped" class="btn-no" @mouseenter="moveNoButton" @touchstart.prevent="moveNoButton">
            No 😢
          </button>
          <div v-else class="no-placeholder"></div>
        </div>
      </div>
    </div>

    <!-- Floating No button at root level - never clipped -->
    <Teleport to="body">
      <button
        v-if="!isForgiven && noEscaped"
        class="btn-no btn-no-floating"
        :style="{ left: noPos.left + 'px', top: noPos.top + 'px' }"
        @mouseenter="moveNoButton"
        @touchstart.prevent="moveNoButton"
      >No 😢</button>
    </Teleport>
  </div>
</template>

<style scoped>
:global(html), :global(body) { margin: 0; padding: 0; height: 100%; overflow: hidden; }

.page {
  width: 100vw; height: 100vh;
  display: flex; flex-direction: column;
  justify-content: center; align-items: center;
  background: linear-gradient(145deg, #ffffff 0%, #ddeeff 45%, #eef6ff 100%);
  font-family: 'DM Sans', sans-serif;
  position: relative;
}

.hearts-bg { position: fixed; inset: 0; pointer-events: none; z-index: 0; }
.heart {
  position: absolute; bottom: -40px;
  animation: floatUp linear infinite;
  opacity: 0.3; user-select: none;
}
@keyframes floatUp {
  0%   { transform: translateY(0) rotate(-10deg); opacity: 0; }
  10%  { opacity: 0.3; }
  90%  { opacity: 0.2; }
  100% { transform: translateY(-110vh) rotate(15deg); opacity: 0; }
}

.container {
  display: flex; flex-direction: column;
  align-items: center; text-align: center;
  position: relative; z-index: 1;
}

.main-screen {
  position: fixed;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  z-index: 1;
  pointer-events: none;
}

.question-block {
  pointer-events: auto;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  transition: margin-top 0.3s ease;
}

.buttons-block {
  pointer-events: auto;
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 8vh;
}

.emoji-header { font-size: 54px; margin-bottom: 14px; animation: bob 2.2s ease-in-out infinite; }
@keyframes bob {
  0%, 100% { transform: translateY(0); }
  50%       { transform: translateY(-7px); }
}

.question {
  font-family: 'Playfair Display', serif;
  font-size: clamp(22px, 4vw, 30px);
  font-weight: 800; color: #0f2d5e;
  margin: 0 0 8px; line-height: 1.35;
}

.card-sub { font-size: 15px; color: #5b9bd5; margin: 0 0 30px; font-weight: 500; }

.buttons-row {
  display: flex; flex-direction: row;
  justify-content: center; align-items: center;
  gap: 16px; width: 100%; min-height: 90px;
}

button {
  height: 52px; font-size: 16px; font-weight: 700;
  border: none; border-radius: 999px; cursor: pointer;
  display: flex; justify-content: center; align-items: center;
  font-family: 'DM Sans', sans-serif;
}

.btn-yes {
  background: linear-gradient(135deg, #3b9eff, #1d72d6);
  color: white; width: 120px;
  box-shadow: 0 4px 20px rgba(59,158,255,0.4);
  z-index: 5;
}
.btn-yes.active { background: linear-gradient(135deg, #1a65c8, #0f4ea0) !important; transform: scale(0.95) !important; }

.btn-no {
  background: linear-gradient(135deg, #fca5a5, #f472b6);
  color: white; width: 110px;
  box-shadow: 0 4px 14px rgba(244,114,182,0.3);
}


.btn-no-floating {
  position: fixed;
  z-index: 9999;
  height: 52px;
  font-size: 16px; font-weight: 700;
  border: none; border-radius: 999px; cursor: pointer;
  font-family: 'DM Sans', sans-serif;
  background: linear-gradient(135deg, #fca5a5, #f472b6);
  color: white; width: 110px;
  box-shadow: 0 4px 14px rgba(244,114,182,0.3);
  display: flex; justify-content: center; align-items: center;
}

.no-placeholder {
  width: 110px; height: 52px; flex-shrink: 0;
}

.eyebrow {
  font-size: 12px; letter-spacing: 0.1em; text-transform: uppercase;
  color: #5b9bd5; font-weight: 700; margin: 0 0 4px;
}

.thank-you-text {
  font-family: 'Playfair Display', serif;
  font-size: clamp(24px, 5vw, 34px);
  font-weight: 800; color: #0f2d5e; margin: 0;
}

.subtext { color: #3b82c4; margin: 6px 0 0; font-size: 15px; font-weight: 500; }

.wheel-wrapper {
  position: relative;
  width: min(520px, 82vw, 68vh);
  height: min(520px, 82vw, 68vh);
  margin: 16px 0 8px;
}

.can-spin { cursor: pointer; }
.can-spin:hover .wheel-spin-layer { filter: drop-shadow(0 0 20px rgba(59,158,255,0.4)); }

.wheel-spin-layer {
  width: 100%; height: 100%;
  transition: transform 3.5s cubic-bezier(0.15, 0, 0.15, 1);
  border-radius: 50%;
  box-shadow: 0 8px 32px rgba(59,158,255,0.15);
}

.wheel-svg { width: 100%; height: 100%; display: block; }

.wheel-pointer {
  position: absolute; top: -22px; left: 50%;
  transform: translateX(-50%);
  z-index: 50; font-size: 28px; color: #3b9eff;
  text-shadow: 0 2px 8px rgba(59,158,255,0.4);
  animation: pulse 1.8s ease-in-out infinite;
}
@keyframes pulse {
  0%, 100% { transform: translateX(-50%) scale(1); }
  50%       { transform: translateX(-50%) scale(1.18); }
}

.result-box {
  display: flex; flex-direction: column; align-items: center; gap: 2px;
  background: rgba(255,255,255,0.82);
  backdrop-filter: blur(12px);
  border: 1.5px solid rgba(59,158,255,0.25);
  border-radius: 20px;
  padding: 14px 36px;
  margin-top: 10px;
  animation: pop 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  box-shadow: 0 4px 24px rgba(59,158,255,0.12);
}
.result-label { font-size: 11px; text-transform: uppercase; letter-spacing: 0.12em; color: #5b9bd5; font-weight: 700; }
.result-value { font-family: 'Playfair Display', serif; font-size: 22px; color: #0f2d5e; font-weight: 800; }

.tap-hint { color: #90c4f0; font-size: 13px; margin-top: 6px; font-weight: 500; }

@keyframes pop {
  from { transform: scale(0.7); opacity: 0; }
  to   { transform: scale(1);   opacity: 1; }
}

/* ── Mobile ── */
@media (max-width: 480px) {
  .emoji-header { font-size: 40px; margin-bottom: 8px; }

  .question {
    font-size: clamp(18px, 5vw, 24px);
    padding: 0 16px;
  }

  .card-sub { font-size: 13px; margin: 0 0 16px; }

  .buttons-block { margin-top: 6vh; }

  .btn-yes, .btn-no, .btn-no-floating {
    height: 46px; font-size: 15px;
  }

  .thank-you-text { font-size: clamp(20px, 6vw, 28px); }
  .subtext { font-size: 13px; }

  .result-value { font-size: 18px; }
  .result-box { padding: 12px 20px; }

  .wheel-wrapper {
    width: min(360px, 88vw, 54vh);
    height: min(360px, 88vw, 54vh);
    margin: 10px 0 6px;
  }
}
</style>