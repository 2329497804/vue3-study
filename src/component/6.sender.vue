<script setup lang="ts">
import bus from '@/utils/bus'
import {ref} from "vue";

const msg = ref("")

function sendMsg(msg: string): void {
  bus.emit("sender-msg", msg)
}
</script>

<template>
  <div>
    发送方
    <div><input v-model="msg" placeholder="发送方"></div>
    <div><button @click="sendMsg(msg)">发送</button></div>
  </div>
</template>

<style scoped>

</style>