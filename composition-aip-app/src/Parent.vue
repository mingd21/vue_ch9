<template>
  <div>
    <p><h3>숫자: {{ count }}</h3></p>
    <br/>
    <hr>
    <Child :initCount="count"
    @update-count="updateount"/>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import Child from './Child.vue';

const count = ref(5);
const updateount = (newCount) => {
  count.value = newCount;
};
</script>

