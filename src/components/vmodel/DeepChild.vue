<script>
export default {
    props: {
        msg: String
    },

    inject: ['injectedMessage']
}

</script>

<template>
    <h3>This is Deep Child</h3>
    {{ msg }}
    <p>{{ injectedMessage }}</p>
</template>