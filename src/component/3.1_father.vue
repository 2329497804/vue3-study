<script setup lang="ts">
import vmodel from "./3.双向绑定组件.vue"
import { ref } from "vue";
const name = ref("")
const age = ref(0)
// v-model:data 将数据传给子组件，同时接收子组件emits并绑定到值
// v-model:data 子组件emits事件名称必须为update:data 那么就不用再手动@data
</script>

<template>
  <div>
    <vmodel v-model:name="name" v-model:age="age"></vmodel>
  </div>
</template>

<style scoped>

</style>