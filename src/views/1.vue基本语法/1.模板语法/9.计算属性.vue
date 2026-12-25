<script setup lang="ts">
import { ref } from 'vue'
import { computed } from 'vue'

const list = ref([{done: true}, {done: false}, {done: true}, {done: true}])
const doneCount = computed(() => {
  return list.value.filter((item) => item.done).length
})
const firstName = ref("")
const lastName = ref("")
const fullName = computed({
  get(){
    return firstName.value + lastName.value
  },
  set(value: string) {
    const [n1, n2] = value.split(" ")
    firstName.value = n1 || ""
    lastName.value = n2 || ""
  }
})

</script>

<template>
  <div>
    <div>
      不使用计算属性
      <div>任务完成数量: {{ list.filter((item) => item.done).length }}</div>
    </div>

    <div>
      使用计算属性
      <div>任务完成数量: {{ doneCount }}</div>
    </div>

    <div>
      <p>全名: {{ fullName }}</p>
      <input v-model="fullName" placeholder="请输入全名">
      <p>firstName: {{ firstName }}</p>
      <p>lastName: {{ lastName }}</p>
    </div>
  </div>
</template>

<style scoped>

</style>