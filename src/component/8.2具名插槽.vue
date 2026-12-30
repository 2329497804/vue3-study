<script setup lang="ts">

</script>

<template>
  <div>
    具名插槽
    <div>
      <slot></slot>
    </div>
    <div class="item head">
      <slot name="head"></slot>
    </div>
    <div class="item body">
      <slot name="body"></slot>
    </div>
    <div class="item footer">
      <slot name="footer"></slot>
    </div>
  </div>
</template>

<style scoped>
.item{
  color: white;
  width: 200px;
  height: 50px;
}
.head{
  background-color: brown;
}
.body{
  background-color: aquamarine;
}
.footer{
  background-color: coral;
}
</style>