<template>
  <div>
    <h3>App组件</h3>
    <!-- 如果多个复选框绑定的是同一个响应式数据，那么它们就是同一组 -->
    <input type="checkbox" value="yw" v-model="courses" />语文
    <input type="checkbox" value="sx" v-model="courses" />数学
    <input type="checkbox" value="ls" v-model="courses" />历史
    <input type="checkbox" value="yy" v-model="courses" />英语
    <p>{{ courses }}</p>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      courses: [],
    };
  },
};
</script>

<style lang="css" scoped></style>
