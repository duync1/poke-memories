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
</script>

<template>
  <div class="mx-auto bg-[#7e405f]">
    <template v-if="!selectedLevel">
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

    <template v-else>
      <div
        class="grid gap-3 mx-auto"
        :style="{
          gridTemplateColumns: `repeat(${selectedLevel.size}, ${cellSize}px)`,
          gridAutoRows: `${cellSize}px`,
        }"
      >
        <div v-for="i in gridItems" :key="i" class="w-full h-full">
          <Interact :front-image="`/images_pokemon/${i + 1}.png`" />
        </div>
      </div>

      <button
        class="mt-4 px-4 py-2 bg-[#EE9D9E] text-[#7e405f] font-bold rounded"
        @click="selectedLevel = null"
      >
        Back to menu
      </button>
    </template>
  </div>

  <footer
    class="fixed bottom-4 text-center text-[#EE9D9E] text-[1.5rem] w-full font-bold"
  >
    <p>This game by DuyNC</p>
  </footer>

  <!-- <Result /> -->
</template>
