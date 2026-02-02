<script setup>
  import { reactive, computed } from 'vue';
  import Cabecalho from './components/Cabecalho.vue';
  import Formulario from './components/Formulario.vue';

  const estado = reactive({
    numero1: 0,
    numero2: 0,
    operador: 'adicao'
  });

  const resultadoTotal = computed(() => {
    const { numero1, numero2, operador } = estado;
    const n1 = Number(numero1);
    const n2 = Number(numero2);

    switch (operador) {
      case 'adicao': return n1 + n2;
      case 'subtracao': return n1 - n2;
      case 'multiplicacao': return n1 * n2;
      case 'divisao': return n2 !== 0 ? (n1 / n2).toFixed(2) : 'Não é possível dividir por 0';
      default: return 0;
    }
  });
</script>

<template>
  <div class="container">
    <Cabecalho />
    
    <div class="card p-4 shadow-sm">
      <Formulario 
        :numero1="estado.numero1"
        :numero2="estado.numero2"
        :operador="estado.operador"
        :atualiza-numero1="e => estado.numero1 = e.target.value"
        :atualiza-numero2="e => estado.numero2 = e.target.value"
        :atualiza-operador="e => estado.operador = e.target.value"
      />

      <div class="row mt-4 text-center">
        <div class="col">
          <h2 class="display-4">Resultado: {{ resultadoTotal }}</h2>
        </div>
      </div>
    </div>
  </div>
</template>