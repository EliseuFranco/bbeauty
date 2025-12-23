<template>
    <section class="mt-30">
        <div class="p-3"> 
            <div class="text-center max-w-2xl mx-auto">
                <h4 class="text-center text-yellow-700 mb-3">PORTFÓLIO</h4>
                <h2 class="text-3xl font-bold text-center mb-5 font-[times]">Galeria de trabalhos</h2>
                <p class="text-center text-yellow-900"> Cada trança conta uma história. Veja alguns dos nossos trabalhos mais recentes e inspire-se para a sua próxima transformação.</p>
            </div>
            <div class="md:w-[90%] mx-auto grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-3 gap-6 p-4 mt-10">
                <div v-for="work in works" :key="work.id" @mouseenter="activeWork = work.id" @mouseleave="activeWork = null" @click="viewimage(work.image)"
                 class="fundo cursor-pointer w-full h-64 border border-gray-300 rounded-lg shadow hover:shadow-lg transition-shadow duration-300">
                    <div class="p-4 bg mt-auto h-full flex flex-col justify-end">
                        <h3 class="font-semibold rounded mb-2 p-2 bg-yellow-800 w-40 text-xs transition-all ease-in-out duration-300" :class="activeWork === work.id ? 'text-white  opacity-100 visible translate-y-0': 'opacity-0 invisible translate-y-full'">{{ work.title }}</h3>
                    </div> 
                </div>
            </div>
        </div>
        <ImageDisplay v-if="showFullImage" :imageSrc="imageSrc" @close="showFullImage = false"/>
    </section>
</template>

<script setup>

    import { ref } from 'vue';
    import ImageDisplay from './ImageDisplay.vue';

    const works = ref([
        { id: 1, title: 'Trança Afro Clássica', image: '/hero_img.png' },
        { id: 2, title: 'Trança Boxeadora', image: '/hero_img.png' },
        { id: 3, title: 'Trança Fulani', image: '/hero_img.png' },
        { id: 4, title: 'Trança Rastafari', image: '/hero_img.png' },
        { id: 5, title: 'Trança Senegalense', image: '/hero_img.png' },
        { id: 6, title: 'Trança Micro', image: '/hero_img.png' },
    ]);

    const activeWork = ref(null);
    const showFullImage = ref(false);
    const imageSrc = ref('');


    const viewimage = function(image) {
        showFullImage.value = true;
        imageSrc.value = image;
        // Lógica para visualizar a imagem em tamanho maior
        console.log('Visualizar imagem:', image);
    };


</script>


<style scoped>
.fundo {
    background-image: url("public/hero_img.png");
    background-size: cover;
    background-position: center top;
    background-repeat: no-repeat;
}
</style>