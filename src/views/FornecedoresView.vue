<script setup>
import { onMounted, ref } from 'vue';
import { RouterLink } from 'vue-router';

const API_URL = 'http://localhost:3000';
const fornecedores = ref([]);
const loading = ref(true);

async function carregarDados() {
  const respostaFornecedores = await fetch(`${API_URL}/fornecedores`);
  fornecedores.value = await respostaFornecedores.json();

  console.log('Fornecedores:', fornecedores.value);

  loading.value = false;
}

async function exluirFornecedor(id) {
  const confirmarExclusao = window.confirm('Deseja realmente escluir o fornecedor?');
  if (confirmarExclusao) {
    await fetch(`${API_URL}/fornecedores/${id}`, {
      method: 'DELETE',
    });
    await carregarDados();
  }
}

onMounted(carregarDados);
//Observação: A página de atualizar e de criar/cadastrar um fornecedor estão dadndo probleam. A página de cadastro não está carregando e a de atualizar não está completa.
</script>

<template>
  <div>
    <header class="mb-4">
      <h1 class="text-2xl font-bold">Listagem de Fornecedores</h1>
      <p class="text-body-secondary mb-0">
        Listagem dos Fornecedores cadastrados no sistema.
      </p>
    </header>

    <RouterLink
      class="btn btn-primary"
      :to="{ name: 'adicionar-fornecedor' }"
    >
      Adicionar Fornecedor
    </RouterLink>

    <table class="table table-striped table-hover">
      <thead>
        <tr>
          <th>ID</th>
          <th>Nome</th>
          <th>Razão Social</th>
          <th>CPF/CNPJ</th>
          <th>Telefone</th>
          <th>Tipo de Serviço</th>
          <th>Ações</th>
        </tr>
      </thead>

      <tbody>
        <tr
          v-for="fornecedor in fornecedores"
          :key="fornecedor.id"
        >
          <td>{{ fornecedor.id }}</td>
          <td>{{ fornecedor.nome }}</td>
          <td>{{ fornecedor.razao_social }}</td>
          <td>{{ fornecedor.cpf_cnpj }}</td>
          <td>{{ fornecedor.servico }}</td>
          <td>{{ fornecedor.telefone }}</td>
          <td>
           <RouterLink :to="`/fornecedores/${fornecedor.id}`"> Visualizar </RouterLink>
            <RouterLink :to="`/fornecedores/atualizar/${fornecedor.id}`"> Atualizar </RouterLink>
            <button class="btn btn-danger " @click="exluirFornecedor(fornecedor.id)"> Excluir </button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>
