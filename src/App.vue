<script>
import HelloWorld from './components/HelloWorld.vue'
import ConditionalRendering from './components/ConditionalRendering.vue'
import Header from './components/Header.vue';
import Form from './components/Form.vue';
import MultiStepForm from './components/MultiStepForm.vue';


export default {
    components: {
        ConditionalRendering,
        Header,
        Form,
        MultiStepForm,
    }
}

</script>


<template>
  <!-- <ConditionalRendering /> -->
  <!-- <Header /> -->
  <!-- <Form /> -->
  <MultiStepForm />
</template>


<style>
</style>
