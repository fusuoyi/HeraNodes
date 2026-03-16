<template>
  <div class="app-container">
    <el-config-provider>
      <router-view></router-view>
    </el-config-provider>
  </div>
</template>

<script setup lang="ts">
// Main layout container
</script>

<style>
body {
  margin: 0;
  padding: 0;
  background-color: #f0f2f5;
  font-family: 'Helvetica Neue', Helvetica, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', '微软雅黑', Arial, sans-serif;
}
.app-container {
  max-width: 1440px;
  width: 95%;
  margin: 20px auto;
  padding: 20px;
}
</style>
