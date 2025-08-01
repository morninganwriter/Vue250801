<template>
  <div>
    <h3>App组件</h3>
    <input type="radio" value="0" v-model="sex" />男
    <input type="radio" value="1" v-model="sex" />女
    <p>{{ sex }}</p>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      sex: "0",
    };
  },
};
</script>

<style lang="css" scoped></style>
