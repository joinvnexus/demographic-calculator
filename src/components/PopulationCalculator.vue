<template>
  <div class="calculator-container">
    <div class="calculator">
      <h1 class="calculator-title">Demographic Calculator</h1>
      <p class="calculator-subtitle">Calculate population breakdown by religious groups</p>
      
      <div class="input-section">
        <label for="totalPopulation">Total Population (in crores):</label>
        <div class="input-with-icon">
          <input
            type="number"
            id="totalPopulation"
            v-model.number="totalPopulation"
            placeholder="Enter total population"
            min="0"
            step="0.1"
            @keyup.enter="calculatePopulation"
          />
          <span class="input-icon">👥</span>
        </div>
      </div>
      
      <div class="groups-section">
        <div class="groups-header">
          <h3>Religious Groups</h3>
          <button class="add-group-btn" @click="addNewGroup">
            <span>+</span> Add Group
          </button>
        </div>
        
        <div class="percentage-section" v-for="(percentage, group) in percentages" :key="group">
          <div class="group-controls">
            <input
              type="text"
              v-model="groupNames[group]"
              @change="updateGroupName(group)"
              class="group-name-input"
            />
            <button class="remove-group-btn" @click="removeGroup(group)" v-if="Object.keys(percentages).length > 1">
              ×
            </button>
          </div>
          <div class="percentage-control">
            <input
              type="range"
              v-model.number="percentages[group]"
              min="0"
              max="100"
              step="0.1"
              class="percentage-slider"
              @input="updatePercentage(group)"
            />
            <div class="percentage-input-container">
              <input
                type="number"
                v-model.number="percentages[group]"
                min="0"
                max="100"
                step="0.1"
                class="percentage-input"
                @change="validatePercentage(group)"
              />
              <span class="percentage-symbol">%</span>
            </div>
          </div>
          <div class="percentage-visualization">
            <div class="percentage-bar" :style="{ width: percentages[group] + '%' }"></div>
          </div>
        </div>
        
        <div class="total-percentage">
          <span>Total: {{ totalPercentage.toFixed(1) }}%</span>
          <span class="total-status" :class="{ 'valid': totalValid, 'invalid': !totalValid }">
            {{ totalStatus }}
          </span>
        </div>
      </div>
      
      <div class="action-buttons">
        <button class="calculate-btn" @click="calculatePopulation" :disabled="!totalValid">
          {{ calculated ? 'Recalculate' : 'Calculate' }}
        </button>
        <button class="reset-btn" @click="resetCalculator">Reset</button>
      </div>
      
      <div class="error-message" v-if="errorMessage">
        <span class="error-icon">⚠️</span> {{ errorMessage }}
      </div>
      
      <div class="results" v-if="calculated && totalValid">
        <div class="results-header">
          <h2>Population Breakdown</h2>
          <button class="export-btn" @click="exportResults">Export Results</button>
        </div>
        
        <div class="results-summary">
          <div class="summary-item">
            <span class="summary-label">Total Population:</span>
            <span class="summary-value">{{ (totalPopulation * 10).toFixed(2) }} million</span>
          </div>
        </div>
        
        <div class="results-details">
          <div class="result-item" v-for="(population, group) in calculatedPopulationNumbers" :key="group">
            <div class="result-group">
              <span class="group-color" :style="{ backgroundColor: groupColors[group] }"></span>
              <span class="group-name">{{ group }}</span>
            </div>
            <div class="result-values">
              <span class="population-value">{{ population.toFixed(2) }} million</span>
              <span class="percentage-value">({{ percentages[group] }}%)</span>
            </div>
          </div>
        </div>
        
        <div class="chart-container" v-if="showChart">
          <canvas ref="chartCanvas"></canvas>
        </div>
        <button class="toggle-chart-btn" @click="toggleChart">
          {{ showChart ? 'Hide Chart' : 'Show Chart' }}
        </button>
      </div>
    </div>
    
    <div class="calculator-info">
      <h3>How to use</h3>
      <ul>
        <li>Enter total population in crores (1 crore = 10 million)</li>
        <li>Adjust percentages for each religious group</li>
        <li>Add or remove groups as needed</li>
        <li>Ensure total percentage equals 100%</li>
        <li>Click Calculate to see results</li>
      </ul>
      <div class="data-persistence">
        <label>
          <input type="checkbox" v-model="persistData" /> Remember my data
        </label>
      </div>
    </div>
  </div>
</template>

<script>
import Chart from 'chart.js/auto';

export default {
  data() {
    const defaultGroups = {
      Muslims: 90,
      Hindus: 8,
      Buddhists: 1,
      Christians: 0.5,
      Others: 0.5,
    };
    
    const savedData = localStorage.getItem('demographicCalculatorData');
    const parsedData = savedData ? JSON.parse(savedData) : null;
    
    return {
      totalPopulation: parsedData?.totalPopulation || 30,
      percentages: parsedData?.percentages || { ...defaultGroups },
      groupNames: parsedData?.groupNames || Object.keys(defaultGroups).reduce((acc, group) => {
        acc[group] = group;
        return acc;
      }, {}),
      groupColors: parsedData?.groupColors || this.generateGroupColors(Object.keys(defaultGroups)),
      errorMessage: '',
      calculated: false,
      showChart: false,
      chart: null,
      persistData: true,
    };
  },
  computed: {
    calculatedPopulationNumbers() {
      const totalPopulationInMillions = this.totalPopulation * 10;
      let populationNumbers = {};
      
      for (const group in this.percentages) {
        populationNumbers[group] = (this.percentages[group] / 100) * totalPopulationInMillions;
      }
      
      return populationNumbers;
    },
    totalPercentage() {
      return Object.values(this.percentages).reduce((acc, curr) => acc + curr, 0);
    },
    totalValid() {
      return Math.abs(this.totalPercentage - 100) < 0.1;
    },
    totalStatus() {
      const diff = this.totalPercentage - 100;
      if (Math.abs(diff) < 0.1) return 'Perfect!';
      return diff > 0 ? `${diff.toFixed(1)}% over` : `${Math.abs(diff).toFixed(1)}% under`;
    },
  },
  methods: {
    calculatePopulation() {
      if (!this.totalValid) {
        this.errorMessage = 'The total percentage must add up to 100% (currently ' + 
          this.totalPercentage.toFixed(1) + '%). Please adjust the values.';
        this.calculated = false;
        return;
      }
      
      this.errorMessage = '';
      this.calculated = true;
      
      if (this.persistData) {
        this.saveToLocalStorage();
      }
      
      this.$nextTick(() => {
        if (this.showChart) {
          this.renderChart();
        }
      });
    },
    updatePercentage(group) {
      this.errorMessage = '';
      this.calculated = false;
      
      // Ensure percentage stays within bounds
      if (this.percentages[group] < 0) {
        this.percentages[group] = 0;
      } else if (this.percentages[group] > 100) {
        this.percentages[group] = 100;
      }
    },
    validatePercentage(group) {
      let value = parseFloat(this.percentages[group]);
      if (isNaN(value)) {
        value = 0;
      }
      this.percentages[group] = Math.min(100, Math.max(0, value));
    },
    addNewGroup() {
      const newGroupName = `Group ${Object.keys(this.percentages).length + 1}`;
      const newGroupKey = `group_${Date.now()}`;
      
      this.$set(this.percentages, newGroupKey, 0);
      this.$set(this.groupNames, newGroupKey, newGroupName);
      this.$set(this.groupColors, newGroupKey, this.getRandomColor());
      
      // Auto-focus the new group name input
      this.$nextTick(() => {
        const inputs = document.querySelectorAll('.group-name-input');
        if (inputs.length > 0) {
          inputs[inputs.length - 1].focus();
        }
      });
    },
    removeGroup(group) {
      this.$delete(this.percentages, group);
      this.$delete(this.groupNames, group);
      this.$delete(this.groupColors, group);
      this.calculated = false;
      
      // If we only have one group left, set it to 100%
      if (Object.keys(this.percentages).length === 1) {
        const remainingGroup = Object.keys(this.percentages)[0];
        this.percentages[remainingGroup] = 100;
      }
    },
    updateGroupName(oldKey) {
      const newName = this.groupNames[oldKey];
      if (!newName.trim()) return;
      
      // Check if name already exists
      if (Object.values(this.groupNames).filter(name => name === newName).length > 1) {
        this.errorMessage = 'Group names must be unique';
        this.groupNames[oldKey] = oldKey;
        return;
      }
      
      // If the key is the same as the name (original group), create a new key
      if (oldKey in this.percentages && oldKey === this.groupNames[oldKey]) {
        const newKey = `group_${Date.now()}`;
        
        // Create new entries
        this.$set(this.percentages, newKey, this.percentages[oldKey]);
        this.$set(this.groupNames, newKey, newName);
        this.$set(this.groupColors, newKey, this.groupColors[oldKey]);
        
        // Remove old entries
        this.$delete(this.percentages, oldKey);
        this.$delete(this.groupNames, oldKey);
        this.$delete(this.groupColors, oldKey);
      } else {
        // Just update the name
        this.groupNames[oldKey] = newName;
      }
    },
    resetCalculator() {
      this.totalPopulation = 30;
      this.percentages = {
        Muslims: 90,
        Hindus: 8,
        Buddhists: 1,
        Christians: 0.5,
        Others: 0.5,
      };
      this.groupNames = {
        Muslims: 'Muslims',
        Hindus: 'Hindus',
        Buddhists: 'Buddhists',
        Christians: 'Christians',
        Others: 'Others',
      };
      this.groupColors = this.generateGroupColors(Object.keys(this.percentages));
      this.errorMessage = '';
      this.calculated = false;
      this.showChart = false;
      
      if (this.chart) {
        this.chart.destroy();
        this.chart = null;
      }
      
      localStorage.removeItem('demographicCalculatorData');
    },
    saveToLocalStorage() {
      const data = {
        totalPopulation: this.totalPopulation,
        percentages: this.percentages,
        groupNames: this.groupNames,
        groupColors: this.groupColors,
      };
      localStorage.setItem('demographicCalculatorData', JSON.stringify(data));
    },
    toggleChart() {
      this.showChart = !this.showChart;
      
      if (this.showChart && this.calculated) {
        this.$nextTick(() => {
          this.renderChart();
        });
      } else if (this.chart) {
        this.chart.destroy();
        this.chart = null;
      }
    },
    renderChart() {
      if (this.chart) {
        this.chart.destroy();
      }
      
      const ctx = this.$refs.chartCanvas.getContext('2d');
      
      const groups = Object.keys(this.percentages);
      const data = groups.map(group => this.calculatedPopulationNumbers[group]);
      const backgroundColors = groups.map(group => this.groupColors[group]);
      const labels = groups.map(group => `${this.groupNames[group]} (${this.percentages[group]}%)`);
      
      this.chart = new Chart(ctx, {
        type: 'pie',
        data: {
          labels: labels,
          datasets: [{
            data: data,
            backgroundColor: backgroundColors,
            borderWidth: 1,
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: {
              position: 'right',
            },
            tooltip: {
              callbacks: {
                label: function(context) {
                  const label = context.label || '';
                  const value = context.raw || 0;
                  const percentage = context.dataset.data.reduce((acc, curr) => acc + curr, 0) > 0 ? 
                    (value / context.dataset.data.reduce((acc, curr) => acc + curr, 0) * 100) : 0;
                  return `${label}: ${value.toFixed(2)} million (${percentage.toFixed(1)}%)`;
                }
              }
            }
          }
        }
      });
    },
    generateGroupColors(groups) {
      const colors = {};
      const hueStep = 360 / groups.length;
      
      groups.forEach((group, index) => {
        const hue = (hueStep * index) % 360;
        colors[group] = `hsl(${hue}, 70%, 60%)`;
      });
      
      return colors;
    },
    getRandomColor() {
      const hue = Math.floor(Math.random() * 360);
      return `hsl(${hue}, 70%, 60%)`;
    },
    exportResults() {
      const data = {
        totalPopulation: this.totalPopulation,
        totalPopulationInMillions: (this.totalPopulation * 10).toFixed(2),
        breakdown: Object.keys(this.calculatedPopulationNumbers).map(group => ({
          group: this.groupNames[group],
          percentage: this.percentages[group],
          population: this.calculatedPopulationNumbers[group].toFixed(2),
        })),
        calculatedAt: new Date().toISOString(),
      };
      
      const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `demographic-results-${new Date().toISOString().slice(0, 10)}.json`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
    },
  },
  watch: {
    persistData(newVal) {
      if (newVal) {
        this.saveToLocalStorage();
      } else {
        localStorage.removeItem('demographicCalculatorData');
      }
    },
    percentages: {
      handler() {
        if (this.persistData) {
          this.saveToLocalStorage();
        }
      },
      deep: true,
    },
    totalPopulation() {
      if (this.persistData) {
        this.saveToLocalStorage();
      }
    },
  },
  beforeUnmount() {
    if (this.chart) {
      this.chart.destroy();
    }
  },
};
</script>

<style scoped>
.calculator-container {
  display: flex;
  flex-wrap: wrap;
  gap: 2rem;
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.calculator {
  flex: 1;
  min-width: 300px;
  background-color: white;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  padding: 2rem;
  transition: all 0.3s ease;
}

.calculator-info {
  flex: 0 0 300px;
  background-color: #f8f9fa;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
}

.calculator-title {
  color: #2c3e50;
  margin-bottom: 0.5rem;
  font-size: 1.8rem;
}

.calculator-subtitle {
  color: #7f8c8d;
  margin-bottom: 2rem;
  font-size: 1rem;
}

.input-section {
  margin-bottom: 2rem;
}

.input-section label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 600;
  color: #34495e;
}

.input-with-icon {
  position: relative;
  max-width: 300px;
  margin: 0 auto;
}

.input-with-icon input {
  width: 100%;
  padding: 0.75rem 1rem 0.75rem 2.5rem;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.3s;
}

.input-with-icon input:focus {
  border-color: #3498db;
  outline: none;
  box-shadow: 0 0 0 2px rgba(52, 152, 219, 0.2);
}

.input-icon {
  position: absolute;
  left: 1rem;
  top: 50%;
  transform: translateY(-50%);
  font-size: 1.2rem;
}

.groups-section {
  margin-bottom: 2rem;
}

.groups-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.groups-header h3 {
  margin: 0;
  color: #2c3e50;
}

.add-group-btn {
  background-color: #27ae60;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 0.5rem 1rem;
  font-size: 0.9rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: background-color 0.2s;
}

.add-group-btn:hover {
  background-color: #2ecc71;
}

.add-group-btn span {
  font-size: 1.2rem;
}

.percentage-section {
  margin-bottom: 1.5rem;
  padding: 1rem;
  background-color: #f8f9fa;
  border-radius: 8px;
}

.group-controls {
  display: flex;
  margin-bottom: 0.5rem;
}

.group-name-input {
  flex: 1;
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 0.9rem;
}

.remove-group-btn {
  margin-left: 0.5rem;
  background-color: #e74c3c;
  color: white;
  border: none;
  border-radius: 4px;
  width: 28px;
  height: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: background-color 0.2s;
}

.remove-group-btn:hover {
  background-color: #c0392b;
}

.percentage-control {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 0.5rem;
}

.percentage-slider {
  flex: 1;
  height: 8px;
  -webkit-appearance: none;
  background: #ddd;
  border-radius: 4px;
  outline: none;
}

.percentage-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 18px;
  height: 18px;
  background: #3498db;
  border-radius: 50%;
  cursor: pointer;
  transition: background 0.2s;
}

.percentage-slider::-webkit-slider-thumb:hover {
  background: #2980b9;
}

.percentage-input-container {
  position: relative;
  width: 80px;
}

.percentage-input {
  width: 100%;
  padding: 0.5rem 1.5rem 0.5rem 0.5rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  text-align: right;
}

.percentage-symbol {
  position: absolute;
  right: 0.5rem;
  top: 50%;
  transform: translateY(-50%);
  color: #7f8c8d;
}

.percentage-visualization {
  height: 6px;
  background-color: #ecf0f1;
  border-radius: 3px;
  overflow: hidden;
}

.percentage-bar {
  height: 100%;
  background-color: #3498db;
  transition: width 0.3s;
}

.total-percentage {
  display: flex;
  justify-content: space-between;
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #eee;
  font-weight: 600;
}

.total-status {
  &.valid {
    color: #27ae60;
  }
  &.invalid {
    color: #e74c3c;
  }
}

.action-buttons {
  display: flex;
  gap: 1rem;
  margin-top: 2rem;
  justify-content: center;
}

.calculate-btn, .reset-btn {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.calculate-btn {
  background-color: #3498db;
  color: white;
}

.calculate-btn:hover:not(:disabled) {
  background-color: #2980b9;
}

.calculate-btn:disabled {
  background-color: #bdc3c7;
  cursor: not-allowed;
}

.reset-btn {
  background-color: #f1f1f1;
  color: #7f8c8d;
}

.reset-btn:hover {
  background-color: #e0e0e0;
}

.error-message {
  margin-top: 1.5rem;
  padding: 1rem;
  background-color: #fdecea;
  color: #d32f2f;
  border-radius: 8px;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.error-icon {
  font-size: 1.2rem;
}

.results {
  margin-top: 2rem;
  animation: fadeIn 0.5s ease;
}

.results-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}

.export-btn {
  background-color: #9b59b6;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 0.5rem 1rem;
  font-size: 0.9rem;
  cursor: pointer;
  transition: background-color 0.2s;
}

.export-btn:hover {
  background-color: #8e44ad;
}

.results-summary {
  background-color: #f8f9fa;
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1.5rem;
}

.summary-item {
  display: flex;
  justify-content: space-between;
}

.summary-label {
  font-weight: 600;
}

.results-details {
  margin-bottom: 1.5rem;
}

.result-item {
  display: flex;
  justify-content: space-between;
  padding: 0.75rem 0;
  border-bottom: 1px solid #eee;
}

.result-group {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.group-color {
  width: 12px;
  height: 12px;
  border-radius: 50%;
}

.group-name {
  font-weight: 500;
}

.result-values {
  display: flex;
  gap: 1rem;
}

.population-value {
  font-weight: 600;
  color: #2c3e50;
}

.percentage-value {
  color: #7f8c8d;
}

.chart-container {
  height: 300px;
  margin: 1.5rem 0;
}

.toggle-chart-btn {
  display: block;
  margin: 0 auto;
  background: none;
  border: none;
  color: #3498db;
  cursor: pointer;
  font-size: 0.9rem;
  text-decoration: underline;
}

.data-persistence {
  margin-top: 1.5rem;
  padding-top: 1.5rem;
  border-top: 1px solid #eee;
}

.data-persistence label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (max-width: 768px) {
  .calculator-container {
    flex-direction: column;
  }
  
  .calculator, .calculator-info {
    width: 100%;
  }
  
  .percentage-control {
    flex-direction: column;
    align-items: stretch;
    gap: 0.5rem;
  }
  
  .chart-container {
    height: 250px;
  }
}

@media (max-width: 480px) {
  .calculator {
    padding: 1.5rem;
  }
  
  .action-buttons {
    flex-direction: column;
  }
  
  .calculate-btn, .reset-btn {
    width: 100%;
  }
}
</style>