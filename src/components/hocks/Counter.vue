
<script>
    export default {
        
        data() {
            return {
                count: 0,
            }
        },

        beforeCreate() {
            console.log("Before Create")
        },
        created() {
            console.log("Created")
        },
        
        beforeMount() {
            console.log("Before Mount")
        },
        mounted() {
            console.log("Mounted")
    },
        
        beforeUpdate() {
            console.log("Before Update")
        },
        updated() {
            console.log("Updated")
    },
        
        beforeUnmount() {
            console.log("Before Unmount")
        },
        unmounted() {
            console.log("Unmounted")
        }

    }
</script>

<template>
    <h1>Hi I am Counter... {{ count }}</h1>
    <button @click="count++">Counter++</button>
</template>