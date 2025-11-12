<script setup lang="ts">
const props = defineProps({
  score: Number,
});

const emit = defineEmits(["restart"]);

function handleRestart() {
  emit("restart");
}
</script>

<template>
  <div
    class="bg-[#7e405f] text-[#EE9D9E] flex flex-col items-center justify-center h-[100vh] gap-8"
  >
    <h1 class="text-[4.5rem]">✨ Congratulations ✨</h1>
    <h2 class="text-[1.5rem]">🍓🍓🍓🍓🍓🍓🍓🍓🍓🍓🍓🍓</h2>
    <h3 class="text-[2.5rem]">Score: {{ props.score }} points</h3>
    <button
      class="bg-transparent border-2 border-[#EE9D9E] text-[#EE9D9E] px-6 py-3 rounded-lg hover:bg-[#EE9D9E] hover:text-[#7e405f] transition-all duration-500 ease-in-out cursor-pointer text-[1.5rem]"
      @click="handleRestart"
    >
      Start Again
    </button>
  </div>
</template>
