<script setup lang="ts">
import bro1 from '@/component/7.1_bro1.vue'
import bro2 from '@/component/7.2_bro2.vue'
import {ref} from "vue";

// father receive and send to bro2
const b1Msg = ref("")
function emitHandler(msg: string): void {
  b1Msg.value = msg
}
</script>

<template>
  <div>
    <bro1 @emit="emitHandler"></bro1>
    <bro2 :msg="b1Msg"></bro2>
  </div>
</template>

<style scoped>

</style>