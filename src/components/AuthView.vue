<script setup>
import { reactive, ref } from "vue";
import { ElMessage } from "element-plus";
import { api } from "../api";

const emit = defineEmits(["authenticated"]);
const form = reactive({ username: "", password: "" });
const loading = ref(false);

async function submit() {
  if (!form.username.trim() || !form.password) {
    ElMessage.warning("请输入用户名和密码");
    return;
  }

  loading.value = true;
  try {
    const result = await api("/auth/login", {
      method: "POST",
      body: JSON.stringify({
        username: form.username.trim(),
        password: form.password
      })
    });
    ElMessage.success("登录成功");
    emit("authenticated", result.user);
  } catch (error) {
    ElMessage.error(error.message);
  } finally {
    loading.value = false;
  }
}
</script>

<template>
  <div class="auth-page">
    <div class="auth-decoration"></div>
    <el-card class="auth-card" shadow="always">
      <div class="auth-logo">单</div>
      <h1>欢迎登录</h1>
      <p></p>
      <el-form label-position="top" @submit.prevent="submit">
        <el-form-item label="用户名">
          <el-input v-model="form.username" size="large" placeholder="请输入用户名" autocomplete="username"
            @keyup.enter="submit" />
        </el-form-item>
        <el-form-item label="密码">
          <el-input v-model="form.password" size="large" type="password" show-password placeholder="请输入密码"
            autocomplete="current-password" @keyup.enter="submit" />
        </el-form-item>
        <el-button type="primary" size="large" class="auth-submit" :loading="loading" @click="submit">
          登录系统
        </el-button>
      </el-form>
    </el-card>
  </div>
</template>
