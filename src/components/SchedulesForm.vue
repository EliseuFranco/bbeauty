<template>
    <form class="max-w-3xl mx-auto bg-white p-6 rounded-lg shadow space-y-5 w-full text-sm text-gray-500 w-full border border-gray-300">
        <h3 class="font-[times] text-xl font-bold">Formulário de Marcação</h3>
  <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
    <div>
      <label class="block text-sm font-medium text-gray-500 mb-1">
        Nome
      </label>
      <input
        type="text"
        placeholder="Seu nome"
        class="w-full border border-gray-300 rounded-md px-3 py-2 focus:outline-none focus:ring-2 focus:ring-yellow-600"
      />
    </div>

    <div>
      <label class="block text-sm font-medium text-gray-500 mb-1">
        Contacto
      </label>
      <input
        type="tel"
        placeholder="Telefone"
        class="w-full border border-gray-300 rounded-md px-3 py-2 focus:outline-none focus:ring-2 focus:ring-yellow-600"
      />
    </div>
  </div>

  <div>
    <label class="block text-sm font-medium text-gray-500 mb-1">
      Email
    </label>
    <input
      type="email"
      placeholder="exemplo@email.com"
      class="w-full border border-gray-300 rounded-md px-3 py-2 focus:outline-none focus:ring-2 focus:ring-yellow-600"
    />
  </div>

  <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
    <div>
      <label class="block text-sm font-medium text-gray-700 mb-1">
        Tipo de Trança
      </label>
      <select
        class="w-full border border-gray-300 rounded-md px-3 py-2 bg-white focus:outline-none focus:ring-2 focus:ring-yellow-600">
        <option value="">Selecione</option>
        <option>Trança Afro Clássica</option>
        <option>Trança Boxeadora</option>
        <option>Trança Fulani</option>
        <option>Trança Senegalense</option>
        <option>Trança Micro</option>
      </select>
    </div>

    <div>
      <label class="block text-sm font-medium text-gray-700 mb-1">
        Data da Marcação
      </label>
      <input
        type="date"
        class="w-full border border-gray-300 rounded-md px-3 py-2 focus:outline-none focus:ring-2 focus:ring-yellow-600"
      />
    </div>

    <div class="w-full">
        <label for="message">Mensagem adicional</label>
        <textarea
          id="message"
          rows="4"
          cols="50"
          class="w-full border border-gray-300 rounded-md px-3 py-2 focus:outline-none focus:ring-2 focus:ring-yellow-600" placeholder="Descreva o estilo desejado, e informações que julgar relevantes..."></textarea>
    </div>
  </div>

  <div class="pt-4">
    <button
      type="submit"
      class="w-full bg-linear-to-r from-yellow-800 to-yellow-600 text-white py-3 rounded-md font-semibold hover:bg-yellow-900 transition flex items-center justify-center
       cursor-pointer gap-2 hover:opacity-90">
      <Send/>Marcar Consulta</button>
  </div>

</form>

</template>

<script setup>

    import { ref } from 'vue';
    import { Send } from 'lucide-vue-next';

</script>