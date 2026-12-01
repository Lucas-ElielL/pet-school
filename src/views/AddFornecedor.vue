<script setup>
import { onMounted, ref } from 'vue';
import { useRouter } from 'vue-router';

const novoFornecedor = ref({
  nome: "",
  razao_social: "",
  cpf_cnpj: "",
  telefone: "",
  servico: ""
});

const router = useRouter();

const API_URL = 'http://localhost:3000';
const fornecedores = ref([]);
const carregandoFornecedores = ref(true);
const erro = ref('');

async function carregarFornecedores() {
  const resposta = await fetch(`${API_URL}/fornecedores`);
  console.log('load fornecedores', fornecedores);
  fornecedores.value = await resposta.json();
}

async function salvarFornecedor() {
  await fetch(`${API_URL}/fornecedores`, {
    method: 'POST',
    header: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(novoFornecedor.value),
  });
  router.push('/fornecedores');
}

onMounted(carregarFornecedores);
</script>

<template>
  <div>
    <header class="mb-4">
      <h1 class="text-2xl font-bold">Adicionar Fornecedores</h1>
      <p class="text-body-secondary mb-0">Cadastro de Fornecedores no sistema.</p>
    </header>



    <p v-if="carregandoFornecedores">Carregando Fornecedores ...</p>
    <div v-else>
      <p
        v-if="erro"
        class="alert alert-danger"
        role="alert"
      >
        {{ erro }}
      </p>
    </div>

    <form @submit.prevent="salvarFornecedor">
      <div class="col-md-6">
        <label
          for="nome"
          class="form-label"
        >
          Nome do Tutor
        </label>

        <input
          type="text"
          id="nome"
          v-model="novoFornecedor.nome"
          class="form-control"
          required
        />
      </div>
      <div class="col-md-6">
        <label
          for="razao_social"
          class="form-label"
        >
          Razão Social
        </label>

        <select name="razao_social" id="razao_social">
          <option value="" disabled>
            Selecione uma razão social
          </option>
          <option value="Pet Alimentos Ltda.">Pet Alimentos Ltda.</option>
          <option value="VetMais Distribuidora">VetMais Distribuidora</option>
          <option value="Banho Bom ME">Banho Bom ME</option>
          <option value="USO Materiais">USO Materiais</option> <!-- queria adicionar algumas opções à mais pra testar, mas não tive ideias e deixei só uma a mais.-->
        </select>
      </div>

      <div class="col-md-6">
        <label
          for="cpf_cnpj"
          class="form-label"
        >
          CPF/CNPJ
        </label>

        <input
          type="text"
          id="cpf_cnpj"
          v-model="novoFornecedor.cpf_cnpj"
          class="form-control"
          required
        />
      </div>

      <div class="col-md-6">
        <label
          for="telefone"
          class="form-label"
        >
          Telefone
        </label>

        <input
          type="text"
          id="telefone"
          v-model="novoFornecedor.telefone"
          class="form-control"
          required
        />
        </div>
        <div class="col-md-6">
        <label
          for="servico"
          class="form-label"
        >
          Tipo de Serviço
        </label>

        <select name="razao_social" id="razao_social">
          <option value="" disabled>
            Selecione um tipo de serviço
          </option>
          <option value="Ração">Ração</option>
          <option value="Medicamentos">Medicamentos</option>
          <option value="Banho=">Banho</option>
          <option value="Materiais Médicos">Materiais Médicos</option> <!-- Serviço da USO materiais.-->
        </select>
      </div>
      <button
        type="submit"
        class="btn btn-primary"
      >
        Salvar Fornecedor
      </button>


    </form>
  </div>
</template>
