<script>
export default {
    props: {
        title: String,
        id: Number,
        author: {
            type: Object,
            required: true
        },
        hasValid: Boolean,
        posts: Object,
    },

    data () {
        return {
            title: this.title.toLowerCase(),
        }
    },

    // Don't manipulate this props data. It's read-only. If you want to manipulate the data, use `computed` property or `data` property.
    created() {
        // this.title = this.title.toUpperCase();  // Don't manipulate the props data directly. It's read-only.
    },

    computed: {
        transform() {
            return this.title.toLowerCase();
        }
    }
}
</script>


<template>

    <h3>ID: {{ id}} || Title: {{ title }} by {{ author.name }} ({{ author.company }}) || Valid: {{  hasValid }}</h3>

    <!-- <p>{{ posts }}</p> -->

</template>