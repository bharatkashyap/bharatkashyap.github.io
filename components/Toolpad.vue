<template>
  <div
    id="toolpad"
    ref="toolbar"
    :style="{ '--dock-count': icons.length }"
    @pointermove="handlePointerMove"
    @pointercancel="handlePointerLeave()"
    @pointerleave="handlePointerLeave()"
    @touchstart="handlePointerLeave()"
  >
    <div class="container">
      <div v-for="(icon, index) in icons" :key="index" class="dock-slot">
        <div class="dock-bounce" :class="{ bouncing: bouncingIcon === index }">
          <NuxtLink
            v-if="icon.type === 'route' || icon.type === 'external'"
            :key="index"
            :to="icon.route"
            :class="{
              selected: isSelected(icon.route),
            }"
            :target="icon.type === 'external' ? '_blank' : ''"
            @click="isTouchDevice() ? null : triggerBounce(index)"
            @touchend="isTouchDevice() ? triggerBounce(index) : null"
          >
            <svg
              aria-hidden="true"
              width="24"
              height="24"
              viewBox="0 0 24 24"
              fill="none"
              v-html="icon.svg"
            ></svg>
            <span class="tooltip">{{ icon.name }}</span>
            <span
              v-if="icon.type === 'route' && isSelected(icon.route)"
              class="selected-dot"
            ></span>
          </NuxtLink>
          <button
            v-else-if="icon.type === 'button' && icon.name === 'Theme'"
            @click="toggleTheme(index)"
          >
            <svg
              aria-hidden="true"
              width="48"
              height="48"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
              color="hsl(0 0% 52.3%)"
              style="transform: rotate(45deg)"
              v-html="icon.svg"
            ></svg>
            <span class="tooltip">{{ icon.name }}</span>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const bouncingIcon = ref(null)
const toolbar = ref(null)
let bounceTimer

const { $routes } = useNuxtApp()

const icons = $routes

const isTouchDevice = () => {
  return (
    'ontouchstart' in window ||
    navigator.maxTouchPoints > 0 ||
    window.matchMedia('(hover: none)').matches
  )
}

const isSelected = (iconRoute) => {
  if (iconRoute.startsWith('http')) {
    return false // External links are never selected
  }
  return route.path === iconRoute
}

const triggerBounce = (index) => {
  clearTimeout(bounceTimer)
  bouncingIcon.value = index
  bounceTimer = setTimeout(() => {
    bouncingIcon.value = null
  }, 300) // Animation duration
}

const gap = 8
let slots = []
let buttons = []
let pendingFrame = 0
let pointer = null
let reduceMotion

// The dock's layout never changes during hover. Read its bounds once per frame,
// calculate all positions, then write transforms without further layout reads.
function renderDock() {
  pendingFrame = 0
  if (!toolbar.value || !slots.length) return
  const rect = toolbar.value.getBoundingClientRect()
  const baseSize = slots[0].getBoundingClientRect().width
  const width = slots.length * baseSize + (slots.length - 1) * gap
  const left = rect.left + (rect.width - width) / 2
  const centerY = rect.bottom - 8 - baseSize / 2
  const scales = slots.map((_, index) => {
    if (!pointer) return 1
    const centerX = left + index * (baseSize + gap) + baseSize / 2
    const distance = Math.hypot(pointer.x - centerX, pointer.y - centerY)
    return 1 + Math.exp(-0.5 * (distance / 50) ** 2)
  })
  const expandedWidth = scales.reduce((sum, scale) => sum + baseSize * scale, 0)
    + (slots.length - 1) * gap
  // Keep the expanded dock inside the viewport, including on narrow screens.
  const maxWidth = Math.max(width, window.innerWidth - 48)
  const expansion = expandedWidth > width
    ? Math.min(1, (maxWidth - width) / (expandedWidth - width))
    : 1
  const sizes = scales.map(scale => baseSize * (1 + (scale - 1) * expansion))
  const totalWidth = sizes.reduce((sum, size) => sum + size, 0) + (slots.length - 1) * gap
  let cursor = -(totalWidth - width) / 2
  slots.forEach((slot, index) => {
    const shift = cursor + sizes[index] / 2 - (index * (baseSize + gap) + baseSize / 2)
    slot.style.transform = `translateX(${shift}px)`
    buttons[index].style.transform = `scale(${sizes[index] / baseSize})`
    cursor += sizes[index] + gap
  })
  toolbar.value.style.setProperty('--dock-background-scale', (totalWidth + 16) / (width + 16))
}

function scheduleDock() {
  if (!pendingFrame) pendingFrame = requestAnimationFrame(renderDock)
}

function handlePointerMove(event) {
  if (event.pointerType !== 'mouse' || reduceMotion?.matches) return
  pointer = { x: event.clientX, y: event.clientY }
  scheduleDock()
}

function handlePointerLeave() {
  pointer = null
  scheduleDock()
}

function toggleTheme(index) {
  document.documentElement.classList.toggle('dark')
  const themeIcon = document.querySelector('#toolpad button svg')
  if (document.documentElement.classList.contains('dark')) {
    themeIcon.innerHTML = icons[index].svgDark
  } else {
    themeIcon.innerHTML = icons[index].svg
  }
  triggerBounce(index)
}

onMounted(() => {
  slots = Array.from(toolbar.value.querySelectorAll('.dock-slot'))
  buttons = slots.map(slot => slot.querySelector('a, button'))
  reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)')
  reduceMotion.addEventListener('change', handlePointerLeave)
  window.addEventListener('resize', handlePointerLeave)
})

onUnmounted(() => {
  cancelAnimationFrame(pendingFrame)
  clearTimeout(bounceTimer)
  reduceMotion?.removeEventListener('change', handlePointerLeave)
  window.removeEventListener('resize', handlePointerLeave)
})
</script>

<style scoped>
#toolpad {
  --dock-size: min(40px, calc((100vw - 40px) / var(--dock-count) - 8px));
  display: flex;
  align-items: flex-end;
  width: auto;
  height: 3.5rem;
  padding-left: 8px;
  padding-right: 8px;
  position: fixed;
  bottom: -8px;
  left: 50%;
  border-radius: 9999px;
  z-index: 10;
  transform: translate(-50%, -50%) translateY(80px);
  animation: 500ms ease 200ms 1 normal forwards running fade-rise-bottom;
}

#toolpad::before {
  content: '';
  position: absolute;
  inset: 0;
  z-index: -1;
  border-radius: inherit;
  background: var(--toolpad-bg);
  box-shadow: var(--toolpad-shadow);
  border: 1px solid var(--toolpad-border);
  transform: scaleX(var(--dock-background-scale, 1));
  transition: transform 100ms ease-out;
}

.dock-slot {
  width: var(--dock-size);
  height: var(--dock-size);
  flex: 0 0 var(--dock-size);
  transition: transform 100ms ease-out;
}

.dock-bounce {
  width: 100%;
  height: 100%;
}

#toolpad .container {
  display: flex;
  align-items: flex-end;
  gap: 8px;
  width: 100%;
  padding-top: 0.5rem;
  padding-bottom: 0.5rem;
}

#toolpad a,
#toolpad button {
  text-decoration: none;
  border: 0px;
  padding: 0px;
  margin: 0px;
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
  border-radius: 9999px;
  background: var(--link-bg);
  position: relative;
  color: var(--link-color);
  width: 100%;
  height: 100%;
  transform-origin: center bottom;
  top: 0px;
  cursor: pointer;
  flex-shrink: 0;
  -webkit-tap-highlight-color: transparent;
  background-image: linear-gradient(
    45deg,
    var(--gradient-color-1),
    var(--gradient-color-2),
    var(--gradient-color-1),
    var(--gradient-color-2)
  );
  background-size: 200% 100%;
  transition-timing-function: cubic-bezier(0.25, 0.46, 0.45, 0.94);
  transition-duration: 100ms;
  transition-property: transform;
}

#toolpad a svg,
#toolpad button svg {
  width: 50%;
  height: 50%;
  fill: none;
  stroke: var(--link-color);
  pointer-events: none;
  transform-origin: unset;
}

.dock-bounce.bouncing {
  animation: bounce 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}

@keyframes bounce {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-20px);
  }
}

@keyframes fade-rise-bottom {
  0% {
    opacity: 0;
    transform: translate(-50%, -50%) translateY(80px);
  }

  100% {
    opacity: 1;
    transform: translate(-50%, -50%) translateY(0);
  }
}

.selected-dot {
  position: absolute;
  bottom: -6px;
  left: 50%;
  transform: translateX(-50%);
  width: 4px;
  height: 4px;
  background-color: var(--link-color);
  border-radius: 50%;
}

.tooltip {
  visibility: hidden;
  position: absolute;
  bottom: 110%;
  left: 50%;
  transform: translateX(-50%);
  background-color: var(--toolpad-bg);
  color: var(--link-color);
  text-align: center;
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 12px;
  white-space: nowrap;
  opacity: 0;
  transition: opacity 0.4s;
  pointer-events: none;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  border: 1px solid var(--toolpad-border);
}

@media (hover: hover) {
  #toolpad a:focus-visible .tooltip,
  #toolpad button:focus-visible .tooltip,
  #toolpad a:hover .tooltip,
  #toolpad button:hover .tooltip {
    visibility: visible;
    opacity: 1;
  }
}

@media (hover: none) {
  #toolpad a:active .tooltip,
  #toolpad button:active .tooltip {
    visibility: visible;
    opacity: 1;
  }
}

@media (prefers-reduced-motion: reduce) {
  #toolpad {
    animation: none;
    transform: translate(-50%, -50%);
  }

  #toolpad::before,
  .dock-slot,
  #toolpad a,
  #toolpad button,
  .tooltip {
    transition: none;
  }

  .dock-bounce.bouncing {
    animation: none;
  }
}
</style>
