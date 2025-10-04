<template>
  <div class="slide w-full overflow-hidden relative">
    <!-- Slides -->
    <div
      class="flex slide_media transition-transform duration-500"
      :style="{ transform: `translateX(-${currentIndex * 100}%)` }"
    >
      <div
        v-for="(slide, index) in slides"
        :key="index"
        class="min-w-full slide_media flex flex-col md:flex-row items-center justify-center bg-gradient-to-br text-white rounded-b-3xl"
      >
        <!-- Imagen izquierda (oculta en mobile) -->
        <div class="slide_imagen mt-6 md:mt-0 flex justify-center hidden md:flex slide_movil" >
          <img :src="slide.image" class="w-64 md:w-96 slide_movil" alt="slide image" />
        </div>

        <!-- Texto -->
        <div class="slide_texto text-center px-6">
          <p v-html="slide.title"></p>

          <div class="flex gap-4 justify-center md:justify-start mt-4">
            <button class="color_boton text-black px-6 py-2 rounded-full font-semibold">
              {{ slide.primaryButton }}
            </button>
            <button class="border border-white px-6 py-2 rounded-full">
              {{ slide.secondaryButton }}
            </button>
          </div>
        </div>

        <!-- Imagen derecha -->
        <div class="mt-6 md:mt-0 md:w-1/2 flex justify-center slide_web">
          <img :src="slide.image" class="w-64 slide_img .slide_web" alt="slide image" />
        </div>
      </div>
    </div>

    <!-- Controles abajo -->
    <div class="absolute bottom-4 left-1/2 transform -translate-x-1/2 flex items-center gap-4">
      <!-- Prev -->
      <button
        @click="prev"
        class="bg-white text-black rounded-full p-3 shadow-md hover:bg-gray-200"
      >
        &#8592;
      </button>

      <!-- Pausa / Play -->
      <button
        @click="togglePlay"
        class="bg-white text-black rounded-full p-3 shadow-md hover:bg-gray-200"
      >
        {{ isPlaying ? "⏸" : "▶" }}
      </button>

      <!-- Next -->
      <button
        @click="next"
        class="bg-white text-black rounded-full p-3 shadow-md hover:bg-gray-200"
      >
        &#8594;
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from "vue";

const slides = [
  {
    title:
      'Hazte cliente empresa del Banco de Chile y <strong>obtén tu producto a costo $0*</strong>',
    primaryButton: "QUIERO CONTRATAR",
    secondaryButton: "NUESTRAS TARIFAS",
    image: "/src/assets/persona_banco.png",
  },
  {
    title: "Nueva promoción",
    primaryButton: "CONTRATAR SERVICIOS",
    secondaryButton: "VER TARIFAS",
    image: "/src/assets/persona_banco.png",
  },
  {
    title: "Última promoción",
    primaryButton: "VER CUENTAS",
    secondaryButton: "VER BENEFICIOS",
    image: "/src/assets/persona_banco.png",
  },
];

const currentIndex = ref(0);
const isPlaying = ref(true);
let interval = null;

function next() {
  currentIndex.value = (currentIndex.value + 1) % slides.length;
}

function prev() {
  currentIndex.value = (currentIndex.value - 1 + slides.length) % slides.length;
}

function togglePlay() {
  isPlaying.value = !isPlaying.value;
  if (isPlaying.value) {
    startAutoPlay();
  } else {
    stopAutoPlay();
  }
}

function startAutoPlay() {
  stopAutoPlay();
  interval = setInterval(next, 4000);
}

function stopAutoPlay() {
  if (interval) clearInterval(interval);
}

onMounted(startAutoPlay);
onBeforeUnmount(stopAutoPlay);
</script>
