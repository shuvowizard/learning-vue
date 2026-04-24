<script>
export default {
    data() {
        return {
            count: 0,
            form: {
                email: "",
                title: "",
                slug: "",
                password: "",
            },
            msg: "",
            strength: "",
        }
    },

    methods: {
        increment() {
            this.count++
        },

        decrement() {
            this.count--
        },

        // validateEmail() {
        //     const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
        //     if (!emailRegex.test(this.form.email)) {
        //         this.msg = "Invalid email format";
        //     } else {
        //         this.msg = "Valid email format";
        //     }
        // }
    },

    // `computed` properties are cached based on their dependencies.
    //- Only use for iterate (filter or manipulation) the data and return the value.
    // - Don't use state change, DOM manipulation operation, or other method call.
    
    // computed: {
    //     computedCounter() {
    //         if (this.count % 2 == 0) {
    //             console.log("divisible by 2 - ", this.count)
    //         } 
    //         return this.count;
    //     }
    // },


    // Use for state change, DOM manipulation, or async operation (API call).
    watch: {
        count(newValue, oldValue) {
            // console.log("newValue: ", newValue)
            // console.log("oldValue: ", oldValue)
            if (newValue % 2 == 0) {
                console.log("divisible by 2 - ", newValue)  // can use `this.count`
            }
        },

        'form.email'() {
            const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
            if (!emailRegex.test(this.form.email)) {
                this.msg = "Invalid email format";
            } else {
                this.msg = "Valid email format";
            }
        },

        // Deep Watchers
        // form: {
        //     handler() {
        //         const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
        //         if (!emailRegex.test(this.form.email)) {
        //             this.msg = "Invalid email format";
        //         } else {
        //             this.msg = "Valid email format";
        //         }
        //     },
        //     deep: true
        // },

        'form.title'(newValue) {
            this.form.slug = newValue.toLowerCase().replace(/\s+/g, "-");
        },   

        'form.password'(newValue) {
            const regularExpression = /^(?=.*\d)(?=.*[a-z])(?=.*[A-Z]).{8,}$/;
            if (regularExpression.test(newValue)) {
                this.form.strength = "Strong password";
            } else {
                this.form.strength = "Weak password";
            } 
        },

    }
        
};

</script>


<template>
    <!-- <p>{{ computedCounter }}</p> -->
    <p>{{ count }}</p>
    
    <button @click="increment">INCREMENT</button>
    <button @click="decrement">DECREMENT</button> <br> <br>


    <p> {{ msg }}</p>

    <!-- <input type="text" v-model="form.email" placeholder="Enter email..." @input="validateEmail">  -->
    <input type="text" v-model="form.email" placeholder="Enter email...">

    <p>Slug: {{ form.slug }}</p>
    <input type="text" v-model="form.title" placeholder="Enter title..."> 

    <p>Strength: {{ form.strength }}</p>
    <input type="password" v-model="form.password" placeholder="Enter password...">

</template>