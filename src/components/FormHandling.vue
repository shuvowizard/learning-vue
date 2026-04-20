<script>

export default {
    data() {
        return {
            text: '',
            form: {
                name: '',
                age: '',
                message: '',
                terms: false,
                admins: [],
                gender: '',
                selected: '',
                dynamicRole: '',
                pick: null,
            },
            fetchedSelectTagData: [],
            firstPick: {
                id: 1,
                name: 'First Pick'
            },
            secondPick: {
                id: 2,
                name: 'Second Pick'
            },
        }
    },

    methods: {
        dynamicSelectTagData() {
            // Get data from API
            this.fetchedSelectTagData = [
                { value: 'admin', text: 'Admin' },
                { value: 'editor', text: 'Editor' },
                { value: 'viewer', text: 'Viewer' }
            ];
        }
    },

    // computed: {
    //     computedSelectTagData() {
    //         return this.dynamicSelectTagData();
    //     },
    // },

    mounted() {
        this.dynamicSelectTagData();
    }
    
}
</script>


<template>

    <h1>Form Handling</h1>

    {{ form }} <br>

    <p style="white-space: pre-line;">Multiline message is:{{ form.message }}</p>

    <!-- <input :value="text" @input="event => text = event.target.value"> -->

    <!-- Text -->
    <label for="n">Name: </label>
    <input id="n" v-model.lazy="form.name" type="text"> <br>

    <!-- Number -->
    <label for="age">Age: </label>
    <input id="age" v-model="form.age" type="number"> <br>

    <!-- Textarea -->
    <label for="message">Message: </label>
    <textarea id="message" v-model="form.message"></textarea> <br>

    <!-- Checkbox -->
    <label for="terms">Terms and Conditions: </label>
    <input id="terms" type="checkbox" v-model="form.terms"> <br>

    <!-- Multiple Checkbox -->
    <label>Admins: </label>

    <input type="checkbox" id="jack" value="Jack" v-model="form.admins" />
    <label for="jack">Jack</label>

    <input type="checkbox" id="john" value="John" v-model="form.admins" />
    <label for="john">John</label>

    <input type="checkbox" id="mike" value="Mike" v-model="form.admins" />
    <label for="mike">Mike</label> <br>

    <!-- Radio -->
    <label >Gender: </label>

    <input type="radio" id="male" value="male" v-model="form.gender" @change="fetchedSelectTagData = []" />
    <label for="male">Male</label>

    <input type="radio" id="female" value="female" v-model="form.gender"  />
    <label for="female">Female</label> <br>

    <!-- Select -->
    <label>Chose: </label>
    <select v-model="form.selected">
        <option disabled value="">Please select one...</option>
        <option value="frontend">Front end</option>
        <option value="backend">Back end</option>
        <option value="fullstack">Full Stack</option>
    </select>

    <!-- Select Data from API -->
    <label>  Dynamic Role: </label>
    <select v-model="form.dynamicRole">
        <option disabled value="">Please select one...</option>
        <option v-for="option in fetchedSelectTagData" :value="option.value">
            {{ option.text }}
        </option>
    </select> <br>

    <!-- Radio with v-bind -->
    <label>Radio with v-bind or attribute binding: </label>

    <label for="first">First Pick</label>
    <input type="radio" id="first" v-model="form.pick" :value="firstPick" />

    <label for="second">Second Pick</label>
    <input type="radio" id="second" v-model="form.pick" :value="secondPick" />

</template>

