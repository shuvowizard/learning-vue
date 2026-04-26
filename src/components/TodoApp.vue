<script>
import TaskModal from './todo/TaskModal.vue';
import TodoCard from './todo/TodoCard.vue';

export default {
    components: {
        TaskModal,
        TodoCard,
    },

    data() {
        return {
            todo: [
                {
                    id: 1,
                    title: 'Title of the task',
                    description: 'lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit.'
                },
                {
                    id: 2,
                    title: 'Title of the task',
                    description: 'lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit.'
                },
                {
                    id: 3,
                    title: 'Title of the task',
                    description: 'lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit.'
                },
                {
                    id: 4,
                    title: 'Title of the task',
                    description: 'lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit. lorem ipsum dolor sit.'
                }
            ],

            showModal: false,
        }
    },

    methods: {
        addTask(task) {
            const newTask = {
                id: this.todo.length + 1,
                title: task.title,
                description: task.description,
            };

            this.todo.push(newTask);
            this.showModal = false;
        },

        taskRemoved(taskId) {
            this.todo = this.todo.filter((task) => task.id !== taskId);
        },
    }

}

</script>  

<template>

    <nav class="navbar">
        <h3>TODO LIST</h3>
        <button @click="this.showModal = true;">ADD</button>
    </nav>

    <main class="todo-card-wrapper">
         <TodoCard v-for="task in todo" 
         :key="task.id" 
         :task="task"
         @removeTask="(taskId) => taskRemoved(taskId)"/>
    </main>

    <TaskModal v-if="showModal"
    @closeModal="showModal = false"
    @submitTask="(task) => addTask(task)"
    />
    
</template>


<style scoped>

.navbar {
    background-color: royalblue;
    color: white;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 10px 20px;
    border-radius: 10px;
}

.navbar button {
    padding: 10px 20px;
    font-size: 18px;
}

.todo-card-wrapper {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 20px;
    margin-top: 20px;
}


</style>