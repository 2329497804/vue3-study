<script setup lang="ts">
import Slot1 from '@/component/8.1组件插槽.vue'
import Slot2 from '@/component/8.2具名插槽.vue'
import Slot3 from '@/component/8.3作用域插槽.vue'
</script>

<template>
  <Slot1>121</Slot1>

  <Slot2>只替换默认</Slot2>
  <Slot2>
    <template #head>替换head</template>
    <template #body>替换body</template>
    <template #footer>替换footer</template>
    <template #default>替换默认</template>
  </Slot2>

  <slot3></slot3>
  <Slot3>
    <template #default="slotData">
      <b class="name">name: {{slotData.data.name}}</b>
    </template>
  </Slot3>
</template>

<style scoped>
.name{
  color: green;
}
</style>