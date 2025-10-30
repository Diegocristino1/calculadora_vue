<template>
  <div class="container py-5">
    <h1 class="text-center mb-4">🧮 Calculadora Aritmética</h1>

    <div class="card shadow-lg p-4">
      <div class="row g-3 align-items-center">

        <div class="col-md-4">
          <input 
            type="number" 
            class="form-control form-control-lg"
            v-model.number="num1" 
            placeholder="Primeiro número"
          />
        </div>

        <div class="col-md-4">
          <select 
            v-model="operacao" 
            class="form-select form-select-lg text-center"
          >
            <option value="+">+</option>
            <option value="-">−</option>
            <option value="*">×</option>
            <option value="/">÷</option>
          </select>
        </div>

        <div class="col-md-4">
          <input 
            type="number" 
            class="form-control form-control-lg"
            v-model.number="num2" 
            placeholder="Segundo número"
          />
        </div>
      </div>

      <div class="text-center mt-4">
        <h3 class="fw-bold">
          Resultado: 
          <span class="text-primary">{{ resultado }}</span>
        </h3>
      </div>

      <div class="text-center mt-3">
        <button class="btn btn-outline-danger btn-lg" @click="limpar">
          Limpar
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const num1 = ref(null)
const num2 = ref(null)
const operacao = ref('+')

const resultado = computed(() => {
  if (num1.value === null || num2.value === null) return '—'
  switch (operacao.value) {
    case '+': return num1.value + num2.value
    case '-': return num1.value - num2.value
    case '*': return num1.value * num2.value
    case '/': 
      return num2.value !== 0 ? (num1.value / num2.value).toFixed(2) : 'Erro'
    default: return '—'
  }
})

const limpar = () => {
  num1.value = null
  num2.value = null
  operacao.value = '+'
}
</script>

<style scoped>
body {
  background-color: #f8f9fa;
}

.card {
  border-radius: 20px;
}
</style>
