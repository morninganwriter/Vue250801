<template>
  <div>
    <h3>MyChild组件</h3>
    <p>接收父组件通过props传递的数据msg:{{ msg }}</p>
    <button @click="changeMsg">改变this.props--ESlint\vue报错</button>
  </div>
</template>

<script>
export default {
  name:"MyChild",
  props:['msg'],//msg添加到当前组件实例对象上了this.msg
  methods:{
    changeMsg(){
      this.msg="jarry";//ESlint 不能变异mutation父组件传递的props
    }
  }
}
</script>

<style lang="scss" scoped>

</style>