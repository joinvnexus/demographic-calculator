<template>
  <div id="app">
    <PopulationCalculator />
  </div>
</template>

<script>
import PopulationCalculator from './components/PopulationCalculator.vue';

export default {
  name: 'App',
  components: {
    PopulationCalculator,
  },
};
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  margin-top: 60px;
}
</style>
