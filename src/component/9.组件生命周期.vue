<script setup lang="ts">
import {onBeforeMount, ref} from "vue";
import {onMounted} from "vue";
import {onBeforeUpdate} from "vue";
import {onUpdated} from "vue";
import {onBeforeUnmount} from "vue";
import {onUnmounted} from "vue";

const number = ref(0)
console.log("setup 1")

const timer = setInterval(() => {
  console.log(new Date().toLocaleTimeString())
}, 2000)

// 组件挂载之前
onBeforeMount(() => {
  console.log("onBeforeMount")
  const dom = document.getElementById("dom");
  console.log("onBeforeMount_dom", dom);
})
// 组件挂在之后 DOM可用
onMounted(() => {
  console.log("onMounted")
  const dom = document.getElementById("dom");
  console.log("onMounted_dom", dom);
})
// 组件更新之前
onBeforeUpdate(() => {
  console.log("onBeforeUpdate")
  const num = document.querySelector(".number")?.innerHTML
  console.log("onBeforeUpdate_num", num);
})
// 组件更新之后
onUpdated(() => {
  console.log("onUpdated")
})
// 组件销毁之前
onBeforeUnmount(() => {
  console.log("onBeforeUnmount")
})
// 组件销毁之后
onUnmounted(() => {
  console.log("onUnmounted")
  clearInterval(timer);
})

console.log("setup 2")
</script>

<template>
  <div>
    <div id="dom">我是dom</div>
    <div><button @click="number++">num++</button></div>
    <div class="number">number: {{number}}</div>
  </div>
</template>

<style scoped>

</style>