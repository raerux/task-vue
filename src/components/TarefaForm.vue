<script setup>
import { ref } from 'vue'

const emit = defineEmits(['adicionar'])

const novaTarefa = ref('')
const novaDescricao = ref('')

function adicionar() {
  if (novaTarefa.value.trim() === '') return

  emit('adicionar', novaTarefa.value, novaDescricao.value)

  novaTarefa.value = ''
  novaDescricao.value = ''
}
</script>

<template>
  <div class="formulario">
    <input
      type="text"
      v-model="novaTarefa"
      @keyup.enter="adicionar"
      placeholder="O que precisa ser feito?"
    >
    <textarea
      v-model="novaDescricao"
      class="descricao-input"
      placeholder="Descrição (opcional)"
    ></textarea>
    <button class="btn-adicionar" @click="adicionar">Adicionar</button>
  </div>
</template>

<style scoped>
.formulario { display: flex; flex-direction: column; gap: 8px; margin-bottom: 20px; }
</style>
