<template>
    <h2>{{ books }}</h2>
    <h3>{{ isBookEvenOrOdd() }}</h3>
    <h3>{{ isBookEvenOrOdd() }}</h3>
    <h3>{{ isBookEvenOrOdd() }}</h3>

    <br>

    <h3>{{ isBookEvenOrOddUsingComputed }}</h3>
    <h3>{{ isBookEvenOrOddUsingComputed }}</h3>
    <h3>{{ isBookEvenOrOddUsingComputed }}</h3>


    <button @click="addMoreBooks">Add Book</button>
    <button @click="count++">Counter {{ count }}</button>
</template>

<script setup>
import { computed, reactive, ref } from 'vue';

    const count=ref(0)

    const books=reactive([
        {id: 1, Name: "History"},
        {id: 2, Name: "English"},
        {id: 3, Name: "Bengali"},
        {id: 4, Name: "Science"},
        {id: 5, Name: "Math"},
        {id: 6, Name: "Math"},
    ])

    const isBookEvenOrOdd = ()=> {
        console.log('method called');
        
        return books.length % 2 === 0 ? 'EVEN' : 'ODD'
    }

    const addMoreBooks = () => {
        books.push(
            {
                id:7,
                Name: 'SM'
            },
        )
    }

    const isBookEvenOrOddUsingComputed = computed(()=> {
        console.log('computed called');
        
        return books.length % 2 === 0 ? 'EVEN' : 'ODD'
    })


</script>