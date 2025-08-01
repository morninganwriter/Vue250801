<template>
  <div>
    <h3>App组件</h3>
    <div class="leave-message">
      <textarea v-model="msg" :rows="textareaRows"></textarea>
      <span class="tips">{{ msg.length }}字</span>
    </div>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      msg: "",
      textareaRows: 1, // 初始行数
    };
  },
  watch: {
    msg(newVal) {
      // 根据内容计算行数，每行大约20个字符，可根据实际情况调整
      const lines = Math.ceil(newVal.length / 20) || 1;
      this.textareaRows = Math.max(1, lines);
    },
  },
};
</script>

<style lang="css" scoped>
h3 {
  text-align: center;
}
.leave-message {
  position: relative;
  width: 100%;
  max-width: 400px; /* 限制最大宽度 */
  margin: 20px auto; /* 居中显示 */
}

textarea {
  width: 100%;
  min-height: 40px; /* 最小高度，根据实际字体大小调整 */
  padding: 10px 15px;
  border: 1px solid #e0e0e0; /* 浅灰色边框 */
  border-radius: 8px; /* 圆角 */
  font-size: 16px;
  line-height: 1.5;
  color: #333;
  background-color: #f9f9f9; /* 浅背景色 */
  overflow: hidden; /* 隐藏滚动条 */
  resize: none; /* 禁止用户拖动调整大小 */
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05); /* 轻微阴影 */
  transition: all 0.3s ease-in-out;

  &:focus {
    outline: none;
    border-color: #42b983; /* 聚焦时边框颜色 */
    box-shadow: 0 0 0 3px rgba(66, 185, 131, 0.2); /* 聚焦时光晕效果 */
    background-color: #fff; /* 聚焦时背景变白 */
  }

  &::placeholder {
    color: #aaa;
  }
}

.tips {
  position: absolute;
  bottom: 10px;
  right: 15px;
  font-size: 14px;
  color: #888;
  background-color: rgba(255, 255, 255, 0.7);
  padding: 2px 6px;
  border-radius: 4px;
}
</style>
