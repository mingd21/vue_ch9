<template>
  <div>
    <p><h3>자식 숫자: {{ count }}</h3></p>
    <button @click="increase">증가</button>
    <button @click="decrease">감소</button>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const props = defineProps({
  initCount: {
    type: Number,
    default: 5,
  },
});
const count = ref(props.initCount);
const emit = defineEmits(['update-Count']);
const increase = () => {
  count.value++;
  emit('update-Count', count.value);
};
const decrease = () => {
  count.value--;

};
</script>
