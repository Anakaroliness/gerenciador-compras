<script setup>
import { ref } from 'vue'
import ProductItem from './components/ProductItem.vue'

const novoProduto = ref('')
const produtos = ref([])

function adicionarProduto() {
  const nomeProduto = novoProduto.value.trim()

  if (nomeProduto === '') {
    return
  }

  produtos.value.push({
    id: Date.now(),
    nome: nomeProduto
  })

  novoProduto.value = ''
}

function removerProduto(id) {
  produtos.value = produtos.value.filter((produto) => produto.id !== id)
}
</script>

<template>
  <main class="container">
    <section class="card">
      <h1>Gerenciador de Compras</h1>

      <div class="formulario">
        <input
          v-model="novoProduto"
          type="text"
          placeholder="Digite o nome do produto"
          @keyup.enter="adicionarProduto"
        />

        <button @click="adicionarProduto">Adicionar</button>
      </div>

      <p class="contador">Total de itens: {{ produtos.length }}</p>

      <div v-if="produtos.length > 0">
        <h2>Minha Cesta de Compras</h2>

        <ul class="lista">
          <ProductItem
            v-for="produto in produtos"
            :key="produto.id"
            :produto="produto"
            @remover="removerProduto"
          />
        </ul>
      </div>

      <p v-else class="mensagem-vazia">
        Sua cesta está vazia! Adicione produtos para começar.
      </p>
    </section>
  </main>
</template>
