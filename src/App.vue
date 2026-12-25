<script setup lang="ts">
const array = [
  "tom", "jerry", "fdd"
]
const obj = {
  name: "fdd",
  age: 22,
  addr: "四川"
}
</script>

<template>
  <div>
    列表渲染
    <br>
    item in array
    <br>
    <ul>
      <li v-for="item in array">{{ item }}</li>
    </ul>
    <br>
    (item,index) in array
    <br>
    <ur>
      <li v-for="(item,index) in array">{{ index }}.{{ item }}</li>
    </ur>
    <br>
    (value,key) in obj
    <br>
    <ul>
      <li v-for="(value,key) in obj">{{ key }}: {{ value }}</li>
    </ul>
    <br>
    (value,key,index) in obj
    <br>
    <ul>
      <li v-for="(value,key,index) in obj">{{index}}.{{key}}: {{value}}</li>
    </ul>
  </div>
</template>

<style scoped>
</style>
