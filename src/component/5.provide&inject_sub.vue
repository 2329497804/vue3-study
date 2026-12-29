<script setup lang="ts">
import {inject} from "vue";

interface Props {
  name: string
}

const props = defineProps<Props>()
const emits = defineEmits<{
  emit: [data: string]
}>()

function emitHandler(val: string): void {
  emits("emit", val)
}

const msg = inject("msg")
const refmsg = inject("refmsg")
</script>

<template>
  <div>
    子组件
    <div>name: {{ props.name }}</div>
    <div><button @click="emitHandler('fdd')">告诉father</button></div>
    <div>inject msg: {{ msg }}</div>
    <div><input v-model="refmsg" placeholder="refmsg"></div>
    <div>inject refmsg: {{ refmsg }}</div>
  </div>
</template>

<style scoped>

</style>