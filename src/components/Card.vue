<script setup lang="ts">
const props = defineProps({
  size: Number,
  level: String,
});
</script>

<template>
  <button
    class="w-[148px] h-[148px] bg-transparent border-2 border-[#ee9d9e] text-[#ee9d9e] rounded-lg hover:bg-[#EE9D9E] hover:text-[#7e405f] transition-all duration-500 ease-in-out hover:scale-105 cursor-pointer"
  >
    <h3 class="text-[2rem]">{{ props.size }} x {{ props.size }}</h3>
    <h4 class="text-[1.5rem]">{{ props.level }}</h4>
  </button>
</template>
