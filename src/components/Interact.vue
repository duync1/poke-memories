<script setup lang="ts">
import { ref, watch } from "vue";

const props = defineProps({
  frontImage: String,
  isFlipped: Boolean,
});

const emit = defineEmits(["flip"]);

const isFlippedLocal = ref(false);

watch(
  () => props.isFlipped,
  (val) => {
    isFlippedLocal.value = val;
  }
);

const backImage = "/public/images_pokemon/icon_back.png";

const flipCard = () => {
  emit("flip");
};
</script>

<template>
  <div
    class="w-full h-full rounded-[1rem] overflow-hidden shadow-[0px_3px_18px_3px_rgba(0,0,0,0.2)] cursor-pointer flex items-center justify-center"
    @click="flipCard"
  >
    <div
      class="card-flipper w-full h-full transition-transform duration-500"
      :class="{ 'is-flipped': isFlippedLocal }"
    >
      <div class="card-face card-back-face">
        <img :src="backImage" alt="" class="w-[50%] h-[50%] object-cover" />
      </div>

      <div class="card-face card-front-face">
        <img
          :src="props.frontImage"
          alt=""
          class="w-[70%] h-[70%] object-cover"
        />
      </div>
    </div>
  </div>
</template>

<style scoped>
.card-flipper {
  position: relative;
  transform-style: preserve-3d;
}

.card-flipper.is-flipped {
  transform: rotateY(180deg);
}

.card-face {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
  border-radius: 1rem;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}

.card-back-face {
  transform: rotateY(0deg);
  background: #7e405f;
}

.card-front-face {
  transform: rotateY(180deg);
  background: #ee9d9e;
}
</style>
