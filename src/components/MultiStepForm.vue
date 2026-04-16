<script>
export default {
    data() {
        return {
            step: 1,
        };
    },
    methods: {
        handleActionButton() {
            if (this.step < 3) {
                this.step++;
            }
        },
        handleBackButton() {
            if (this.step > 1) {
                this.step--;
            }
        },
    }
};
</script>

<template>
    <h1>Multi Step Form</h1>

    <form action="">
        <div v-if="step === 1">
            <label for="name">Name: </label>
            <input type="text" id="name" name="name" />
        </div>

        <div v-else-if="step === 2">
            <label for="email">Email: </label>
            <input type="email" id="email" name="email" />
        </div>

        <div v-else="step === 3">
            <label for="password">Password: </label>
            <input type="password" id="password" name="password" />
        </div>

        <br />
        <button @click="handleBackButton" type="button" v-show="step > 1" >Back</button>
        <button @click="handleActionButton" type="button" >{{ step <= 2 ? 'Next' : 'Submit' }}</button>

    </form>
</template>

<style></style>
