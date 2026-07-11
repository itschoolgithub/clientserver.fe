<template>
  <h1>{{ time }}</h1>
  <h2>{{ temperature }}`</h2>
  <button
    @click="getTemperature"
  >Обновить погоду</button>

  <div>
    <input type="number" v-model="a">
    <input type="number" v-model="b">
    <button
      @click="getSum"
    >Посчитать</button>
    <h3>{{ sum }}</h3>
  </div>
</template>

<script>
  import axios from "axios";

  export default {
    data() {
      return {
        temperature: 30,
        a: null,
        b: null,
        sum: null,
        time: null
      }
    },
    methods: {
      async getTemperature() {
        const response = await axios.get("http://clientserver.be/index.php");
        this.temperature = response.data;
      },
      async getSum() {
        const response = await axios.post("http://clientserver.be/calc.php", {
          a: this.a,
          b: this.b
        });

        this.sum = response.data.sum;
        this.time = response.data.time
      }
    }
  }
</script>

<style scoped></style>
