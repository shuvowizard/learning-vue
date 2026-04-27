<script>
import Button from './Button.vue';

export default {
    
    components: {
        Button,
    },
};

</script>

<template>
  <Button @on-click="() => console.warn('Button clicked!')">
    <template v-slot:icon-left>
      <span>🔍</span>
    </template>
    Search
    <template #rightIcon="slotProps">
      <span>➡️ {{ slotProps.count }} : {{ slotProps.text }}</span>
    </template>
  </Button>
</template>