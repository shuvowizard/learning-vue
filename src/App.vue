<script>
import HelloWorld from './components/HelloWorld.vue';
import ConditionalRendering from './components/ConditionalRendering.vue';
import Header from './components/Header.vue';
import Form from './components/Form.vue';
import MultiStepForm from './components/MultiStepForm.vue';
import ApiData from './components/ApiData.vue';

export default {
  components: {
    ConditionalRendering,
    Header,
    Form,
    MultiStepForm,
    ApiData,
  },

  data() {
    return {
      showForm: false,
      showHeader: false,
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
  <button @click="toggleHeader">Toggle Header</button> <br />
  <Header v-if="showHeader" />
  <Form v-show="showForm" />
  <!-- <div v-show="showForm">
    <Form />
  </div> -->
  <MultiStepForm /> <br />
  <ApiData />
</template>

<style></style>
