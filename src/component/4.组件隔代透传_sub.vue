<script setup lang="ts">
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
</script>

<template>
  <div>
    子组件
    <div>name: {{ props.name }}</div>
    <div><button @click="emitHandler('fdd')">告诉father</button></div>
  </div>
</template>

<style scoped>

</style>