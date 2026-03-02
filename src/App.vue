<script setup>
import { ref } from 'vue'
const contador = ref(0)
let numero = ref(1)

function incrementarContador() {
  if (contador.value < 10) {
    contador.value += Number(numero.value);
  }
  if(contador.value > 10){
    contador.value = 10
  } 
}

function decrementarContador() {
  if (contador.value > 0) {
    contador.value -= Number(numero.value);
  }
  if (contador.value <= 0) {
    contador.value = 0;
  }
}

function maxNumber(number) {
  if(number > 10){
    numero.value = 10
  }
  if(number <= 0){
    numero.value = 0
  }
}
</script>


<template>
  <div>
  <div>
  <h1>Contador: {{ contador }}</h1>
  </div>
    <div>
     Valor a incrimentar/decrementar:
    <input type="number" v-model="numero" :disabled="maxNumber(Number(numero))">
    </div>
    

  <div class="botaos">
  <button :disabled="contador >= 10" @click="incrementarContador">Incrimentar</button>
  <button :disabled="contador <= 0" @click="decrementarContador">Decrementar</button>
  </div>
  </div>

</template>


<style scoped>

body {
  margin: 0;
}

h1 {
  text-align: center;
  color: blue;
  font-size: 40px;
  margin-top: 80px;
}

div {
  text-align: center;
  margin: 20px;
}

input {
  width: 60px;
  padding: 5px;
}

.botaos {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-top: 30px;
}

button {
  background-color: blue;
  color: white;
  border: none;
  padding: 12px 25px;
  font-size: 16px;
  border-radius: 6px;
}

button:disabled {
  background-color: gray;
}

</style>
