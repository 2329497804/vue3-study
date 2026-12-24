<script setup lang="ts">
const age = 5
const gender = false
</script>

<template>
  <div>
    条件渲染
    <div>
      v-if & v-else
      <br>
      <span v-if="gender">男</span>
      <span v-else>女</span>
      <br>
      v-else-if
      <br>
      <span v-if="age >= 30">中年</span>
      <span v-else-if="age <= 20">少年</span>
      <span v-else>青年</span>
    </div>
  </div>
  <div>
    v-show
    <div>
      <span v-show="gender">性别为男</span>
      <span v-show="!gender">性别为女</span>
    </div>
  </div>
</template>

<style scoped>
</style>
