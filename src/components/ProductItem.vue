<script setup>
defineProps({
  produto: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['remover'])

function removerItem(id) {
  emit('remover', id)
}
</script>

<template>
  <li class="produto-item">
    <span>{{ produto.nome }}</span>

    <button class="botao-remover" @click="removerItem(produto.id)">
      Remover
    </button>
  </li>
</template>
