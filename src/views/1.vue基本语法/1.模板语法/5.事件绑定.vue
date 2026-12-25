<script setup lang="ts">
function clickFunction(e: Event) {
  console.log("clickFunction", e)
}

function clickFunction2(e: Event, name: string) {
  console.log("clickFunction2", name)
}

function Handler(msg: string) {
  console.log(msg)
}
</script>

<template>
  <div>
    事件绑定
    <div>
      点击事件
      <div><button v-on:click="clickFunction">点我</button></div>
      <div><button @click="clickFunction2($event, 'fdd')">点我</button></div>
    </div>
    <div>
      双击事件
      <div><button @dblclick="Handler('双击')">双击</button></div>
    </div>
    <div>
      右键
      <div><button @click.right="Handler('右键')">右键</button></div>
    </div>
    <div>
      中键
      <div><button @click.middle="Handler('中键')">中键</button></div>
    </div>

    <div>
      enter键
      <div><input @keydown.enter="Handler('enter')" placeholder="enter"></div>
    </div>
    <div>
      input输入
      <div><input @input="Handler('input输入')" placeholder="input输入"></div>
    </div>
    <div>
      input触发焦点
      <div><input @focus="Handler('input触发焦点')" placeholder="input触发焦点"></div>
    </div>
    <div>
      input失去焦点
      <div><input @blur="Handler('input失去焦点')" placeholder="input失去焦点"></div>
    </div>
  </div>
</template>