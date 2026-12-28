<script setup lang="ts">
import {ref, reactive, watch, watchEffect} from "vue";

const msg = ref("");

watch(msg, (newVal, oldVal) => {
  console.log(newVal, oldVal);
})

const name = ref("")
const age = ref(0)
watch([name, age], (newVal, oldVal) => {
  console.log(newVal, oldVal);
})

const data = reactive({
  name: "",
  user: {
    info: ""
  }
})
watch(data, (newVal, oldVal) => {
  console.log(newVal, oldVal);
}, {deep: true, immediate: true})
watch(() => data.user.info, (newVal, oldVal) => {
  console.log("info", newVal, oldVal);
})

const we1 = ref("")
const we2 = ref("")
// watch 拥有返回值
const handler = watchEffect(() => {
  // 隐式监听
  // 无需指定监听目标，自动收集回调中用到的响应式数据作为依赖，代码简洁但可读性较差
  console.log("we1: ", we1.value);
  console.log("we2: ", we2.value);
})
</script>
<template>
  <div>
    监听器
    <div>
      <div>
        监听单个数据
        <input placeholder="输入" v-model="msg">
      </div>
      <div>
        监听多个数据
        <input placeholder="姓名" v-model="name">
        <input placeholder="年龄" v-model="age">
      </div>
      <div>
        监听reactive对象
        <input placeholder="姓名" v-model="data.name">
        <input placeholder="信息" v-model="data.user.info">
      </div>
      <div>
        watchEffect
        <input placeholder="we1" v-model="we1">
        <input placeholder="we2" v-model="we2">
        <div>
          watch handler
          <button @click="handler.pause()">暂停监听</button>
          <button @click="handler.resume()">恢复监听</button>
          <button @click="handler.stop">永久停止监听</button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>

</style>