<script setup>
  import { onMounted, ref } from 'vue';
  import { RouterLink, useRoute } from 'vue-router';
  const fornecedor = ref({});

  const route = useRoute();
  const API_URL = 'http://localhost:3000';


  async function carregarFornecedor() {
    const idFornecedor = route.params.id;
    console.log('Id do Fornecedor:', idFornecedor);


  const respostaFornecedor = await fetch(`${API_URL}/fornecedores/${idFornecedor}`);
  fornecedor.value = await respostaFornecedor.json();
  }
  onMounted(carregarFornecedor);
</script>

<template>
  <h1> Nome do Fornecedor: {{ fornecedor.nome }}</h1>
  <p> Telefone: {{ fornecedor.telefone }}</p>
  <p> Razão Social: {{ fornecedor.razao_social }}</p>
  <p> CPF/CNPJ: {{ fornecedor.cpf_cnpj }}</p>
  <p> Serviço: {{ fornecedor.servico }}</p>
  <button class="btn default">
    <RouterLink :to="{ name: 'fornecedores' }">Voltar</RouterLink>
  </button>

</template>
