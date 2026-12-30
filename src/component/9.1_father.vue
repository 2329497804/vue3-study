<script setup lang="ts">
import smzq from "@/component/9.组件生命周期.vue"
import refDom from "@/component/9.2ref获取dom元素.vue"
import refMsg from "@/component/9.3ref组件.vue"
import nextTick from "@/component/9.4nextTick.vue"
import {onMounted, ref} from "vue";

const visible = ref(false)
const ref1 = ref()

onMounted(() => {
  console.log("father_ref1", ref1)
})

function sendMsg(){
  ref1.value.revMsg("fdd")
}
</script>

<template>
  <div>
    <div>
      <smzq v-if="visible"></smzq>
      <div>
        <button @click="visible = true">组件显示</button>
        <button @click="visible = false">组件销毁</button>
      </div>
    </div>
    <div>
      <ref-dom></ref-dom>
    </div>
    <div>
      <div><button @click="sendMsg">向ref组件传递数据</button></div>
      <ref-msg ref="ref1"></ref-msg>
    </div>
    <div>
      <next-tick></next-tick>
    </div>
  </div>
</template>

<style scoped>

</style>