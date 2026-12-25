<script setup lang="ts">
function Handler(e: Event, name: string) {
  console.log("Handler", name, e);
}
</script>

<template>
  <div>
    <div>
      事件修饰符
      <div>
        prevent阻止默认行为
        <div><a href="https://www.baidu.com" @click.prevent="Handler($event,'prevent')">百度一下，你就知道</a></div>
      </div>
      <div>
        once事件只触发一次
        <div><button @click.once="Handler($event,'once')">只触发一次</button></div>
      </div>
    </div>

    <div>
      事件冒泡
      <div class="A" @click="Handler($event, 'A')">
        A
        <div class="B" @click="Handler($event, 'B')">
          B
          <button @click="Handler($event, 'button')">点我</button>
        </div>
      </div>
    </div>

    <div>
      阻止事件冒泡
      <div class="A" @click="Handler($event, 'A')">
        A
        <div class="B" @click.stop="Handler($event, 'B')">
          B
          <button @click="Handler($event, 'button')">点我</button>
        </div>
      </div>
    </div>

    <div>
      .self
      事件修饰符可以连用 .self .stop顺序有讲究
      <div class="A" @click="Handler($event, 'A')">
        A
        <div class="B" @click.self="Handler($event, 'B')">
          B
          <button @click="Handler($event, 'button')">点我</button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.A{
  background-color: brown;
  padding: 20px 40px;
  margin-top: 20px;
  color: white;
  .B{
    background-color: #222222;
    padding: 20px 40px;
    color: white;
  }
}
</style>