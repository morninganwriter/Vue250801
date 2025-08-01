<template>
  <div>
    <h3>App组件</h3>
    <p>v-model原理</p>
    <!-- v-model分为两个阶段： -->
    <!-- 1.组件初始化阶段:DOM对象.value=this.msg   M到V绑定 -->
    <!-- 2. 当更新V 触发了input或change事件 this.msg=DOM对象.value
      V到M 用户还是看不到
      M set拦截器拦截到重新render，再次进行绑定 DOM对象.value=this.msg; -->
    <input type="text" v-model="msg" />
    <p>{{ msg }}</p>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      msg: "知识改变命运！",
    };
  },
};
</script>

<style lang="scss" scoped></style>
