<script setup lang="ts">
const msg = "Hello Fdd"
const html = `<span style="color: blue">你好</span>`
</script>

<template>
  <div>
    v-text & v-html
    <div>{{ msg }}</div>
    <div>{{ msg + "xxx" }}</div>
    v-text 不会解析html
    <div v-text="msg"></div>
    <div v-text="'xxx' + msg"></div>
    <div v-text="`|${msg}|`"></div>
    <div v-text="html"></div>
    <div v-text="`html`"></div>
    <div v-text="`<span style='color: blue'>你好</span>`"></div>
    v-html
    <div v-html="html"></div>
  </div>
</template>

<style scoped>
</style>
