<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount } from "vue";
import Card from "./Card.vue";
import Interact from "./Interact.vue";
import Result from "./Result.vue";
import {
  GRID_GAP,
  FOOTER_HEIGHT,
  BUTTON_HEIGHT,
  HORIZONTAL_PADDING,
  VERTICAL_PADDING,
  MAX_GRID_WIDTH,
  MIN_CELL_SIZE,
  MAX_CELL_SIZE,
  DEFAULT_SIZE,
} from "../constants/game";

// Variable for selected level
const selectedLevel = ref<{ level: string; size: number } | null>(null);

// Level options
const LEVELS = [
  { level: "Easy", size: 4 },
  { level: "Normal", size: 6 },
  { level: "Hard", size: 8 },
  { level: "Super Hard", size: 10 },
];

// Function to select level
function handleSelect({ level, size }: { level: string; size: number }) {
  selectedLevel.value = { level, size };
}

// Variable for images
const allImages = Array.from({ length: 64 }, (_, i) => `/images/${i + 1}.png`);

// Function to shuffle and select images based on level
const shuffledImages = computed(() => {
  if (!selectedLevel.value) return [];
  const totalCells = selectedLevel.value.size ** 2;
  const pairsCount = totalCells / 2;

  const selected = [...allImages]
    .sort(() => Math.random() - 0.5)
    .slice(0, pairsCount);

  const paired = [...selected, ...selected];
  return paired.sort(() => Math.random() - 0.5);
});

// Responsive cell size calculation
const windowWidth = ref(window.innerWidth);
const windowHeight = ref(window.innerHeight);
const cellSize = computed(() => {
  if (!selectedLevel.value) return DEFAULT_SIZE;

  const size = selectedLevel.value.size;

  const maxWidth = Math.min(
    MAX_GRID_WIDTH,
    windowWidth.value - HORIZONTAL_PADDING
  );
  const cellWidthFromViewport = (maxWidth - (size - 1) * GRID_GAP) / size;

  const availableHeight =
    windowHeight.value - FOOTER_HEIGHT - BUTTON_HEIGHT - VERTICAL_PADDING;
  const cellHeightFromViewport =
    (availableHeight - (size - 1) * GRID_GAP) / size;

  const calculatedSize = Math.floor(
    Math.min(cellWidthFromViewport, cellHeightFromViewport)
  );

  return Math.max(MIN_CELL_SIZE, Math.min(MAX_CELL_SIZE, calculatedSize));
});

function handleResize() {
  windowWidth.value = window.innerWidth;
  windowHeight.value = window.innerHeight;
}

// Event listeners for window resize
onMounted(() => {
  window.addEventListener("resize", handleResize);
});

// Cleanup on unmount
onBeforeUnmount(() => {
  window.removeEventListener("resize", handleResize);
  clearAllTimeouts(); // Clear tất cả timeouts khi component unmount
});

// Game state variables
const flippedCards = ref<number[]>([]);
const matchedCards = ref<number[]>([]);
const score = ref(0);
const showResult = ref(false);

// Timeout IDs for cleanup
const flipTimeoutId = ref<number | null>(null);
const resultTimeoutId = ref<number | null>(null);

// Function to cleanup all timeouts
function clearAllTimeouts() {
  if (flipTimeoutId.value !== null) {
    clearTimeout(flipTimeoutId.value);
    flipTimeoutId.value = null;
  }
  if (resultTimeoutId.value !== null) {
    clearTimeout(resultTimeoutId.value);
    resultTimeoutId.value = null;
  }
}

// Function to handle card flip
function handleFlip(index: number) {
  if (
    flippedCards.value.includes(index) ||
    matchedCards.value.includes(index) ||
    flippedCards.value.length >= 2
  ) {
    return;
  }

  flippedCards.value.push(index);

  if (flippedCards.value.length === 2) {
    const [first, second] = flippedCards.value;
    const isMatch =
      shuffledImages.value[first as number] ===
      shuffledImages.value[second as number];

    if (isMatch) {
      matchedCards.value.push(first as number, second as number);
      flippedCards.value = [];

      score.value += 100;

      if (matchedCards.value.length === shuffledImages.value.length) {
        resultTimeoutId.value = setTimeout(() => {
          showResult.value = true;
          resultTimeoutId.value = null;
        }, 500);
      }
    } else {
      flipTimeoutId.value = setTimeout(() => {
        flippedCards.value = [];
        flipTimeoutId.value = null;
      }, 1500);
    }
  }
}

// Function to reset the game
function resetGame() {
  clearAllTimeouts();
  selectedLevel.value = null;
  flippedCards.value = [];
  matchedCards.value = [];
  score.value = 0;
  showResult.value = false;
}
</script>

<template>
  <div class="mx-auto bg-[#7e405f]">
    <!-- Result Screen -->
    <template v-if="showResult">
      <Result :score="score" @restart="resetGame" />
    </template>

    <!-- Menu Screen -->
    <template v-else-if="!selectedLevel">
      <div class="flex flex-col items-center gap-8 mt-20">
        <h1 class="text-4xl font-bold text-[#EE9D9E] text-[4.5rem] uppercase">
          Poke Memories
        </h1>
        <h2 class="text-xl text-[#EE9D9E] text-[2rem]">
          Select mode to start game
        </h2>
        <div class="grid grid-cols-4 gap-8">
          <Card
            v-for="value in LEVELS"
            :key="value.level"
            :size="value.size"
            :level="value.level"
            @click="handleSelect(value)"
          />
        </div>
      </div>
    </template>

    <!-- Game Screen -->
    <template v-else>
      <div
        class="grid gap-3 mx-auto"
        :style="{
          gridTemplateColumns: `repeat(${selectedLevel.size}, ${cellSize}px)`,
          gridAutoRows: `${cellSize}px`,
        }"
      >
        <Interact
          v-for="(img, i) in shuffledImages"
          :key="i"
          :front-image="img"
          :is-flipped="flippedCards.includes(i) || matchedCards.includes(i)"
          @flip="() => handleFlip(i)"
        />
      </div>

      <button
        class="mt-4 px-4 py-2 bg-[#EE9D9E] text-[#7e405f] font-bold rounded"
        @click="resetGame"
      >
        Back to menu
      </button>
    </template>
  </div>

  <!-- Footer -->
  <footer
    v-if="!showResult"
    class="fixed bottom-4 text-center text-[#EE9D9E] text-[1.5rem] w-full font-bold"
  >
    <p>This game by DuyNC</p>
  </footer>
</template>
