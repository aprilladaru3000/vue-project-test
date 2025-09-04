<template>
  <div class="app">
    <h1>🎲 Dice Roller 🎲</h1>

    <div class="dice">
      <p v-if="diceValue">You rolled: <strong>{{ diceValue }}</strong></p>
      <p v-else>Click the button to roll the dice!</p>
    </div>

    <button @click="rollDice">Roll Dice</button>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      diceValue: null,
    };
  },
  methods: {
    rollDice() {
      this.diceValue = Math.floor(Math.random() * 6) + 1;
    },
  },
};
</script>

<style>
.app {
  font-family: Arial, sans-serif;
  text-align: center;
  margin-top: 50px;
}
.dice {
  font-size: 24px;
  margin: 20px 0;
}
button {
  padding: 10px 20px;
  background: #42b883;
  color: white;
  font-size: 18px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}
button:hover {
  background: #2c8f6b;
}
</style>
