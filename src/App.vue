<script>

  export default {
    data() {
    return {
      numero1: 0,
      numero2: 0,
      operacao: "somar"
    }
  },

  computed: {
    resultado() {
      switch (this.operacao) {
        case "somar":
        return this.numero1 + this.numero2;
        case "subtrair": 
        return this.numero1 - this.numero2;
        case "multiplicar": 
        return this.numero1 * this.numero2;
        case "dividir":
          return this.numero2 !== 0 ? this.numero1 / this.numero2 : "Erro e divisão por zero";
          default: 
          return 0;
      }
    }
  }
};

</script>

<template>
  <div class="container">
    <h1>Calculadora Aritimética</h1>

    <div class="fields">
      <input type="number" v-model.number="numero1" placeholder="Digite o primeiro número">

      <select  v-model="operacao">
        <option value="somar">Somar</option>
        <option value="subtrair">Subtrair</option>
        <option value="multiplicar">Multiplicar</option>
        <option value="dividir">Dividir</option>
      </select>

      <input type="number"  v-model.number="numero2" placeholder="Digite o segundo número">
    </div>

    <h2>Resultado: {{ resultado }}</h2>
  </div>
</template>

<style scoped>
  body{
    font-family: Arial, Helvetica, sans-serif;
  }

  .container{
    max-width: 400px;
    margin: auto;
    text-align: center;
  }

  .fields{
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  input, select{
    padding: 8px;
    font-size: 16px;
  }
</style>
