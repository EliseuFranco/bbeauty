<template>
  <section class="flex flex-col home">
   <div class="backdrop-blur h-full bg-linear-to-b from-transparent to-white/100">
       <div class="flex flex-col gap-4 justify-center items-start  md:w-[90%] mt-20 mx-auto p-2">
           <div class="ml-2">
                 <span class="text-xs rounded-xl text-yellow-700 bg-yellow-700/20 flex items-center gap-2 p-3"><Sparkle/>A arte da trança</span>
           </div>
            <div class="md:w-[700px]">
                <h2 class="text-5xl md:text-7xl font-semibold">Tranças que <br> <span class="text-yellow-600">Transformam</span></h2>
                <p class="text-gray-600 md:p-3 md:text-2xl mt-2 p-2">Descubra a arte ancestral das tranças africanas. Cada penteado é uma obra-prima única, criada com amor, técnica e dedicação para realçar a sua beleza natural.</p>
            </div>
            <div class="mt-4 flex items-center gap-2 md:text-sm p-2 md:ml-2">
                <button class="bg-linear-to-r from-yellow-600 to-yellow-700 text-white p-2 py-4 md:p-3 rounded cursor-pointer gap-2 hover:scale-105 transition-all ease-in-out duration-300 shadow">Agendar trança</button>
                <button class="ml-4 font-semibold text-yellow-700  py-4 p-2 md:p-3 hover:bg-yellow-700/20 hover:text-white transition-all ease-in-out duration-300 rounded cursor-pointer gap-2 border">Ver trabalhos</button>
            </div>
       </div>
         <Analytics />
   </div>
        
</section>
</template>

<script setup> 
    import {Sparkle} from "lucide-vue-next";
    import Analytics from "./Analytics.vue";

</script>

<style scoped>
.home {
    background-image: url('/public/hero_img.png');
    background-size: 100% auto;
    background-position: center top;
    background-repeat: no-repeat;
    height: 80vh;
}            

</style>