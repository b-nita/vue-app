<template>
  <div class="faq-accordion">
    <div 
      class="accordion-item" 
      v-for="(item, index) in items" 
      :key="index"
    >
      <header @click="toggle(index)">
        <h3>{{ item.title }}</h3>
        <span>{{ activeIndex === index ? "-" : "+" }}</span>
      </header>

      <!-- Transition for smooth slide -->
      <transition name="slide">
        <p class="content" v-if="activeIndex === index">
          {{ item.content }}
        </p>
      </transition>
    </div>
  </div>
</template>

<script>
export default {
  name: "AnimatedFAQAccordion",
  data() {
    return {
      activeIndex: null,
      items: [
        { title: "Question 1", content: "Answer for question 1" },
        { title: "Question 2", content: "Answer for question 2" },
        { title: "Question 3", content: "Answer for question 3" }
      ]
    };
  },
  methods: {
    toggle(index) {
      this.activeIndex = this.activeIndex === index ? null : index;
    }
  }
};
</script>

<style scoped>
.faq-accordion {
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
  cursor: pointer;
}

.accordion-item > header h3 {
  color: white;
  margin: 0;
}

.accordion-item > header span {
  color: white;
  font-size: 20px;
}

.accordion-item .content {
  padding: 10px;
  background-color: #e0f0ff;
}

/* Slide transition */
.slide-enter-active,
.slide-leave-active {
  transition: all 0.3s ease;
}

.slide-enter-from,
.slide-leave-to {
  max-height: 0;
  opacity: 0;
  padding: 0 10px;
}

.slide-enter-to,
.slide-leave-from {
  max-height: 500px;
  opacity: 1;
  padding: 10px;
}
</style>
