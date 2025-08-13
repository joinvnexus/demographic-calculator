<template>
    <div class="calculator">
      <h1>Demographic Calculator</h1>
      <div class="input-section">
        <label for="totalPopulation">Total Population (in crores):</label>
        <input
          type="number"
          v-model.number="totalPopulation"
          placeholder="Enter total population"
          min="0"
        />
      </div>
  
      <div class="percentage-section" v-for="(percentage, group) in percentages" :key="group">
        <label :for="group">{{ group }} (%):</label>
        <input
          type="number"
          v-model.number="percentages[group]"
          :placeholder="'Enter percentage for ' + group"
          min="0"
          max="100"
        />
      </div>
  
      <button @click="calculatePopulation">Calculate</button>
  
      <div class="error-message" v-if="errorMessage">
        {{ errorMessage }}
      </div>
  
      <div class="results" v-if="calculated && !errorMessage">
        <h2>Population Breakdown</h2>
        <div v-for="(population, group) in calculatedPopulationNumbers" :key="group">
          <strong>{{ group }}:</strong> {{ population.toFixed(2) }} million ({{ percentages[group] }}%)
        </div>
      </div>
    </div>
  </template>
  
  <script>
  export default {
    data() {
      return {
        totalPopulation: localStorage.getItem('totalPopulation') || 30, // default value in crores
        percentages: JSON.parse(localStorage.getItem('percentages')) || {
          Muslims: 90,
          Hindus: 8,
          Buddhists: 1,
          Christians: 0.5,
          Others: 0.5,
        },
        errorMessage: '',
        calculated: false,
      };
    },
    computed: {
      calculatedPopulationNumbers() {
        const totalPopulationInMillions = this.totalPopulation * 10;
        let populationNumbers = {};
  
        for (const group in this.percentages) {
          populationNumbers[group] =
            (this.percentages[group] / 100) * totalPopulationInMillions;
        }
  
        return populationNumbers;
      },
    },
    methods: {
      calculatePopulation() {
        const totalPercentage = Object.values(this.percentages).reduce(
          (acc, curr) => acc + curr,
          0
        );
  
        if (totalPercentage !== 100) {
          this.errorMessage = 'The total percentage must add up to 100%.';
          this.calculated = false;
        } else {
          this.errorMessage = '';
          this.calculated = true;
          this.saveToLocalStorage();
        }
      },
      saveToLocalStorage() {
        localStorage.setItem('totalPopulation', this.totalPopulation);
        localStorage.setItem('percentages', JSON.stringify(this.percentages));
      },
    },
  };
  </script>
  
  <style>
  @import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap');
  
  body {
    font-family: 'Roboto', sans-serif;
    background-color: #f5f5f5;
    padding: 20px;
    margin: 0;
    color: #333;
  }

  .calculator {
    font-family: 'Roboto', sans-serif;
    max-width: 600px;
    margin: 0 auto;
    text-align: center;
    padding: 20px;
    border: 1px solid #1b1a1a;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
    background-color: #f9f9f9;
  }
  .input-section,
  .percentage-section {
  
    display: flex;
    flex-direction: column;
    align-items: center;
    margin-bottom: 15px;
    text-align: center;
  }
  .results {
    margin-top: 30px;
  }
  input {
    padding: 5px;
    margin-top: 5px;
    width: 60%;
    border-radius: 4px;
    border: 1px solid #ccc;
  }
  h1, h2 {
    color: #333;
  }
  .error-message {
    color: red;
    margin-top: 10px;
  }
  @media (max-width: 600px) {
    .calculator {
      width: 90%;
    }
    input {
      width: 100%;
    }
  }
  </style>
  