<script setup lang="ts">
import {nextTick, ref} from "vue";

const number = ref(0)
const spanRef = ref()

function numberPlus(){
  number.value++
  console.log("spanRef", spanRef.value.innerText) // 数据有延迟
  nextTick(()=>{
    console.log("nextTick", spanRef.value.innerText)
  })
}
</script>

<template>
  <div>
    nextTick
    <div>
      <div><button @click="numberPlus()">num++</button></div>
      <span ref="spanRef">number: {{ number }}</span>
    </div>
  </div>
</template>

<style scoped>

</style>