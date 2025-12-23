<template>
    <section class="mt-30 bg-yellow-50/20 space-y-10 py-10">
        <div class="w-[90%] mx-auto flex flex-col items-center gap-10 justify-between ">
            <div class="text-center max-w-2xl mx-auto">
                <h4 class="text-yellow-600 mb-3">FEEDBACKS</h4>
                <h2 class="text-4xl font-[times] font-bold mb-3">O que nossos clientes dizem</h2>
                <p class="mb-3 text-yellow-900">A satisfação das nossas clientes é a nossa maior recompensa. Veja o que elas têm a dizer sobre a experiência.</p>
            </div>
            <div class="w-full flex items-center gap-4">
                <button class="cursor-pointer">
                    <ChevronLeft size="36"/>
                </button>
                <div class="grid grid-cols-3 gap-6 w-full overflow-x-auto p-5">
                    <div v-for="feedback in feedbacks" :key="feedback.id" class="bg-gray-50/70 border border-gray-100 backdrop-blur p-6 rounded-lg shadow-md ">
                        <Quote />
                        <div class="flex justify-end mb-2"></div>
                            <span v-for="n in feedback.star" :key="n" class="text-yellow-500">★</span>
                            <span v-for="n in 5 - feedback.star" :key="n" class="text-gray-300">★</span>
                        <p class="text-yellow-900 italic mb-4">"{{ feedback.comment }}"</p>
                        <div class="border-t p-1 border-gray-200">
                            <h3 class="text-yellow-700 font-bold text-right">- {{ feedback.name }}</h3>
                                                </div>
                        </div>
                </div>
                <button class="cursor-pointer">
                    <ChevronRight size="36"/>
                </button>
            </div>
        </div>
            
    </section>
</template>


<script setup>
    import { Quote, ChevronRight, ChevronLeft } from 'lucide-vue-next';
    import { ref } from 'vue';

    const feedbacks = ref([
        { id: 1, name: 'Ana Silva', comment: 'Excelente serviço! Minha trança ficou perfeita.', star: 5 },
        { id: 2, name: 'Maria Oliveira', comment: 'A qualidade e o atendimento são incríveis.', star: 4 },
        { id: 3, name: 'Carla Santos', comment: 'Recomendo a todos! Tranças maravilhosas.', star: 5 },
    ]);

</script>