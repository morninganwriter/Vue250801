<template>
  <div>
    <h3>App组件</h3>
    <select v-model="city" multiple size="4">
      <option value="bj">北京</option>
      <option value="sh">上海</option>
      <option value="gz">广州</option>
      <option value="sz">深圳</option>
    </select>
    <p>{{ city }}</p>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      city: ['bj','sz'],
    };
  },
};
</script>

<style lang="css" scoped></style>
