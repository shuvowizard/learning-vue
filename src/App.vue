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
import DataPassingProps from './components/DataPassingProps.vue';
import TodoApp from './components/TodoApp.vue';
import DynamicSlot from './components/DynamicSlot.vue'
import DynamicInput from './components/DynamicInput.vue';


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
    DataPassingProps,
    TodoApp,
    DynamicSlot,
    DynamicInput
  },

  data() {
    return {
      showForm: false,
      showHeader: false,
      showCounter: false,

      posts: [
        { id: 1, title: 'My journey with Vue', author: { name: 'Jane Doe', company: 'Vue Mastery' }, hasValid: true },
        { id: 2, title: 'Blogging with Vue', author: { name: 'John Doe', company: 'Viridian Dynamics' }, hasValid: false },
        { id: 3, title: 'Why Vue is so fun', author: { name: 'Alice Smith', company: 'Tech Solutions' }, hasValid: true },
        { id: 4, title: 'Vue in Action', author: { name: 'Bob Johnson', company: 'CodeCraft' }, hasValid: false },
        { id: 5, title: 'Mastering Vue', author: { name: 'Charlie Brown', company: 'DevWorks' }, hasValid: true },
      ]
    };
  },

  methods: {
    toggleHeader() {
      this.showHeader = !this.showHeader;
    },

    addPost() {
      const newPost = { id: 6, title: 'New Vue Post', author: { name: 'New Author', company: 'New Company' }, hasValid: true };
      this.posts.push(newPost);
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

  <!-- <Watchers /> -->

  <!-- <div v-for="post in posts" :key="post.id">
    <DataPassingProps 
    :id="post.id" 
    :title="post.title"
    :author="post.author"
    :hasValid="post.hasValid" 
    :posts="posts" />
  </div>
  
  <button @click="addPost">Add Post</button> -->

  <!-- <TodoApp /> -->

  <!-- <DynamicSlot /> -->

  <DynamicInput />


</template>

<style></style>
