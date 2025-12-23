<template>
    <section class=" bg-yellow-50/20 space-y-10 py-10 w-full">
        <div class="w-[90%] mx-auto flex flex-col lg:flex-row items-center gap-10 justify-between gap-6">
            <div class="">
                <h4 class="text-yellow-600 mb-2">CONTACTOS</h4>
                <h2 class="text-4xl font-[times] font-bold">Marque a sua sessão</h2>
                <div class="py-5 text-justify  md:text-auto w-full">
                    <p class="text-yellow-900 text-justify text-base/7"> 
                       Pronta para transformar o seu visual? Entre em contacto para agendar a sua sessão ou esclarecer qualquer dúvida. Respondo em até 24 horas.
                    </p>
                </div>
                <div>
                    <div class="flex flex-col items-start gap-4 text-sm ">
                        <div v-for="cont in contacts" :key="cont.id" class="flex items-center gap-3">
                            <div class="p-2 bg-yellow-600 rounded-full">
                                <component :is="cont.icon" :size="30" class="p-1"/>
                            </div>
                            <div class="flex flex-col text-sm">
                                <span class="text-gray-500">{{ cont.description }}</span>
                                <span>{{ cont.contact }}</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            <SchedulesForm/>
            <div>
                
            </div>
        </div>
    </section>
        
</template>

<script setup>
import { icons, Instagram, Phone, Mail} from 'lucide-vue-next'; 
import SchedulesForm from './SchedulesForm.vue';
import { ref } from 'vue';

const contacts = ref(
    [
        {id: 1, contact: '+351 98765432', icon: Phone, description: 'Telemóvel / whatsapp'},
        {id: 1, contact: 'belBraids@gmail.com', icon: Mail, description: 'Email'},
    ]
)
    
</script>