<script setup>
import { ref } from 'vue'

const props = defineProps({
  tarefa: { type: Object, required: true }
})

const emit = defineEmits(['atualizar', 'alternar', 'deletar'])

const editando = ref(false)
const textoEditado = ref('')
const descricaoEditada = ref('')

function iniciarEdicao() {
  editando.value = true
  textoEditado.value = props.tarefa.texto
  descricaoEditada.value = props.tarefa.descricao || ''
}

function salvarEdicao() {
  emit('atualizar', {
    texto: textoEditado.value,
    descricao: descricaoEditada.value
  })
  editando.value = false
}

function confirmarDelecao() {
  if (window.confirm(`Tem certeza que deseja excluir a tarefa "${props.tarefa.texto}"?`)) {
    emit('deletar')
  }
}
</script>

<template>
  <li class="tarefa" :class="{ concluida: tarefa.concluida }">
    <input
      type="checkbox"
      :checked="tarefa.concluida"
      @change="emit('alternar')"
    >

    <div class="conteudo">
      <template v-if="!editando">
        <span class="texto">{{ tarefa.texto }}</span>
        <span v-if="tarefa.descricao" class="descricao">{{ tarefa.descricao }}</span>
      </template>
      <template v-else>
        <input
          type="text"
          v-model="textoEditado"
          @keyup.enter="salvarEdicao"
          class="texto-input"
        >
        <textarea
          v-model="descricaoEditada"
          class="descricao-input"
          placeholder="Descrição (opcional)"
        ></textarea>
      </template>
    </div>

    <button
      v-if="!editando"
      class="btn-pequeno btn-editar"
      @click="iniciarEdicao"
    >Editar</button>
    <button
      v-else
      class="btn-pequeno btn-editar"
      @click="salvarEdicao"
    >Salvar</button>

    <button class="btn-pequeno btn-deletar" @click="confirmarDelecao" >
      Excluir
    </button>
  </li>
</template>

<style scoped>
.tarefa { display: flex; align-items: flex-start; gap: 10px; padding: 10px 0; border-bottom: 1px solid #eee; }
.tarefa input[type="checkbox"] { margin-top: 3px; }

.conteudo { flex: 1; display: flex; flex-direction: column; gap: 4px; }
.texto { font-size: 15px; }
.descricao { color: #888; font-size: 13px; white-space: pre-wrap; }

.concluida .texto { text-decoration: line-through; color: #aaa; }
.concluida .descricao { color: #ccc; }

.btn-pequeno { padding: 4px; border: none; background: none; font-size: 13px; }
</style>
