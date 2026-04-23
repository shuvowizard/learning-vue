<script>

export default {
    // API calls
    created() {
        // perfect for initial data fetching
        axios.get('api/data')
            .then(response => {
                console.log("Data fetched in created hook: ", response.data);
            })
            .catch(error => {
                console.error("Error fetching data in created hook: ", error);
            });
    },

    // DOM Manipulation
    mounted() {
        // Access DOM elements
        const element = this.$refs.myElement;
       // Initialize third-party library
       new ThirdPartyLibrary(element);
    },

    // Cleanup
    beforeUnmount() {
        // Remove event listeners
        window.removeEventListener("resize", this.handleResize);
        // Clear intervals or timeouts
        clearInterval(this.interval);
        // Close connections
        this.websocket.close();
    }

}
</script>

<template>
    <div class="use-case">
        <h2>Use Case Example</h2>
        <p>This is a simple use case component.</p>
    </div>
</template>