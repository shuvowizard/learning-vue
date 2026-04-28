<script>
import ChildRight from './ChildRight.vue';

export default {
    components: {
        ChildRight,
    },
    
    props: {
        msg: String
    }
}
</script>

<template>
    <h3>This is Footer</h3>
    <ChildRight :msg="msg" />
</template>