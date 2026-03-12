<template>
  <!-- <ButtonCounter></ButtonCounter>
  <ButtonCounter></ButtonCounter>

  <button-counter></button-counter> -->

  <!-- <hr /> -->
   
<!-- The App component is the root component.
In this case, the outermost component.
Nests two instances of component A. the child component in green -->
  <div style="background-color: orange; padding: 5px">
    This is the root component.
    <ComponentA></ComponentA> 
    <ComponentA></ComponentA>
  </div>
</template>

<script setup>
import ButtonCounter from './ButtonCounter.vue'
import ComponentA from './ComponentA.vue'
</script>

<style scoped></style>