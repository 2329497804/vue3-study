<script setup lang="ts">
// bro2 receive msg from father which is sent by bro1
interface Props {
  msg: string
}
const props = defineProps<Props>()
</script>

<template>
  <div>
    bro2
    <div>msg from bro1: {{ props.msg }}</div>
  </div>
</template>

<style scoped>

</style>