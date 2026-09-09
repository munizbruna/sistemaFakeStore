<script setup lang="ts">
/* Cadastro de NOVOS Produtos */
/* POST */
import { ref } from 'vue'

interface ProdutoCadastro {
  title: string
  price: number
  description: string
  category: string
  image: string
}

const produto = ref<ProdutoCadastro>({
  title: '',
  price: 0.1,
  description: '',
  category: '',
  image: '',
})

const mensagem = ref<string>('')
const carregando = ref<boolean>(false)

const cadastrarProduto = async () => {
  carregando.value = true
  mensagem.value = ''

  try {
    const resposta = await fetch('https://fakestoreapi.com/products', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(produto.value),
    })
    const dados = await resposta.json()
    mensagem.value = `Produto cadastrado com sucesso! Id Gerado: ${dados.id}`

    produto.value = {
      title: '',
      price: 0.1,
      description: '',
      category: '',
      image: '',
    }
  } catch (error) {
    console.log('Erro ao cadastrar produto', error)
    mensagem.value = 'Ocorreu um erro ao tentar cadastrar o produto.'
  } finally {
    carregando.value = false
  }
}
</script>

<template>
  <div class="cadastro-container">
    <h2>Cadastro de Produtos</h2>
    <form @submit.prevent="cadastrarProduto">
      <div class="campo">
        <label for="title">Título:</label>
        <input type="text" id="title" v-model="produto.title" required placeholder="Ex: Camiseta" />
      </div>

      <div class="campo">
        <label for="price">Preço:</label>
        <input type="number" id="price" v-model="produto.price" required step="0.01" min="0.1" />
      </div>

      <div class="campo">
        <label for="category">Categoria:</label>
        <input
          type="text"
          id="category"
          v-model="produto.category"
          required
          placeholder="Ex: vestuário"
        />
      </div>

      <div class="campo">
        <label for="image">URL da Imagem:</label>
        <input
          type="url"
          id="image"
          v-model="produto.image"
          required
          placeholder="http://exemplo.com/imagem.jpg"
        />
      </div>

      <div class="campo">
        <label for="description">Descrição:</label>
        <textarea
          id="description"
          v-model="produto.description"
          required
          rows="4"
          placeholder="Detalhes do produto..."
        ></textarea>
      </div>

      <button type="submit" :disabled="carregando">
        {{ carregando ? 'Cadastrando...' : 'Cadastrar Produto' }}
      </button>

      <p v-if="mensagem" class="mensagem">{{ mensagem }}</p>
    </form>
  </div>
</template>

<style></style>
