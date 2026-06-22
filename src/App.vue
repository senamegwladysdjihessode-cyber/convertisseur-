<template>
  <div class="tout">
  <h6><em>Gwladys</em></h6>
  <h2>Convertisseur</h2>
  <input v-model="montant" placeholder="montant à convertir">
  <button class="btn" @click="convertirEuro ()">Convertir en Euro</button>
  <button class="btn" @click="convertirFCFA ()">Convertir en FCFA</button>
  <p v-if="resultat"> {{ montant }} en {{ sens }}: {{ resultat }}</p>
 </div>
</template>
<script setup>
    import {ref, watch} from 'vue'
    const montant = ref()
    const sens = ref(" ")
    const resultat = ref("")
    watch(montant,(valeur)=>{
      if(valeur==""||valeur==0){
        resultat.value=""
      }
    })
    function convertirEuro (){
      sens.value ="euro"
      resultat.value= (montant.value/655.957).toFixed(2)+ "€"
    }
    function convertirFCFA (){
      sens.value="fcfa"
      resultat.value= (montant.value*655.957).toFixed(2)+ "FCFA"
    }
</script>
<style scoped>
.tout {
  max-width: 500px;
  margin: 80px auto;
  background: #1e1e2e;
  padding: 40px;
  border-radius: 16px;
  text-align: center;
  color: white;
  box-shadow: 0 8px 32px rgba(0,0,0,0.3);
}

h6 {
  color: #cdd6f4;
  margin-bottom: 5px;
}

h2 {
  color: #cdd6f4;
  font-size: 28px;
  margin-bottom: 30px;
}

input {
  width: 80%;
  padding: 12px;
  border-radius: 8px;
  border: none;
  background: #313244;
  color: white;
  font-size: 16px;
  text-align: center;
  margin-bottom: 20px;
}

.btn {
  padding: 12px 20px;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
  margin: 5px;
  transition: transform 0.1s;
}

.btn:hover {
  transform: scale(1.05);
}

.btn:first-of-type {
  background: #89b4fa;
  color: #1e1e2e;
}

.btn:last-of-type {
  background: #a6e3a1;
  color: #1e1e2e;
}

p {
  margin-top: 25px;
  background: #313244;
  padding: 15px;
  border-radius: 10px;
  font-size: 18px;
  font-weight: bold;
  color: #fab387;
}
</style>