<script setup lang="ts">
import {onMounted, ref} from "vue";

const domRef = ref()
const domListRef = ref([])
const sRef = ref([])

onMounted(() => {
  console.log(document.getElementById("dom"))
  console.log(domRef.value)
  console.log(domListRef.value)
  console.log(sRef.value)
})
</script>

<template>
  <div>
    ref获取dom元素
    <div>
      ref获取单个dom元素
      <div ref="domRef" id="dom">我是dom</div>
    </div>
    <div>
      ref获取多个dom元素
      <div v-for="item in 3" ref="domListRef">{{ item }}</div>
      <div>
        手动使用同名ref 只能获取最后的dom元素
        <div ref="sRef">1</div>
        <div ref="sRef">2</div>
        <div ref="sRef">3</div>
      </div>
    </div>
  </div>
</template>

<style scoped>

</style>