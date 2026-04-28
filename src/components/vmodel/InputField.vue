<script>
export default {
    props: {
        labelValue: String,
        inputValue: String
    },
    emits: ['update-input']
}

</script>

<template>

    <label>{{ labelValue }}</label>
    <input type="text" 
    :value="inputValue" 
    @input="$emit('update-input', $event.target.value)" /> <br>


    


</template>