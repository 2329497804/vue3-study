<script setup lang="ts">
import midModdle from "./4.2_middle.vue"

function emitHandler (data: string) {
  console.log(data)
}
</script>

<template>
  <div>
    父组件
    <mid-moddle name="fdd" @emit="emitHandler"></mid-moddle>
  </div>
</template>

<style scoped>

</style>