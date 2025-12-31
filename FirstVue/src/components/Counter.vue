<template>
    <h2>Counter App</h2>
    <button @click="increment" :disabled="isBtnDisabled">Increment</button>
    <p :class="setColor">{{ count }}</p>
    <button @click="decrement" >Decrement</button>
</template>

<!-- <script>
    export default{
        data(){
            return{
                count:0,
                countColor: 'normal',
                isBtnDisabled: false,
            }
        },
        methods:{
            increment(){
                this.count++
                if(this.count>5){
                    this.countColor='safe'
                }
                else if(this.count>=0){
                    this.countColor='normal'
                }
                
                this.isBtnDisabled=this.count>10
            },
            decrement(){
                this.count--
                if(this.count<0){
                    this.countColor='danger'
                }
                else if(this.count<=5){
                    this.countColor='normal'
                }
                
                this.isBtnDisabled=this.count>10
                
            },
        }
    }
</script> -->

<script setup>
    import { ref } from 'vue';
    const count = ref(0)
    const setColor = ref('normal')

    const increment =()=>{
        count.value++
        if(count.value>5){
            setColor.value='safe'
        }
        else if(count.value>=0){
            setColor.value='normal'
        }
    }
    const decrement =()=>{
        count.value--
        if(count.value<0){
            setColor.value='danger'
        }else if(count.value<6){
            setColor.value='normal'
        }
    }


</script>

<style scoped>
.normal{
    color: blue;
}
.danger{
    color: red;
}
.safe{
    color: green;
}
</style>