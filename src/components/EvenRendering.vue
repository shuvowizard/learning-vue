<script>

    export default {
        data() {
            return {
                count: 0,
                name: '',
            }
        },

        methods: {
            handleClick(event) {
                console.log(event)
                if (this.count % 2 == 0) {
                    this.count = this.count + 3
                } else {
                    this.count++
                }
            },

            myName(name) {
                this.name = name
            },

            say(message, event) {
                console.log(message)
                console.log(event)
            },

            bye(message, event) {
                console.log(message)
                console.log(event)

            },

            // sayHello(message, event) {
            //     event.preventDefault()
            //     console.log(message)
            // },

            sayHello(message) {
                console.log(message)
            },

            onSubmit() {
                console.log("Form Submitted")
            },

            upKey(message) {
                console.log(message)
            },

            handleInput(event) {
                this.name = event.target.value
            },

            handleInputValue(value) {
                this.name = value
            },

            clear() {
                this.name = ''
            }

        }
    }

</script>

<template>

    <!-- Inline Handler -->
    <button v-on:mouseenter="console.log('Mouse Entered')">Mouse Enter</button> 

    <button v-on:dblclick="console.log('Double Clicked')">Double Click</button>

    <button v-on:click="console.log('Clicked')">Click Me</button>

    <button @click="count++">CLICK ME {{ count }}</button>

    <!-- Method Handler -->
    <button @click="handleClick">CLICK ME {{ count }}</button>

    <button @click="myName('Shuvo')">Click my name </button>
    <p>{{ name }}</p>

    <button @click="say('Submitted', $event)">  Submit  </button>

    <button @click="(event) => bye('Submitted', event)">  Submit  </button>

    <form action="">
        <!-- <button @click="sayHello('hello', $event)">SUBMIT</button> -->
        <button @click.prevent="sayHello('hello')">SUBMIT</button>
    </form>

    <form @submit.prevent="onSubmit">
            <button>Submit</button>
    </form>

    <!-- only call `submit` when the `key` is `Enter` -->
    <input @keyup="upKey('up key pressed')" placeholder="up key"/>
    <input @keyup.enter="upKey('enter key pressed')" placeholder="enter key"/>

    <input @input="handleInput($event)" placeholder="input value"/>

    <input @input="(e) => handleInputValue(e.target.value)" placeholder="input value"/>
    
    <input @input="(e) => handleInputValue(e.target.value)" @keyup.ctrl.enter="clear" :value="name" placeholder="input value clear"/>

</template>