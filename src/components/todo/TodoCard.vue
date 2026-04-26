<script>
export default {
    emits: ['removeTask'],
    props: {
        task: Object,
    }
}
</script>


<template>
    <div class="todo-card">
           <header>
                <h3>{{ task.title }} {{ task.id }}</h3>
                <button @click="$emit('removeTask', task.id)">REMOVE</button>
           </header>
           <p>{{ task.description }}</p>
        </div> 
</template>

<style scoped>
       
    .todo-card {
        background-color: lightgreen;
        padding: 10px;
        border: 2px solid darkcyan;
        border-radius: 10px;
    }

    .todo-card header {
        display: flex;
        align-items: center;
        justify-content: space-between;
    }

    .todo-card header > button {
        background-color: darkred;
        color: white;
        border: none;
        padding: 5px 10px;
        cursor: pointer;
    }
</style>