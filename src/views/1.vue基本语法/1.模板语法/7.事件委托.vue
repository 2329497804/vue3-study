<script setup lang="ts">
function handler(e: Event) {
  const target = e.target as HTMLElement
  if (target.classList.contains("item")){
    console.log(Number(target.dataset["item"]))
  }
}
</script>

<template>
  <div>
    <div>
      事件委托
      <div class="list" @click="handler">
        <div :data-item="item" class="item" v-for="item in 20">{{ item }}</div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.list{
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  grid-column-gap: 20px;
  grid-row-gap: 20px;
  color: white;
  background-color: brown;
  .item{
    background-color: dodgerblue;
    padding: 10px;
    border-radius: 5px;
    cursor: pointer;
  }
}
</style>