<template>
  <div>
    <h3>App组件</h3>
    <button @click="msg = 'tom'">改变msg</button>
    <p>{{ msg }}</p>
    <hr />
    <my-child v-bind:msg="msg"></my-child>
  </div>
</template>

<script>
import MyChild from "./components/MyChild.vue";
export default {
  name: "App",
  data() {
    return {
      msg: "hello",
    };
  },
  components: {
    MyChild,
  },
};
</script>

<style lang="css" scoped></style>
