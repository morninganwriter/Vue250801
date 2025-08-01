<template>
  <div>
    <h3>App组件</h3>
    <select v-model="city">
      <option value="" selected>请选择就业城市:</option>
      <option v-for="item in options" :key="item.id" :value="item.value">
        {{ item.text }}
      </option>
    </select>
    <p>{{ city }}</p>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      city: "",
      options: [
        { id: 1, value: "bj", text: "北京" },
        { id: 2, value: "sh", text: "上海" },
        { id: 3, value: "gz", text: "广州" },
        { id: 4, value: "sz", text: "深圳" },
      ],
    };
  },
};
</script>

<style lang="css" scoped></style>
