<template>
  <div id="app">
    <!-- 증가와 감소 버튼 작성 -->
    <p><h3>>Count: {{ count }}</h3></p>
    <button @click="increment">증가</button> 
    <button @click="decrease">감소</button> 
  </div>
</template>

<script>
import { ref } from 'vue';

export default {
  name: 'AppRef',
  setup() {
    const count = ref(0);
    const increment = () => {
      count.value++;// count++아님
    };
    const decrease = () => {
      count.value--;// count++아님
    };
    return {
      count,
      increment,
        decrease,
    };
  },
};


</script>
