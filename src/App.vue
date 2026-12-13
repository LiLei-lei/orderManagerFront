<script setup>
import { computed, onMounted, ref } from "vue";
import { ElMessage } from "element-plus";
import { api } from "./api";
import AuthView from "./components/AuthView.vue";
import OrdersPage from "./pages/OrdersPage.vue";
import ProfitPage from "./pages/ProfitPage.vue";
import UnaccountedPage from "./pages/UnaccountedPage.vue";

const ready = ref(false);
const user = ref(null);
const startupError = ref("");
const activeMenu = ref("orders");

const pageComponent = computed(() => {
  if (activeMenu.value === "profit") return ProfitPage;
  if (activeMenu.value === "unaccounted") return UnaccountedPage;
  return OrdersPage;
});

async function initialize() {
  try {
    const session = await api("/auth/me");
    user.value = session.user;
  } catch (error) {
    if (error.status !== 401) {
      startupError.value = error.message || "无法连接后端，请检查服务配置。";
    }
    user.value = null;
  } finally {
    ready.value = true;
  }
}

function onAuthenticated(authUser) {
  user.value = authUser;
  startupError.value = "";
}

async function logout() {
  try {
    await api("/auth/logout", { method: "POST" });
    user.value = null;
    activeMenu.value = "orders";
    ElMessage.success("已退出登录");
  } catch (error) {
    ElMessage.error(error.message);
  }
}

onMounted(initialize);
</script>

<template>
  <div v-if="!ready" class="startup-state">正在加载系统...</div>

  <div v-else-if="startupError" class="startup-state">
    <el-result icon="error" title="系统初始化失败" :sub-title="startupError">
      <template #extra>
        <el-button type="primary" @click="initialize">重新连接</el-button>
      </template>
    </el-result>
  </div>

  <AuthView
    v-else-if="!user"
    @authenticated="onAuthenticated"
  />

  <el-container v-else class="app-shell">
    <el-aside width="220px" class="sidebar">
      <div class="brand">
        <div class="brand-mark">单</div>
        <div>
          <div class="brand-title">订单管理系统</div>
          <div class="brand-subtitle">CLOUDFLARE D1</div>
        </div>
      </div>

      <el-menu
        :default-active="activeMenu"
        class="side-menu"
        @select="activeMenu = $event"
      >
        <el-menu-item index="profit">
          <el-icon><TrendCharts /></el-icon>
          <span>利润报表</span>
        </el-menu-item>
        <el-menu-item index="orders">
          <el-icon><Tickets /></el-icon>
          <span>订单管理</span>
        </el-menu-item>
        <el-menu-item index="unaccounted">
          <el-icon><Money /></el-icon>
          <span>未进账收入支出</span>
        </el-menu-item>
      </el-menu>

      <div class="sidebar-foot">订单 · 利润 · 资金统计</div>
    </el-aside>

    <el-container class="main-shell">
      <el-header class="topbar">
        <div class="topbar-title">
          {{ activeMenu === "orders" ? "订单管理" : activeMenu === "profit" ? "利润报表" : "未进账收入支出报表" }}
        </div>
        <div class="topbar-user">
          <el-avatar :size="30"><el-icon><UserFilled /></el-icon></el-avatar>
          <span>{{ user.username }}</span>
          <el-button text type="danger" @click="logout">
            <el-icon><SwitchButton /></el-icon>
            退出
          </el-button>
        </div>
      </el-header>

      <el-main class="page-main">
        <component :is="pageComponent" />
      </el-main>
    </el-container>
  </el-container>
</template>
