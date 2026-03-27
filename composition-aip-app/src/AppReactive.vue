<template>
  <div id="app">
    <h2>점수입력</h2>
    국어: <input type="number" v-model.number="score.kor" /><br />
    영어: <input type="number" v-model.number="score.eng" /><br />
    수학: <input type="number" v-model.number="score.math" /><br />
    <h3>총점: {{ total }}</h3>
  </div>
</template>

<script>
import { reactive, computed } from 'vue';

export default {
  name: 'AppRef',
  setup() {
    //reactive로 객체를 감싸면 객체 내부의 모든 속성이 반응형이 된다.
    //객체가 많을때 유리
    const score = reactive({
      kor: 0,
      eng: 0,
      math: 0,
    });

    const total = computed(() => {
      return score.kor + score.eng + score.math;
    });

    return {
      score,
      total,
    };
  },
};
</script>
