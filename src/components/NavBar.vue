<template>
  <nav
    class="h-16 p-4 flex justify-between items-center w-full border-b border-yellow-600/40 bg-white/70 backdrop-blur sticky top-0 left-0 z-50"
    ref="inicio"
  >
    <div class="w-full max-w-7xl mx-auto flex items-center justify-between">
      <h1 class="text-2xl font-bold">BelBeauty</h1>
      <div
        class="flex flex-col items-center p-5 gap-4 text-sm fixed top-15 z-50
               md:top-auto md:p-0 w-full left-0 h-screen
               md:relative md:w-auto md:h-auto md:flex-row text-yellow-900
               transition-transform duration-300"
        :class="isOpen && isMobile
          ? 'translate-x-0 bg-red-100'
          : '-translate-x-full md:translate-x-0'"
      >
        <button
          v-for="item in navItems"
          :key="item.label"
          @click="item.action"
          class="cursor-pointer transition-all ease-in-out duration-300 flex items-center gap-2"
          :class="item.primary
            ? 'bg-yellow-700 text-white p-3 rounded hover:bg-yellow-800 shadow'
            : 'hover:text-yellow-600'"
        >
          <component v-if="item.icon" :is="item.icon" />
          {{ item.label }}
        </button>
      </div>

      <div v-if="isMobile" @click="isOpen = !isOpen" class="cursor-pointer">
        <MenuIcon />
      </div>

    </div>
  </nav>
</template>

<script setup>
import { MenuIcon, Calendar } from "lucide-vue-next";
import { ref, onMounted, onBeforeUnmount } from "vue";

const isMobile = ref(window.innerWidth < 768);
const isOpen = ref(false);

const handleScrollTotop = () => {
  window.scrollTo({ top: 0, behavior: "smooth" });
};

const scrollTo = (section) => {
  console.log("Scroll para:", section);

};

const navItems = [
  { label: "Início", action: handleScrollTotop },
  { label: "Serviços", action: () => scrollTo("servico") },
  { label: "Galeria", action: () => scrollTo("galeria") },
  { label: "Criar Conta", action: () => scrollTo("conta") },
  {
    label: "Fazer marcação",
    action: () => scrollTo("marcacao"),
    icon: Calendar,
    primary: true,
  },
];


const handleResize = () => {
  isMobile.value = window.innerWidth < 768;
  if (!isMobile.value) isOpen.value = false;
};

onMounted(() => {
  window.addEventListener("resize", handleResize);
});

onBeforeUnmount(() => {
  window.removeEventListener("resize", handleResize);
});
</script>

