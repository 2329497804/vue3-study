<script setup lang="ts">
const name = "fdd"
const age = 12
const gender = true
const list = [1, 2, 3]
const obj = {name: name}

const className = "active"
const classObj = {
  menu: true,
  active: true,
}
const styleObj = {
  fontSize: "20px",
  color: "blue"
}
</script>

<template>
  <div>
    插值表达式
    <div>
      <div>name: {{ name }}</div>
      <div>age: {{ age }}</div>
      <div>gender: {{ gender ? "男" : "女" }}</div>
      <div>list: {{ list }}</div>
      <div>obj: {{ obj }}</div>
      <div>obj.name: {{ obj.name }}</div>
    </div>
  </div>
  <div>
    动态绑定
    <div>
      <div v-bind:name="name">name</div>
      <div v-bind:class="className">class</div>
      <div :class="className">class</div>
      <div :class="classObj">class obj</div>
      <div :style="styleObj">style</div>
    </div>
  </div>
</template>

<style scoped>
  .active{
    color:red;
  }
</style>
