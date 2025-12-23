<template>
    <section class="fixed flex-col inset-0 bg-black bg-black/75 flex items-center justify-center z-50 p-4 w-full">
        <div class="w-full flex justify-end ">
            <button class="cursor-pointer top-4 right-0 text-white text-xl px-4 py-2 rounded-xl hover:bg-black/75 cursor-pointer" @click="$emit('close')">x</button>
        </div>
        <div class="w-[90%] h-[90%] mx-auto rounded-lg shadow-lg o">
            <img :src="imageSrc" alt="Image" class="mx-auto rounded-2xl h-full object-top transform transition-transform duration-300" />
        </div>
    </section>
</template>

<script setup>
import { defineProps } from 'vue';

defineProps({
    imageSrc: {
        type: String,
        required: true
    }
});

defineEmits(['close']);
</script>