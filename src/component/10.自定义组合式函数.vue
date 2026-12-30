<script setup lang="ts">
import {useCounter} from '@/use_tools/useCounter.ts'

const {
  count, increment, decrement, reset
} = useCounter(10)
</script>

<template>
  <div>
    <div><button @click="increment()">+1</button></div>
    <div><button @click="decrement()">-1</button></div>
    <div><button @click="reset()">reset</button></div>
    <div>number: {{ count }}</div>
  </div>
</template>

<style scoped>

</style>