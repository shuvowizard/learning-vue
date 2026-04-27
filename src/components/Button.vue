<script>
    export default {
        emits: ['on-click'],

        data() {
            return {
                greetingMessage: 'Hello from Slot!',
            }
        }
    };
</script>

<template>
    <button @click="$emit('on-click')">

        <div class="icon-left" v-if="$slots['icon-left']">
            <slot name="icon-left"></slot>
        </div>

        <slot>Submit</slot>

        <div v-if="$slots.rightIcon">
            <slot name="rightIcon" :text="greetingMessage" count="1"></slot>
        </div>

   </button>
</template>

<style scoped>

</style>