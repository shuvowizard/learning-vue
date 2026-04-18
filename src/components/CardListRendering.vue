<script>
export default {
    data() {
        return {
            books: [
                { id: 1, title: "The Great Gatsby", author: "F. Scott Fitzgerald", year: 1925, tags: ["Fiction", "Classic", "Modern"] },
                { id: 2, title: "To Kill a Mockingbird", author: "Harper Lee", year: 1960, tags: ["Fiction", "Classic"] },
                { id: 3, title: "The Catcher in the Rye", author: "George Orwell", year: 1949, tags: ["Thriller"] },
                { id: 4, title: "Pride and Prejudice", author: "Jane Austen", year: 1813, tags: [] },
                { id: 5, title: "The Catcher in the Rye", author: "J.D. Salinger", year: 1951, tags: ["Thriller", "Classic", "Novel"] }
            ],

                
            myObject: {
                title: 'How to do lists in Vue',
                author: 'Jane Doe',
                publishedAt: '2016-04-10'
            }
        }

    }
}
</script>

<template>

    <div class="cardItem">
        <div class="card" v-for="book in books" :key="book.id">
            <h2>Book {{ book.id }}</h2>
            <h3>{{ book.title }}</h3>
            <p>Author: {{ book.author }}</p>
            <p>Year: {{ book.year }}</p>
            <p v-if="book.tags != 0">Tags: <span v-for="(tag, tagIndex) in book.tags"> {{ tag }} {{ tagIndex < book.tags.length - 1 ? ', ' : '' }}</span></p>
        </div>
    </div>

<!-- Object Destructuring -->

<div class="cardItem">
    <div class="card" v-for="{id, title, author, year, tags} in books" :key="id">
        <h2>Book {{ id }}</h2>
        <h3>{{ title }}</h3>
        <p>Author: {{ author }}</p>
        <p>Year: {{ year }}</p>
        <p v-if="tags != 0">Tags: <span v-for="(tag, tagIndex) in tags"> {{ tag }} {{ tagIndex < tags.length - 1 ? ', ' : '' }}</span></p>
    </div>
</div>

</template>


<style scoped>
    .card {
        border: 1px solid black;
        background-color: rgb(111, 78, 36);
        padding: 10px;
        margin: 10px;
        border-radius: 10px;
    }
    .cardItem {
        display: flex;
        flex-wrap: wrap;
        justify-content: space-between;
    }

</style>


