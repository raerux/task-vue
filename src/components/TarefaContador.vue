<script setup>
defineProps({
  total: { type: Number, required: true },
  concluidas: { type: Number, required: true }
})
</script>

<template>
  <p v-if="total === 0" class="vazio">
    Nenhuma tarefa ainda. Adicione a primeira!
  </p>
  <p v-else class="contador">
    {{ total }} tarefa(s) — {{ concluidas }} concluída(s)
  </p>
</template>

<style scoped>
.vazio, .contador { color: #888; font-size: 14px; text-align: center; margin-top: 20px; }
</style>
