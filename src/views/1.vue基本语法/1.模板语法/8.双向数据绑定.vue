<script setup lang="ts">
import { reactive, ref } from 'vue';

const msg = ref("默认值")

const data = reactive({
  name: "",
  age: 18,
  gender: true,
  like: []
})
</script>

<template>
  <div>
    双向数据绑定(数据到页面、页面到数据)
    <div>
      <div><input placeholder="请输入内容" v-model="msg"></div>
      <div>输入的内容: {{ msg }}</div>
    </div>

    <div>
      <div><input placeholder="请输入名字" v-model="data.name"></div>
      <div>name: {{ data.name }}</div>
    </div>

    <div>
      <div><input placeholder="输入年龄" type="number" v-model.number="data.age"></div>
      <div>age: {{ data.age }}</div>
    </div>

    <div>
      选择性别
      <input type="radio" v-model="data.gender" :value="true">男
      <input type="radio" v-model="data.gender" :value="false">女
      {{ data.gender }}
    </div>

    <div>
      <div>
        <input id="like1" type="checkbox" v-model="data.like" value="羽毛球">
        <label for="like1">羽毛球</label>
        <input id="like2" type="checkbox" v-model="data.like" value="篮球">
        <label for="like2">篮球</label>
        <input id="like3" type="checkbox" v-model="data.like" value="足球">
        <label for="like3">足球</label>
      </div>
      <div>{{ data.like }}</div>
    </div>
  </div>
</template>

<style scoped>

</style>