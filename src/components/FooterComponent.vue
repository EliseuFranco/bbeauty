<template>
    <footer class="mt-20 bg-yellow-900 text-white">
        <div class="w-[90%] mx-auto p-2 flex flex-col md:flex-row md:justify-between text-sm space-y-5 md:pt-7">
            <div class="p-2">
                <h2 class="text-xl font-semibold mb-1">BelBeauty</h2>
                <p class="max-w-96">Transformando cabelos e elevando a autoestima através da arte ancestral das tranças africanas.</p>
            </div>
            <div class="p-2">
                <h2 class="font-semibold">Links rápidos</h2>
                <ul>
                    <li>Serviços</li>
                    <li>Galeria</li>
                    <li>Marcação</li>
                </ul>
            </div>
            <div class="p-2">
                <h2 class="font-semibold mb-2">Contactos</h2>
                <div class=" flex items-center gap-2">
                    <Phone />
                    <span class="">+351 987654321</span>
                </div>
            </div>
        </div>
        <div class="w-[90%] mx-auto text-sm border-t p-4 text-center">
            <span>BelBeauty &copf;{{ new Date().getFullYear() }} todos os direitos reservados</span>
        </div>
    </footer>
</template>

<script setup>
    
    import { Phone } from 'lucide-vue-next';
    
</script>