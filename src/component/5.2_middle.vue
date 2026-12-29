<script setup lang="ts">
import subModdle from "./5.provide&inject_sub.vue"

interface Props {
  name: string
}

const props = defineProps<Props>()
const emits = defineEmits<{
  emit: [data: string]
}>()

function emitHandler(val: string, extra: string): void {
  // 中间组件可以包装
  console.log(extra)
  emits("emit", val)
}
</script>

<template>
  <div>
    中间组件
    <sub-moddle :name="props.name" @emit="emitHandler($event, 'mid')"></sub-moddle>
  </div>
</template>

<style scoped>

</style>