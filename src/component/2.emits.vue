<script setup lang="ts">
// 只需要声明事件名，不关心参数
// const emits = defineEmits(["submit", "ok"])

// emits类型声明
const emits = defineEmits<{
  (e: "submit", val: string): void;
  (e: "ok"): void;
}>()

function handler(e: Event) {
  const val = (e.target as HTMLInputElement).value
  emits("submit", val)
}
function okHandler() {
  emits("ok")
}
</script>

<template>
  <div>
    <div>
      子组件1
      <div>
        <input placeholder="输入" @keyup.enter="handler">
        <button @click="okHandler">完成</button>
      </div>
    </div>
  </div>
</template>

<style scoped>

</style>