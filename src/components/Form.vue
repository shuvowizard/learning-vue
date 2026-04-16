<script>
export default {
    data() {
        return {
            error: {
                name: null,
                email: null,
                password: null,
            }
        };
    },
    methods: {
        validateForm() {
            // Logic for form validation
            this.error.name = 'Name is required.';
            this.error.email = 'Email is required.';
            this.error.password = 'Password is required.';
        },


    }
};
</script>

<template>
    <h1>Form</h1>
    <form>
        <div>
            <label for="name">Name:</label>
            <input type="text" id="name" name="name" />
            <div v-show="error.name" class="error">{{ error.name }}</div>
        </div>
        <br />
        <div>
            <label for="email">Email:</label>
            <input type="email" id="email" name="email" />
            <div v-show="error.email" class="error">{{ error.email }}</div>
        </div>
        <br />
        <div>
            <label for="password">Password:</label>
            <input type="password" id="password" name="password" />
            <div v-show="error.password" class="error">{{ error.password }}</div>
        </div>
        <br />

        <button @click="validateForm" type="button">Submit</button>
    </form>
</template>

<style></style>
