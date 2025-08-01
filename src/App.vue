<template>
  <div>
    <h3>App组件</h3>
    <!-- v-model
       初始化阶段:  DOM对象.checked=this.flag -->
    <!-- 更新阶段：change改变 this.flag=DOM对象.checked -->

    <input type="checkbox" v-model="flag" />汽车
    <p>{{ flag }}</p>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      flag: false,
    };
  },
};
</script>

<style lang="css" scoped></style>
