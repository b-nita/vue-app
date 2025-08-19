<template>
  <div class="multi-accordion">
    <div 
      class="accordion-item" 
      v-for="(item, index) in items" 
      :key="index"
    >
      <header>
        <h3>{{ item.title }}</h3>
        <button @click="toggle(index)">{{ item.isVisible ? "-" : "+" }}</button>
      </header>
      <p class="content" :class="{ 'show-content': item.isVisible }">
        {{ item.content }}
      </p>
    </div>
  </div>
</template>

<script>
export default {
  name: "MultiAccordion",
  data() {
    return {
      items: [
        { title: "Section 1", content: "Content for section 1", isVisible: false },
        { title: "Section 2", content: "Content for section 2", isVisible: false },
        { title: "Section 3", content: "Content for section 3", isVisible: false },
      ]
    };
  },
  methods: {
    toggle(index) {
      this.items[index].isVisible = !this.items[index].isVisible;
    }
  }
};
</script>

<style scoped>
.multi-accordion {
  max-width: 600px;
  margin: 40px auto;
}
.accordion-item {
  border: 2px solid royalblue;
  border-radius: 8px;
  background-color: skyblue;
  margin-bottom: 15px;
  overflow: hidden;
}
.accordion-item > header {
  background-color: darkblue;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px;
}
.accordion-item > header h3 {
  color: white;
  margin: 0;
}
.accordion-item > header button {
  color: white;
  background-color: royalblue;
  font-size: 20px;
  border: 2px solid white;
  border-radius: 5px;
  width: 60px;
  cursor: pointer;
}
.accordion-item .content {
  display: none;
  padding: 10px;
}
.accordion-item .show-content {
  display: block;
}
</style>
