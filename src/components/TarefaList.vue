<script setup>
import TarefaItem from './TarefaItem.vue'

defineProps({
  tarefas: { type: Array, required: true }
})

const emit = defineEmits(['atualizar', 'alternar', 'deletar'])
</script>

<template>
  <ul>
    <TarefaItem
      v-for="tarefa in tarefas"
      :key="tarefa.id"
      :tarefa="tarefa"
      @atualizar="dados => emit('atualizar', tarefa.id, dados)"
      @alternar="emit('alternar', tarefa.id)"
      @deletar="emit('deletar', tarefa.id)"
    />
  </ul>
</template>

<style scoped>
ul { list-style: none; }
</style>
