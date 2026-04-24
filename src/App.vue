<script>
import HelloWorld from './components/HelloWorld.vue';
import ConditionalRendering from './components/ConditionalRendering.vue';
import Header from './components/Header.vue';
import Form from './components/Form.vue';
import MultiStepForm from './components/MultiStepForm.vue';
import ApiData from './components/ApiData.vue';
import CardList from './components/CardListRendering.vue';
import EvenRendering from './components/EvenRendering.vue';
import FormHandling from './components/FormHandling.vue';
import Counter from './components/hocks/Counter.vue';
import LifecycleHooks from './components/hocks/LifeCycleHooks.vue';
import Watchers from './components/watchers/Watchers.vue';


export default {
  components: {
    ConditionalRendering,
    Header,
    Form,
    MultiStepForm,
    ApiData,
    CardList,
    EvenRendering,
    FormHandling,
    Counter,
    LifecycleHooks,
    Watchers,
  },

  data() {
    return {
      showForm: false,
      showHeader: false,
      showCounter: false,
    };
  },

  methods: {
    toggleHeader() {
      this.showHeader = !this.showHeader;
    },
  },
};
</script>

<template>
  <!-- <ConditionalRendering /> -->

  <!-- <button @click="toggleHeader">Toggle Header</button> <br />
  <Header v-if="showHeader" />
  <Form v-show="showForm" /> -->

  <!-- <div v-show="showForm">
    <Form />
  </div> -->

  <!-- <MultiStepForm /> <br /> -->
  <!-- <ApiData /> <br> -->

  <!-- <div v-for="number in 3">
    <CardList />
  </div> -->

  <!-- <EvenRendering /> -->
  <!-- <FormHandling /> -->
   
  <!-- <Counter v-if="showCounter" /> -->
  <!-- <button @click="showCounter = !showCounter">TOGGLE</button> -->

  <!-- <LifecycleHooks /> -->

  <Watchers />


</template>

<style></style>
