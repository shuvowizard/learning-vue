<script>

export default {
    data() {
        return {
            isUserLoggedIn: false,
        }
    },
    methods: {
        signIn() {
            // Logic for signing in
            this.isUserLoggedIn = true;
        },

        signUp() {
            // Logic for signing up
            this.isUserLoggedIn = true;
        },
        logout() {
            // Logic for logging out
            this.isUserLoggedIn = false;
        },
    },

    mounted() {
        console.log("Header Mounted");
    }
}

</script>

<template>
    <header>
        <h1>SHUVO</h1>

        <div v-if="!isUserLoggedIn">
            <button @click="signIn">Sign In</button>
            <button @click="signUp">Sign Up</button>
        </div>
        <div v-else>
            <button @click="profile">Profile</button>
            <button @click="logout">Logout</button>
        </div>
    </header>
</template>

<style scoped>

</style>