<script>
export default {
    data() {
        return {
            isLoading: true,
            userData: null,
            error: null
        }
    },

    methods: {
        fetchData() {
            setTimeout(() => {
                // this.userData = {
                //     name: 'Shuvo',
                //     age: 22,
                //     job: 'Web Developer'
                // },
                this.error = "Failed to fetch data"
                this.isLoading = false
            }, 3000)
        },
    },


    mounted() {
        this.fetchData()
    }
}
</script>

<template>

    <div v-if="isLoading"> 
        Data is Loading... 
    </div>

    <div v-else-if="userData">
        {{ userData }}
    </div>

    <div v-else-if="error">
        {{ error }}
    </div>

</template>