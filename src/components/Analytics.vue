<template>
    <section class="w-full  mt-10 p-6">
        <div class="md:w-[90%] mx-auto flex flex-col justify-start items-start md:flex-row gap-5">
    
            <div class="flex flex-col">
                <span class="text-4xl text-yellow-600 font-bold font-[poppins]">{{ analyticsData.clients }}+</span>
                <span class="text-sm mt-2 text-yellow-800">Clientes Satisfeitos</span>
            </div>
            <div class="flex flex-col">
                <span class="text-4xl text-yellow-600 font-bold font-[poppins]">{{ analyticsData.experienceYears }}+</span>
                <span class="text-sm mt-2 text-yellow-800">Anos de Experiência</span>
            </div>
            <div class="flex flex-col">
                <span class="text-4xl text-yellow-600 font-bold font-[poppins]">{{ analyticsData.styles }}+</span>
                <span class="text-sm mt-2 text-yellow-800">Estilos de Tranças</span>
            </div>
        </div>
    </section>
</template>


<script setup>

    import { ref } from 'vue';

    const analyticsData = ref({
        clients: 500,
        styles: 50,
        experienceYears: 8
    });

</script>