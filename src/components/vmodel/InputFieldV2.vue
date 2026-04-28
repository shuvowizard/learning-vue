<script>
export default {
    props: {
        labelValue: String,
        modelValue: String,
        title: String,

    },
    emits: ['update:modelValue']
}

</script>

<template>

    <div>

        <label>{{ labelValue }}</label>
        <input type="text" 
        :value="modelValue" 
        @input="$emit('update:modelValue', $event.target.value)" /> <br>

        <!-- <label>{{ labelValue }}</label>
        <input type="text" 
        :value="title" 
        @input="$emit('update:title', $event.target.value)" /> -->

    </div>


</template>