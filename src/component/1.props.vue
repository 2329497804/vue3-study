<script setup lang="ts">
// ts声明props
interface Props {
  name: string
  age?: number
  isMail?: boolean
  user?: object
  status?: 'success' | 'error' | 'warning'
}

const props = withDefaults(defineProps<Props>(), {
  age: 18,
  status: "success",
})

/*const props = defineProps({
  name: {
    required: true,
    type: String,
  },
  age: {
    type: Number,
    default: 10,
  },
  isMail: {
    type: Boolean,
  },
  user: {
    type: Object,
    default: () => ({name: "默认用户", age: 10})
  },
  // 自定义校验
  status: {
    type: String,
    validator: (value: string) => {
      return ['success', 'error', 'warning'].includes(value)
    }
  }
})*/

defineExpose({
  getData() {
    return {
      name: props.name,
      age: props.age,
      isMail: props.isMail,
      user: props.user,
      status: props.status,
    };
  },
});
</script>

<template>
  <div>
    子组件
    name: {{ props.name }}
    age: {{ props.age }}
  </div>
</template>

<style scoped>

</style>