<template>
  <nav class="Navbar w-full z-50">
    <div class=" max-w-1xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between Navbar_div">
        <!-- Logo -->
        <div class="flex-shrink-0 flex items-center">
          <p class="text-1x9"><b class="text-3xl">Pago </b> de </p>
          <img src="/src/assets/banco_chile.png" class="logo_imagen" />
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex md:items-center md:space-x-6 menu">
          <a href="#" class="lg:px-6">PRODUCTO Y TARIFA</a>
          <a href="#" class="lg:px-6">COMO CONTRATAR</a>
          <a href="#" class="lg:px-6">BENEFICIOS</a>
        </div>

        <!-- Botón Desktop -->
        <div class="hidden md:flex md:items-center md:space-x-6 menu">
          <button class="color_boton text-black px-6 py-2 rounded-full font-semibold">
            <p class="text-1xl">QUIERO CONTRATAR</p>
          </button>
        </div>

        <!-- Mobile menu button -->
        <div class="flex items-center md:hidden">
          <button @click="toggleMenu" class="focus:outline-none">
            <!-- Icono hamburguesa -->
            <svg
              v-if="!isOpen"
              class="h-6 w-6"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M4 6h16M4 12h16M4 18h16"
              />
            </svg>

            <!-- Icono X -->
            <svg
              v-else
              class="h-6 w-6"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M6 18L18 6M6 6l12 12"
              />
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Menu con animación -->
    <transition name="slide">
      <div v-if="isOpen" class="md:hidden bg-white shadow-lg flex flex-col py-4 fixed w-full top-16 left-0 menu ">
        <a href="#" class="block px-4 py-2 text-gray-700 hover:bg-gray-100">PRODUCTO Y TARIFA</a>
        <a href="#" class="block px-4 py-2 text-gray-700 hover:bg-gray-100">COMO CONTRATAR</a>
        <a href="#" class="block px-4 py-2 text-gray-700 hover:bg-gray-100">BENEFICIOS</a>

        <!-- Botón Mobile -->
        <div class="px-4 pt-2">
          <button class="w-full color_boton text-black px-6 py-2 rounded-full font-semibold">
            QUIERO CONTRATAR
          </button>
        </div>
      </div>
    </transition>
  </nav>

  <div class="flex justify-between banner">
    <img src="/src/assets/icono_camion.png" />
    <p> ¡Contrata hoy y obtén <b>los mejores beneficios!</b></p>
  </div>
</template>

<script setup>
import { ref } from "vue"

const isOpen = ref(false)

const toggleMenu = () => {
  isOpen.value = !isOpen.value
}
</script>

<style scoped>
/* Animación del menú desplegable */
.slide-enter-active,
.slide-leave-active {
  transition: all 0.3s ease;
}
.slide-enter-from {
  transform: translateY(-10px);
  opacity: 0;
}
.slide-leave-to {
  transform: translateY(-10px);
  opacity: 0;
}
</style>
