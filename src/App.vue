<template>
  <div>
    <Accordion />
    <h3 :style="[newstyle, basestyle]">Testing</h3>
    <Counter />
    <MultiAccordion />
    <FAQAccordion />
 <AnimatedFAQAccordion />
  </div>
</template>

<script>
import Accordion from './components/Accordion.vue'
import Counter from './components/Counter.vue'
import MultiAccordion from './components/MultiAccordion.vue'
import FAQAccordion from './components/FAQAccordion.vue'
import AnimatedFAQAccordion from './components/AnimatedFAQAccordion.vue'


export default {
  components: {
    Accordion,
    Counter,
      MultiAccordion,
       FAQAccordion,
       AnimatedFAQAccordion
  },
  data() {
    return {
      basestyle: { color: 'green', fontSize: '62px' },
      newstyle: { fontSize: '23px' }
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
</style>
