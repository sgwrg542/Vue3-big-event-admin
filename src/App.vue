<script setup>
import { useUserStore } from './stores'
const UserStore = useUserStore()
</script>

<template>
  <div>
    <router-view></router-view>
    <hr />
    <hr />
    <div>我是App.vue</div>
    <button @click="$router.push('/home')">跳转首页</button>

    <el-button type="primary" plain>Primary</el-button>
    <el-button type="success" plain>Success</el-button>
    <hr />
    <div>{{ UserStore.token }}</div>
    <hr />
    <el-button @click="UserStore.setToken('wefwfwfw')" type="primary" plain
      >注册</el-button
    >
    <el-button @click="UserStore.removeToken" type="success" plain
      >登出</el-button
    >
  </div>
</template>

<style scoped></style>
