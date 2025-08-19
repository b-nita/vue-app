<template>
  <div class="counter-wrapper">
    <button @click="increment">INCREASE</button>
    <h1>COUNTER BY BT</h1>
    <h2 :class="[{ 'default-heading': isActive }, errorClass]">{{ count }}</h2>
    <button @click="decrement">DECREASE</button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      count: 0,
      isActive: false,
      errorClass: "bg-danger"
    }
  },
  methods: {
    updateClass() {
      if (this.count === 0) this.errorClass = 'default-heading'
      else if (this.count > 0) this.errorClass = 'positive'
      else this.errorClass = 'bg-danger'
    },
    increment() {
      this.count++
      this.updateClass()
    },
    decrement() {
      this.count--
      this.updateClass()
    }
  },
  mounted() {
    this.updateClass()
  }
}
</script>

<style scoped>
.counter-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 30px;
  flex-wrap: wrap;
  margin: 20px 0;
}
button {
  padding: 10px 20px;
  background-color: royalblue;
  color: white;
  font-weight: bold;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}
button:hover {
  background-color: dodgerblue;
}
button:disabled {
  background-color: grey;
  cursor: not-allowed;
}
h2.default-heading {
  color: red;
}
h2.bg-danger {
  background-color: royalblue;
  color: white;
}
h2.positive {
  color: green;
}
</style>
