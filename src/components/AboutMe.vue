<template>
    <section class="mt-30 bg-yellow-50/20 space-y-10 py-10">
        <div class="w-[90%] mx-auto flex flex-col lg:flex-row items-center gap-10 justify-between gap-6">
            <div class="">
                <h4 class="text-yellow-600 mb-2">SOBRE MIM</h4>
                <h2 class="text-4xl font-[times] font-bold">A arte de trançar com alma</h2>
                <div class="py-5 text-justify  md:text-auto w-full">
                    <p class="text-yellow-900 text-justify text-base/7"> 
                        Olá! Sou uma africana apaixonada pela arte de trançar realçar a beleza da mulher africana. O que começou como uma brincadeira
                        de amida transformou-se numa carreira dedicada a realçar a beleza natural de quem procura pelos meus serviços.
                    </p>
                    <p class="text-justify mt-3 text-yellow-900 text-base/7">
                        Para mim, cada trança é mais do que um penteado — é uma forma de expressão, identidade e empoderamento. Trabalho com 
                        técnicas tradicionais e modernas para criar estilos únicos que refletem a personalidade de cada cliente.
                    </p>
                </div>
                <Me />
            </div>
            <div class="w-full">
                <div class="flex">
                   <div v-for="value in 3" :key="value" class="w-40 h-64 mb-4 rounded-lg shadow-lg overflow-hidden">

                   </div>
                </div>
            </div>
        </div>
    </section>
</template>

<script setup>

    import Me from './Me.vue';
   

</script>