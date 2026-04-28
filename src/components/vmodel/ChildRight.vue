<script>
import DeepChild from './DeepChild.vue';

export default {
    components: {
        DeepChild,
    },
    
    props: {
        msg: String
    }
}
</script>

<template>
    <h3>This is Right Child</h3>
    <DeepChild :msg="msg" />
</template>