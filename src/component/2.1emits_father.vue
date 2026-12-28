<script setup lang="ts">
import Emits from "./2.emits.vue"

function handler(val: string){
  console.log("子组件内容", val)
}

function ok(){
  console.log("子组件ok")
}
</script>

<template>
  <div>
    父组件
    <div>
      <emits @submit="handler" @ok="ok"></emits>
    </div>
  </div>
</template>

<style scoped>

</style>