<script setup lang="ts">
import bus from '@/utils/bus'
import {ref} from "vue";

bus.on('sender-msg', msg => {
  console.log(msg)
})
</script>

<template>
  <div>
    接收方
  </div>
</template>

<style scoped>

</style>