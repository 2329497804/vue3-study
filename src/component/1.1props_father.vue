<script setup lang="ts">
import Props from "./1.props.vue"
import {ref} from "vue";
const name = ref("")
</script>

<template>
  <div>
    父组件
    <div>
      <input placeholder="name" v-model="name">
      <props :name="name"></props>
    </div>
  </div>
</template>