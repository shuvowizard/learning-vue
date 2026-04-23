<!-- Lifecycle Example -->
<template>
    <div class="lifecycle-hooks">
        <h2>{{ title }}</h2>
        <div v-if="isVisible">
            <p>{{ message }}</p>
            <button @click="updateMessage">Update Message</button>
        </div>
        <button @click="toggleVisibility">Toggle Visibility</button>
    </div>

</template>


<script>
export default {
    name: 'LifecycleHooks',
    data() {
        console.log("1. data(): Component data initialization.");
        return {
            title: "Lifecycle Hooks Example",
            message: "Initial message!",
            isVisible: true
        };
    },

    beforeCreate() {
        console.log("2. beforeCreate(): Component instance is initialized.");
        //❌ Don't use data/methods here.
        console.log("Data not accessible in beforeCreate: ", this.message); // undefined
        // Used for: Plugin initialization, setting up external libraries.
    },

    created() {
        console.log("3. created(): Reactive data is setup");
        //✅ Can use data and events here.
        console.log("Data is accessible in created: ", this.message); // "Initial message!"
        // Reactive data is initialized.
        // Used for: 
        // - API calls.
        // - Data initialization.
        // - Event listeners setup.
        // - complex computations.
        this.initialAPICall();
    },

    beforeMount() {
        console.log("4. beforeMount(): Template compilation done, component about to be mounted.");
        //❌ Don't use data/methods here.
        console.log("Data not accessible in beforeMount: ", this.message); // undefined
        // Template is compiled but not mounted.
        // Used for: 
        // - Last-minute checks before DOM insertion.
        // - Pre-mounting setup.

    },

    mounted() {
        console.log("5. mounted(): Component is mounted to the DOM.");
        //✅ Can access DOM elements.
        console.log("Data is accessible in mounted: ", this.message); // "Initial message!"
        // Component is fully rendered and in the DOM.
        // Used for: 
        // - DOM manipulations.
        // - Child component references.
        // - Third-party library integration.
        // - API calls that require DOM access.
        // - Initial data fetching that depends on the DOM.
        this.setupThirdPartyLibrary();
    },

    beforeUpdate() {
        console.log("6. beforeUpdate(): Reactive data changed, but DOM update is pending.");
        //❌ Don't use data/methods here.
        console.log("Data not accessible in beforeUpdate: ", this.message); 
        // Data changed, before DOM re-render.
        // Used for: 
        // - Capturing current DOM state.
        // - Pre-update computations.
        const oldMessage = this.$el.textContent;
        console.log("Old DOM content before update: ", oldMessage);
    },

    updated() {
        console.log("7. updated(): Virtual DOM is re-rendered and DOM updated.");
        //✅ Can access updated DOM and data.
        console.log("Data is accessible in updated: ", this.message); // Updated message
        // DOM has been updated with new reactive data.
        // Used for: 
        // - DOM-dependent operations after updates.
        // - Child updates that depend on parent.
        // - Third-party library updates.        
    },

    beforeUnmount() {
        console.log("8. beforeUnmount(): Component is about to be unmounted.");
        //❌ Don't use data/methods here.
        console.log("Data not accessible in beforeUnmount: ", this.message); // undefined
        // Component is about to be removed from the DOM.
        // Used for: 
        // - Cleanup operations.
        // - Removing event listeners.
        // - Stopping timers.
        // - Closing connections.
        this.cleanupThirdPartyLibrary();
    },

    unmounted() {
        console.log("9. unmounted(): Component is unmounted from the DOM.");
        //✅ Can access DOM elements.
        console.log("Data is accessible in unmounted: ", this.message); // "Initial message!"
        // Component is removed from the DOM.
        // Used for: 
        // - Final cleanup operations.
        // - Logging.
        // - Analytics tracking.
    },

    methods: {
        initialAPICall() {
            console.log("Making initial API call...");
        },
        setupThirdPartyLibrary() {
            console.log("Setting up third-party library...")
        },

        cleanupThirdPartyLibrary() {
            console.log("Cleaning up third-party library...");
        },

        updateMessage() {
            this.message = `Message updated at ${new Date().toLocaleTimeString()}`;
        },

        toggleVisibility() {
            this.isVisible = !this.isVisible;
        },
    }
}

</script>