<script setup lang="ts">
import midModdle from "./5.2_middle.vue"
import {provide, ref} from "vue";

function emitHandler (data: string) {
  console.log(data)
}

// 父组件（祖先）通过 provide 提供数据，任意后代组件通过 inject 注入使用。
provide("msg", "fffffdd")
// 可提供响应式数据
const refm = ref("")
provide("refmsg", refm)
</script>

<template>
  <div>
    父组件
    <mid-moddle name="fdd" @emit="emitHandler"></mid-moddle>
  </div>
</template>

<style scoped>

</style>