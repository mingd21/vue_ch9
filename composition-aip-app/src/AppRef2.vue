<template>
  <div id="app">
    <h2>점수입력</h2>
    국어: <input type="number" v-model.number="kor" /><br />
    영어: <input type="number" v-model.number="eng" /><br />
    수학: <input type="number" v-model.number="math" /><br />
    <h3>총점: {{ total }}</h3>
  </div>
</template>

<script>
import { ref, computed } from 'vue';

export default {
  name: 'AppRef',
  setup() {
    const kor = ref(0);
    const eng = ref(0);
    const math = ref(0);

    const total = computed(() => {
      return kor.value + eng.value + math.value;
    });
    return {
      kor,
      eng,
      math,
      total,
    };
  },
};
</script>
