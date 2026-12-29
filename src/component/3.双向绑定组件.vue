<script setup lang="ts">
/*interface Props {
  modelValue: string
}*/
interface Props {
  name: string
  age: number
}
const props = defineProps<Props>()
const emits = defineEmits<{
  (e: 'update:name', value: string): void
  (e: 'update:age', value: number): void
}>()

function nameHandler(e: Event) {
  const val = (e.target as HTMLInputElement).value
  emits("update:name", val)
}
function ageHandler(e: Event) {
  const val = (e.target as HTMLInputElement).value
  emits("update:age", Number(val))
}
</script>

<template>
  <div>
    <div><input :value="props.name" placeholder="name" @input="nameHandler"></div>
    <div><input :value="props.age" type="number" placeholder="age" @input="ageHandler"></div>
    <div>输入的内容: {{ props }}</div>
  </div>
</template>

<style scoped>

</style>