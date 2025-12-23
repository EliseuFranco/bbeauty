<template>
    <section class="mt-70 md:mt-50 p-2 bg-yellow-50/10 backdrop-blur">
        <div class="text-center max-w-2xl mx-auto">
                <h4 class="text-yellow-700 mb-5">SERVIÇOS</h4>
                <h2 class="text-4xl font-bold mb-4 font-[times]">Estilos de Tranças</h2>
                <p class="text-yellow-900 min-w-64">Cada estilo é executado com técnicas profissionais e materiais de alta qualidade para garantir durabilidade e conforto.</p>
            </div>
        <div class="md:w-[90%] mx-auto grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-3 gap-6 p-4 mt-10">
            <div v-for="braid in braids" :key="braid.id" @mouseenter="activeBraid = braid.id" @mouseleave="activeBraid = null" class="border cursor-pointer border-gray-300 rounded-lg overflow-hidden shadow hover:shadow-lg transition-shadow duration-300">
                <div class="p-4">
                    <h3 class="text-lg font-semibold mb-2 font-[times]" :class="{ 'text-yellow-600': activeBraid === braid.id }">{{ braid.name }}</h3>
                    <p class="text-gray-500 mb-2">{{ braid.description }}</p>
                    <div class="border-t border-gray-300 text-sm pt-3 text-gray-500 flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2">
                            <Clock :size="18"/>
                            <p class="text-gray-600 flex items-center gap-2">{{ braid.time }}</p>
                        </div>
                       <p class="text-yellow-600 text-white p-2 font-bold">Preço: € {{ braid.price }}</p>
                    </div>
                </div>
            </div>
        </div>
        <span class="block text-center mt-4 text-gray-500 text-xs">* Os preços são calculados com base no tamanho e complexidade do estilo escolhido, para um serviço personalizado contacte-nos.</span>
    </section>
</template>

<script setup>
    import { Clock } from 'lucide-vue-next';

    import { ref } from 'vue';
    const braids = ref([
        { id: 1, name: 'Trança Afro Clássica', image: '/public/hero_img.png' , price: 150, time: '2 horas' , description: 'Trança tradicional com um toque moderno.'},
        { id: 2, name: 'Trança Boxeadora', image: '/public/hero_img.png' , price: 180, time: '2 horas', description: 'Estilo robusto e elegante, perfeito para qualquer ocasião.'},
        { id: 3, name: 'Trança Fulani', image: '/public/hero_img.png' , price: 200, time: '2 horas', description: 'Trança elegante e sofisticada, ideal para eventos formais.'},
        { id: 4, name: 'Trança Rastafari', image: '/public/hero_img.png' , price: 170, time: '2 horas', description: 'Estilo vibrante e cheio de personalidade.'},
        { id: 5, name: 'Trança Senegalense', image: '/public/hero_img.png' , price: 190, time: '2 horas', description: 'Trança clássica com um toque africano.'},
        { id: 6, name: 'Trança Micro', image: '/public/hero_img.png' , price: 160, time: '2 horas', description: 'Trança fina e delicada, perfeita para cabelos mais finos.'},
    ]);

    const activeBraid = ref(null);


</script>