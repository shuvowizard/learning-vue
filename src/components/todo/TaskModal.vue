<script>
export default {

    emits: [ 'closeModal', 'submitTask'],

    data() {
        return {
            taskForm: {
                title: '',
                description: '',
            },
        }
    },

    methods: {
        submitForm() {
            this.$emit('submitTask', this.taskForm);
           
        },
    }

}
</script>

<template>
    <div class="modal-wrapper">
        <div class="modal-bg"></div>
        <div class="modal">
            <header>
                <h3>ADD TODO</h3>
                <button @click="$emit('closeModal')">X</button>
            </header>

            <main>
                <label for="title">Title</label>
                <input type="text" id="title" v-model="taskForm.title" />

                <label for="description">Description</label>
                <textarea id="description" v-model="taskForm.description"></textarea>
            </main>
            
            <footer>
                <button @click="$emit('closeModal')">CANCEL</button>
                <button @click="submitForm">ADD</button>
            </footer>
        </div>
    </div>
</template>

<style scoped>

    /* Modal Styles */
    .modal-wrapper {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1000; 
    }

    .modal-wrapper .modal-bg {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.5);
        cursor: pointer;
    }

    .modal-wrapper .modal {
        background-color: white;
        padding: 20px;
        border-radius: 10px;
        width: 90%;
        max-width: 450px;
        position: relative;
        z-index: 1;
        box-shadow: 0 4px 15px rgba(0,0,0,0.2);
    }

    .modal-wrapper .modal header {
        display: flex;
        align-items: center;
        justify-content: space-between;
        margin-bottom: 15px;
    }

    .modal-wrapper .modal .close-btn {
        background: none;
        border: none;
        font-size: 18px;
        cursor: pointer;
        color: #666;
    }

    .modal-wrapper .modal label {
        display: block;
        margin-bottom: 5px;
        font-weight: bold;
        font-size: 14px;
    }

    .modal-wrapper .modal input,
    .modal-wrapper .modal textarea {
        width: 100%;
        padding: 8px;
        margin-bottom: 15px;    
        border: 1px solid #ccc;
        border-radius: 5px;
        box-sizing: border-box;
    }

    .modal-wrapper .modal footer {
        margin-top: 10px;
        display: flex;
        align-items: center;
        justify-content: flex-end;
        gap: 10px;
    }

    .modal-wrapper .modal footer button {
        padding: 8px 16px;
        cursor: pointer;
        border-radius: 5px;
        border: 1px solid #ccc;
        background: #f5f5f5;
    }

    .modal-wrapper .modal footer .add-btn {
        background-color: royalblue;
        color: white;
        border: none;
    }
</style>
    