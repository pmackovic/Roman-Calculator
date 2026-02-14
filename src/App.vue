<template>
  <div class="calculator-container">
    <div class="calculator">
      <div class="tabs">
        <button
          :class="{ active: currentTab === 'roman' }"
          @click="switchTab('roman')"
        >
          Rimski
        </button>
        <button
          :class="{ active: currentTab === 'large' }"
          @click="switchTab('large')"
        >
          Veliki Brojevi
        </button>
      </div>

      <div class="display">
        <div class="previous-op">{{ firstOperand }} {{ operator }}</div>
        <div class="current-op">{{ display || "0" }}</div>
      </div>

      <div v-if="currentTab === 'roman'" class="buttons-grid">
        <button @click="clear" class="span-2 btn-clear">C</button>
        <button @click="setOperator('/')" class="btn-op">÷</button>
        <button @click="setOperator('*')" class="btn-op">×</button>

        <button @click="appendNumber('M')">M</button>
        <button @click="appendNumber('D')">D</button>
        <button @click="appendNumber('C')">C</button>
        <button @click="setOperator('-')" class="btn-op">-</button>

        <button @click="appendNumber('L')">L</button>
        <button @click="appendNumber('X')">X</button>
        <button @click="appendNumber('V')">V</button>
        <button @click="setOperator('+')" class="btn-op">+</button>

        <button @click="appendNumber('I')" class="span-3">I</button>
        <button @click="calculate" class="btn-equal">=</button>
      </div>

      <div v-if="currentTab === 'large'" class="buttons-grid">
        <button @click="clear" class="span-2 btn-clear">C</button>
        <button disabled class="btn-disabled">÷</button>
        <button @click="setOperator('*')" class="btn-op">×</button>

        <button @click="appendNumber('7')">7</button>
        <button @click="appendNumber('8')">8</button>
        <button @click="appendNumber('9')">9</button>
        <button @click="setOperator('-')" class="btn-op">-</button>

        <button @click="appendNumber('4')">4</button>
        <button @click="appendNumber('5')">5</button>
        <button @click="appendNumber('6')">6</button>
        <button @click="setOperator('+')" class="btn-op">+</button>

        <button @click="appendNumber('1')">1</button>
        <button @click="appendNumber('2')">2</button>
        <button @click="appendNumber('3')">3</button>
        <button @click="calculate" class="row-span-2 btn-equal">=</button>

        <button @click="appendNumber('0')" class="span-2">0</button>
        <button @click="appendNumber('.')">.</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const currentTab = ref("roman");
const display = ref("");
const firstOperand = ref("");
const operator = ref("");
const waitingForSecond = ref(false);
const loading = ref(false);

const switchTab = (tab) => {
  currentTab.value = tab;
  clear();
};

const appendNumber = (char) => {
  if (waitingForSecond.value) {
    display.value = char;
    waitingForSecond.value = false;
  } else {
    if (char === "." && display.value.includes(".")) return;
    display.value += char;
  }
};

const setOperator = (op) => {
  if (display.value === "") return;
  firstOperand.value = display.value;
  operator.value = op;
  waitingForSecond.value = true;
};

const clear = () => {
  display.value = "";
  firstOperand.value = "";
  operator.value = "";
  waitingForSecond.value = false;
};

const calculate = async () => {
  if (!firstOperand.value || !display.value || !operator.value) return;

  const operand1 = firstOperand.value;
  const operand2 = display.value;

  loading.value = true;

  const endpoint =
    currentTab.value === "roman"
      ? "http://localhost:5143/api/Calculator"
      : "http://localhost:5143/api/LargeNumber";

  try {
    const response = await fetch(endpoint, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        operand1: operand1,
        operand2: operand2,
        operator: operator.value,
      }),
    });

    const data = await response.json();

    if (!response.ok) {
      alert("Greška: " + (data.error || "Nepoznata greška"));
      clear();
    } else {
      display.value = data.result;
      firstOperand.value = "";
      operator.value = "";
      waitingForSecond.value = true;
    }
  } catch (err) {
    alert("Nije uspelo povezivanje sa serverom: " + err.message);
  } finally {
    loading.value = false;
  }
};
</script>

<style scoped>
.calculator-container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  background-color: #222;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

.calculator {
  background-color: #333;
  padding: 20px;
  border-radius: 15px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
  width: 320px;
}

.tabs {
  display: flex;
  margin-bottom: 15px;
  gap: 5px;
}

.tabs button {
  flex: 1;
  padding: 10px;
  font-size: 0.9rem;
  background-color: #444;
  color: #aaa;
  border-radius: 8px;
  transition: all 0.3s;
}

.tabs button.active {
  background-color: #42b883;
  color: white;
  font-weight: bold;
}

.display {
  background-color: #4a4a4a;
  color: white;
  text-align: right;
  padding: 20px;
  border-radius: 10px;
  margin-bottom: 20px;
  height: 80px;
  display: flex;
  flex-direction: column;
  justify-content: space-around;
  overflow: scroll;
}

.previous-op {
  font-size: 0.9rem;
  color: #bbb;
  min-height: 1rem;
}

.current-op {
  font-size: 1.5rem;
  font-weight: bold;
  white-space: nowrap;
}

.buttons-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

button {
  padding: 15px;
  font-size: 1.2rem;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  background-color: #e0e0e0;
  transition: background-color 0.2s;
}

button:hover {
  background-color: #d4d4d4;
}
button:active {
  transform: scale(0.95);
}

.btn-op {
  background-color: #ff9f0a;
  color: white;
  font-weight: bold;
}
.btn-op:hover {
  background-color: #e68e00;
}

.btn-equal {
  background-color: #34c759;
  color: white;
  font-weight: bold;
  grid-column: 4;
  grid-row: span 2;
  height: 100%;
}
.btn-equal:hover {
  background-color: #2da84e;
}

.btn-clear {
  background-color: #ff453a;
  color: white;
  font-weight: bold;
}
.btn-clear:hover {
  background-color: #d63a30;
}

.btn-disabled {
  background-color: #555;
  color: #777;
  cursor: not-allowed;
}

.span-2 {
  grid-column: span 2;
}
.span-3 {
  grid-column: span 3;
}
</style>
