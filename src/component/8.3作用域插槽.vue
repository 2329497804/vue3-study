<script setup lang="ts">
import {ref} from "vue";

const list = ref([
  {name: "fdd", age: 12},
  {name: "g", age: 22},
  {name: "h", age: 32},
  {name: "i", age: 32},
])
</script>

<template>
<div>
  作用域插槽
  <div class="ul">
    <div class="item" v-for="item in list">
      <slot :data="item">
        <span class="name"> name: {{ item.name }}</span>
        <span> age: {{ item.age }}</span>
      </slot>
    </div>
  </div>
</div>
</template>

<style scoped>
.name{
  color: red;
}
</style>