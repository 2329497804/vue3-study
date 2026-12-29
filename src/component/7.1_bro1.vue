<script setup lang="ts">
const emits = defineEmits<{
  emit: [msg: string]
}>()

// bro1 emit to father
function sendMsg(msg: string): void {
  emits('emit', msg)
}
</script>

<template>
  <div>
    bro1
    <div>
      <button @click="sendMsg('msg bro1')">send to bro2</button>
    </div>
  </div>
</template>

<style scoped>

</style>