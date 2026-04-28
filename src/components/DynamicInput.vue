<script>
import { computed } from 'vue';
import Footer from './vmodel/Footer.vue';
import InputField from './vmodel/InputField.vue';
import InputFieldV2 from './vmodel/InputFieldV2.vue';

export default {

    components: {
        InputField,
        InputFieldV2,
        Footer,
    },

    data() {
        return {
            msg: '',
            msgV2: '',
            message: 'This is a message from Root component',
            injectedMessage: 'This is an injected message from Root component',
        }
    },

    provide() {
        return {
            message: computed(() => this.message), 
            injectedMessage: computed(() => this.injectedMessage), // Using computed to make the injected message reactive
        }
    },

}

</script>

<template>



    {{ msg }}
    <InputField labelValue="Message:" 
    :inputValue="msg"
    @update-input="value => msg = value" /> <br> <br>

    <!-- v-model on component and Fallthrough Attributes -->

    {{ msgV2 }}
    <InputFieldV2 labelValue="Message V2:" v-model="msgV2" class="large" />

     <!-- v-model with Arguments -->

    <!-- {{ msgV2 }}
    <InputFieldV2 labelValue="Title V2:" v-model:title="msgV2" /> -->

    <!-- Provide and Inject -->
     
    <Footer :msg="message" />

    <button @click="injectedMessage = 'Changed Message from computed inject'">Click</button>


</template>