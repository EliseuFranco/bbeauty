<template>
    <section class=""> 
        <div class="">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-2">
                <div v-for="item in info" :key="item.id" class="flex flex-col gap-1 p-2 text-sm">
                    <div class="flex items-center gap-2">
                        <component :is="item.icon" class="text-yellow-700 mb-3 bg-yellow-800/20 rounded-full p-2" size="36"/>
                        <h3 class="ont-semibold mb-2 font-[times] font-bold">{{ item.title }}</h3>
                    </div>
                    <div>
                        <p class="text-yellow-900 text-base/7 text-sm w-64">{{ item.description }}</p>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>


<script setup>
    import { ref } from 'vue';
    import { Clock, Medal, Heart} from 'lucide-vue-next';

    const info = ref([
        {id: 1, title: 'Paixão pela arte', description: 'Cada trança é feita com amor e dedicação, respeitando a tradição africana.', icon: Heart},
        {id: 2,title:'Pontualidade', description: 'Compromisso com horários para garantir a melhor experiência aos clientes.', icon: Clock},
        {id: 3,title:'Qualidade', description: 'Cada cliente é único, e cada trança é adaptada ao seu estilo e personalidade.', icon: Medal},
    ]);
</script>