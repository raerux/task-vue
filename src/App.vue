<script setup>
import { ref, computed, onMounted } from 'vue'
import TarefaForm from './components/TarefaForm.vue'
import TarefaList from './components/TarefaList.vue'
import TarefaContador from './components/TarefaContador.vue'

const CHAVE = 'minhas-tarefas'
const tarefas = ref([])

function salvar() {
  localStorage.setItem(CHAVE, JSON.stringify(tarefas.value))
}

function carregar() {
  const dados = localStorage.getItem(CHAVE)
  if (dados) {
    tarefas.value = JSON.parse(dados)
  }
}

function adicionar(texto, descricao = '') {
  const limpo = texto.trim()
  if (limpo === '') return

  tarefas.value.push({
    id: Date.now(),
    texto: limpo,
    descricao: descricao.trim(),
    concluida: false
  })
  salvar()
}

function atualizar(id, { texto, descricao }) {
  const tarefa = tarefas.value.find(t => t.id === id)
  if (!tarefa) return

  if (texto !== undefined && texto.trim() !== '') {
    tarefa.texto = texto.trim()
  }
  if (descricao !== undefined) {
    tarefa.descricao = descricao.trim()
  }
  salvar()
}

function alternarConcluida(id) {
  const tarefa = tarefas.value.find(t => t.id === id)
  if (!tarefa) return

  tarefa.concluida = !tarefa.concluida
  salvar()
}

function deletar(id) {
  tarefas.value = tarefas.value.filter(t => t.id !== id)
  salvar()
}

const concluidas = computed(() =>
  tarefas.value.filter(t => t.concluida).length
)

onMounted(carregar)
</script>

<template>
  <div class="app">
    <h1>Minhas Tarefas</h1>
    <p class="subtitulo">Gerencie suas tarefas!</p>

    <TarefaForm @adicionar="adicionar" />

    <TarefaList
      :tarefas="tarefas"
      @atualizar="atualizar"
      @alternar="alternarConcluida"
      @deletar="deletar"
    />

    <TarefaContador :total="tarefas.length" :concluidas="concluidas" />
  </div>
</template>

<style scoped>
.app { max-width: 480px; margin: 40px auto; padding: 0 16px; }
h1 { font-size: 22px; }

.subtitulo { color: #888; font-size: 14px; margin-bottom: 20px; }
</style>
