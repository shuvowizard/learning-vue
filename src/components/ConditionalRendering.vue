<script>
export default {
    data() {
        return {
            awesome: 'ST',
            cat: true,
            vShowState: true,
        };
    },
    methods: {
        toggleIf() {
            this.cat = !this.cat;
        },

        toggle(value) {
            this.awesome = value;
            if (this.awesome == 'Vue') {
                this.vShowState = true;
            } else {
                this.vShowState = false;
            }
        },
    },
};
</script>

<template>
    <h1 v-show="vShowState">Hello V-show!</h1>

    <template v-if="awesome == 'ST'">
        <h1>Title</h1>
        <p>Paragraph 1</p>
        <p>Paragraph 2</p>
    </template>

    <h1 v-if="cat">Cat is awesome!</h1>
    <button @click="toggleIf">Cat</button>

    <h2 v-if="awesome == 'ST'">ST is awesome!</h2>
    <h2 v-else-if="awesome == 'Vue'">Vue is Supper!</h2>
    <h2 v-else="awesome == 'Shuvo'">I am Shuvo!</h2>

    <button @click="toggle('ST')">Toggle to ST</button>
    <button @click="toggle('Vue')">Toggle to Vue</button>
    <button @click="toggle('Shuvo')">Toggle to Shuvo</button>
</template>
