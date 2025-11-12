<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount } from "vue";
import Card from "./Card.vue";
import Interact from "./Interact.vue";
import Result from "./Result.vue";

const selectedLevel = ref<{ level: string; size: number } | null>(null);

function handleSelect({ level, size }: { level: string; size: number }) {
  selectedLevel.value = { level, size };
}

const gridItems = computed(() => {
  if (!selectedLevel.value) return [] as number[];
  const n = selectedLevel.value.size * selectedLevel.value.size;
  return Array.from({ length: n }, (_, i) => i);
});

const allImages = Array.from(
  { length: 64 },
  (_, i) => `/images_pokemon/${i + 1}.png`
);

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

const windowWidth = ref(window.innerWidth);
const windowHeight = ref(window.innerHeight);

const cellSize = computed(() => {
  if (!selectedLevel.value) return 100;

  const size = selectedLevel.value.size;
  const gap = 16;
  const footerHeight = 80;
  const buttonHeight = 60;
  const horizontalPadding = 40;
  const verticalPadding = 40;

  const maxWidth = Math.min(1200, windowWidth.value - horizontalPadding);
  const cellWidthFromViewport = (maxWidth - (size - 1) * gap) / size;

  const availableHeight =
    windowHeight.value - footerHeight - buttonHeight - verticalPadding;
  const cellHeightFromViewport = (availableHeight - (size - 1) * gap) / size;

  const calculatedSize = Math.floor(
    Math.min(cellWidthFromViewport, cellHeightFromViewport)
  );

  return Math.max(40, Math.min(150, calculatedSize));
});

function handleResize() {
  windowWidth.value = window.innerWidth;
  windowHeight.value = window.innerHeight;
}

onMounted(() => {
  window.addEventListener("resize", handleResize);
});

onBeforeUnmount(() => {
  window.removeEventListener("resize", handleResize);
});
const flippedCards = ref<number[]>([]);
const matchedCards = ref<number[]>([]);
const score = ref(0);
const showResult = ref(false);

const totalPairs = computed(() => {
  if (!selectedLevel.value) return 0;
  return (selectedLevel.value.size * selectedLevel.value.size) / 2;
});

function handleFlip(index: number) {
  if (
    flippedCards.value.includes(index) ||
    matchedCards.value.includes(index)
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

      // Cộng 100 điểm cho mỗi lần match đúng
      score.value += 100;

      // Kiểm tra win condition
      if (matchedCards.value.length === shuffledImages.value.length) {
        setTimeout(() => {
          showResult.value = true;
        }, 500);
      }
    } else {
      setTimeout(() => {
        flippedCards.value = [];
      }, 1500);
    }
  }
}

function resetGame() {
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
            :size="4"
            level="Easy"
            @click="handleSelect({ level: 'Easy', size: 4 })"
          />
          <Card
            :size="6"
            level="Normal"
            @click="handleSelect({ level: 'Normal', size: 6 })"
          />
          <Card
            :size="8"
            level="Hard"
            @click="handleSelect({ level: 'Hard', size: 8 })"
          />
          <Card
            :size="10"
            level="Super Hard"
            @click="handleSelect({ level: 'Super Hard', size: 10 })"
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

  <footer
    v-if="!showResult"
    class="fixed bottom-4 text-center text-[#EE9D9E] text-[1.5rem] w-full font-bold"
  >
    <p>This game by DuyNC</p>
  </footer>
</template>
