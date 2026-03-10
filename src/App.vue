<template>
  <h1>{{ message }}</h1>
  <div class="card">
    <h2 ref="title">This is the App component.</h2>
    <h2>Number: {{ number }}</h2>
    <button @click="number++">Increment number by one</button>
    <button @click="isShow = !isShow">Toggle component1</button>
    <Component1 v-if="isShow"></Component1>
  </div>
</template>

<script setup>
import {
  ref,
  onBeforeMount,
  onMounted,
  onBeforeUpdate,
  onUpdated,
  onBeforeUnmount,
  onUnmounted,
  watch
} from 'vue'

import Component1 from './Component1.vue'

let message = ref('Hello, Lifecycle Hooks!')

let number = ref(1)
let title = ref(null)

let isShow = ref(true)

console.log('App component is setup.') //executed in the setup method

//this method takes a callback function as an argument
//idea is simple
//Before mount: the component has not been mounted to the DOM tree 
//Cannot access the HTML elements defined in the template of a component
onBeforeMount(() => {
  console.log('App component is before mount.')
  console.log(number.value) //accessing 2 ref data defined above
  console.log(title.value) 
})
//Mounted state: The component instance is mounted to the DOM
//HTML elements are accessible within the unmounted hook function 
onMounted(() => {
  console.log('App component is mounted.')
  console.log(title.value) 
})
onBeforeUpdate(() => {
  console.log('App component is before update.')
})
onUpdated(() => {
  console.log('App component is updated.')
})
onBeforeUnmount(() => {
  console.log('App component is before unmount.')
})
onUnmounted(() => {
  console.log('App component is unmounted.')
})
watch(number, () => {
  console.log('number changes!')
})
</script>

<style scoped>
.card {
  background-color: purple;
  color: white;
  padding: 20px 10px;
  margin-bottom: 10px;
}
</style> 