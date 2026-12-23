<script setup lang="ts">
// Keep the contours independent of font loading so the facets always meet the stems.
const a = 'm0 45c0-23 16-39 38-39q11 0 19 7l18-9-4 55q-1 13 7 20h-25l-3-9q-9 11-23 11c-18 0-27-15-27-36z m24 0c0 13 5 19 12 19q9 0 14-11l2-25q-4-6-11-6c-10 0-17 10-17 23z'
const lettering = [
  'M7 131Q18 123 21 104L32 41Q34 33 21 22L59 22 78 79 109 22H143Q132 30 132 43L130 104Q129 119 140 127L99 127Q106 120 106 106L108 59 72 133 47 59 40 109Q38 120 47 126Z',
  `M148 44${a}`,
  'M233 123Q237 117 238 104L241 71Q242 62 235 56L264 46 264 59Q277 46 292 48C309 50 311 63 310 78L308 105Q307 117 315 123H279Q284 117 284 106L286 79Q287 65 278 66Q269 66 263 76L261 106Q260 117 267 123Z',
  `M324 44${a}`,
  'M531 89Q517 128 480 128C449 128 432 108 434 77C436 42 464 17 497 17Q513 17 526 23L537 16 528 57Q517 35 498 35C477 35 463 55 462 79C461 97 471 108 488 108Q511 108 531 89Z',
  'M537 87C539 63 558 47 582 47C605 47 621 62 619 85C617 109 599 126 575 126C551 126 535 110 537 87Z M554 87Q575 83 581 60Q581 82 602 85Q580 90 575 113Q575 91 554 87Z',
  'M625 123Q632 117 633 104L635 73Q636 63 629 57L658 47 658 64Q669 45 689 48L681 73Q666 65 657 84L655 105Q654 117 662 123Z',
  'M758 101Q748 126 718 126C695 126 682 110 685 87C688 63 706 47 729 47Q760 47 759 81L708 97Q711 109 728 109Q742 109 758 101Z M708 84L737 74Q738 62 727 62Q712 62 708 84Z'
].join(' ')
const star = 'M0-13Q1-1 10 0Q1 1 0 13Q-1 1-10 0Q-1-1 0-13Z'

// Each curve ends at the same height and slope so a one-period translation loops.
const wave = (level: number, amplitude: number) =>
  `M0 ${level}` + `c32 ${-amplitude} 48 ${-amplitude} 80 0s48 ${amplitude} 80 0`.repeat(6) + 'V160H0Z'

const surface = wave(76, 10)
const current = wave(70, -8)
const bubbles = [
  [36, 2.8], [75, 1.9], [118, 3.4], [160, 2], [209, 3], [250, 2.4],
  [294, 3.1], [337, 2.5], [385, 1.8], [450, 3.3], [482, 2.1], [555, 2.6],
  [606, 3.2], [645, 2.2], [698, 3.1], [731, 2.2]
]
</script>

<template>
  <svg class="mana-title" viewBox="0 0 768 164" role="img" aria-label="Mana Core">
    <defs>
      <path id="mc-letters" :d="lettering" fill-rule="evenodd" clip-rule="evenodd"/>
      <clipPath id="mc-face"><use href="#mc-letters"/></clipPath>
      <linearGradient id="mc-crystal" gradientUnits="userSpaceOnUse" x1="0" y1="17" x2="0" y2="130">
        <stop stop-color="white"/>
        <stop offset=".28" stop-color="var(--ice)"/>
        <stop offset=".57" stop-color="var(--mc-accent-3)"/>
      </linearGradient>
      <linearGradient id="mc-mana" gradientUnits="userSpaceOnUse" x1="0" y1="66" x2="0" y2="131">
        <stop stop-color="var(--foam)"/>
        <stop offset=".32" stop-color="var(--mc-accent-1)"/>
        <stop offset=".78" stop-color="var(--mc-accent-2)"/>
        <stop offset="1" stop-color="var(--mc-accent-3)"/>
      </linearGradient>
      <radialGradient id="mc-bubble" fx=".32" fy=".25">
        <stop stop-color="white"/>
        <stop offset=".42" stop-color="white" stop-opacity=".18"/>
        <stop offset="1" stop-color="white" stop-opacity=".9"/>
      </radialGradient>
      <linearGradient id="mc-edge" x2="0" y2="1">
        <stop stop-color="var(--rim)"/>
        <stop offset="1" stop-color="var(--mc-accent-2)"/>
      </linearGradient>
      <pattern id="mc-cut" patternUnits="userSpaceOnUse" width="156" height="130">
        <path fill="white" opacity=".24" d="M0 104 31 66 60 130Z M95 0 68 90 119 52Z M125 106 156 104 156 49Z"/>
        <path fill="var(--deep)" opacity=".24" d="M0 49 31 66 0 104Z M31 66 68 90 60 130Z M68 90 119 52 125 106Z M125 106 156 104 156 130Z"/>
      </pattern>
    </defs>

    <use href="#mc-letters" y="6" fill="var(--deep)" stroke="var(--deep)" stroke-width="4" stroke-linejoin="round"/>
    <use href="#mc-letters" y="3" fill="var(--mc-accent-3)" stroke="var(--mc-accent-3)" stroke-width="3" stroke-linejoin="round"/>
    <use href="#mc-letters" fill="url(#mc-crystal)"/>
    <g clip-path="url(#mc-face)">
      <path class="flow current" :d="current" fill="var(--mc-accent-1)" opacity=".58"/>
      <path class="flow" :d="surface" fill="url(#mc-mana)" stroke="var(--foam)" stroke-width="2.5"/>
      <g fill="url(#mc-bubble)">
        <circle
          v-for="([x, r], i) in bubbles" :key="x" class="bubble"
          :cx="x" cy="113" :r="r"
          :style="{ animationDelay: `-${(i * 1.5) % 4}s` }"
        />
      </g>
      <rect width="768" height="164" fill="url(#mc-cut)"/>
      <path class="glint" fill="white" opacity=".22" d="M-120 150-50 0H-4L-74 150Z M-144 150-74 0H-64L-134 150Z"/>
      <use href="#mc-letters" fill="none" stroke="var(--deep)" stroke-width="8" opacity=".24" y="-3"/>
      <use href="#mc-letters" fill="none" stroke="white" stroke-width="7" opacity=".38" y="3"/>
    </g>
    <use href="#mc-letters" fill="none" stroke="url(#mc-edge)" stroke-width="1.5" stroke-linejoin="round"/>
    <g fill="white">
      <path :d="star" transform="translate(111 22)"/>
      <path :d="star" transform="translate(365 50) scale(.7)"/>
      <path :d="star" transform="translate(515 21) scale(.8)"/>
      <path :d="star" transform="translate(749 55) scale(.58)"/>
    </g>
  </svg>
</template>

<style scoped>
.mana-title {
  --foam: color-mix(in srgb, var(--mc-accent-1) 28%, white);
  --rim: var(--mc-accent-3);
  --ice: var(--mc-accent-1);
  --deep: color-mix(in srgb, var(--mc-accent-3) 68%, black);
  display: block;
  width: 100%;
  height: auto;
}
:root.dark .mana-title {
  --rim: white;
  --ice: color-mix(in srgb, var(--mc-accent-1) 40%, white);
}
.bubble { opacity: 0; }
@media (prefers-reduced-motion: no-preference) {
  .flow { animation: mana-flow 2s linear infinite; }
  .current { animation-duration: 4s; animation-direction: reverse; }
  .bubble { animation: mana-rise 4s ease-in infinite; }
  .bubble:nth-child(3n) { animation-duration: 2s; }
  @keyframes mana-flow {
    to { transform: translateX(-160px); }
  }
  @keyframes mana-rise {
    0% { transform: translateY(9px); opacity: 0; }
    25%, 70% { opacity: .78; }
    100% { transform: translate(3px, -39px); opacity: 0; }
  }
  .glint { animation: mana-glint 8s ease-in-out infinite; }
  @keyframes mana-glint {
    0%, 65% { transform: translateX(0); }
    98%, 100% { transform: translateX(930px); }
  }
}
</style>
