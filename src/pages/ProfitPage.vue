<script setup>
import { nextTick, onBeforeUnmount, onMounted, ref } from "vue";
import * as echarts from "echarts";
import { ElMessage } from "element-plus";
import { api, todayString, shiftLocalDate, formatMoney } from "../api";

const today = todayString();
const dateRange = ref([today, today]);
const report = ref({
  monthProfit: 0,
  weekProfit: 0,
  selectedProfit: 0,
  trend: []
});
const loading = ref(false);
const chartElement = ref(null);
let chartInstance;

function mondayOf(dateText) {
  const [year, month, day] = dateText.split("-").map(Number);
  const date = new Date(year, month - 1, day);
  const weekday = date.getDay();
  date.setDate(date.getDate() - ((weekday + 6) % 7));
  const y = date.getFullYear();
  const m = String(date.getMonth() + 1).padStart(2, "0");
  const d = String(date.getDate()).padStart(2, "0");
  return `${y}-${m}-${d}`;
}

async function loadReport() {
  loading.value = true;
  try {
    const selectedStart = dateRange.value?.[0] || todayString();
    const selectedEnd = dateRange.value?.[1] || selectedStart;
    const currentDay = todayString();
    const params = new URLSearchParams({
      today: currentDay,
      monthStart: `${currentDay.slice(0, 7)}-01`,
      monthEnd: currentDay,
      weekStart: mondayOf(currentDay),
      weekEnd: currentDay,
      startDate: selectedStart,
      endDate: selectedEnd,
      trendStart: shiftLocalDate(currentDay, -29),
      trendEnd: currentDay
    });
    report.value = await api(`/reports/profit?${params.toString()}`);
    await nextTick();
    renderChart();
  } catch (error) {
    ElMessage.error(error.message);
  } finally {
    loading.value = false;
  }
}

function renderChart() {
  if (!chartElement.value) return;
  if (!chartInstance) chartInstance = echarts.init(chartElement.value);
  const trend = report.value.trend || [];
  chartInstance.setOption({
    tooltip: {
      trigger: "axis",
      valueFormatter: (value) => formatMoney(value)
    },
    grid: { left: 65, right: 24, top: 28, bottom: 48 },
    xAxis: {
      type: "category",
      boundaryGap: false,
      data: trend.map((item) => item.date),
      axisLabel: { rotate: 35 }
    },
    yAxis: {
      type: "value",
      axisLabel: { formatter: (value) => `¥${value}` }
    },
    series: [{
      name: "每日利润",
      type: "line",
      smooth: true,
      symbolSize: 6,
      areaStyle: { opacity: 0.12 },
      data: trend.map((item) => item.profit)
    }]
  }, true);
}

function handleResize() {
  chartInstance?.resize();
}

onMounted(async () => {
  await loadReport();
  window.addEventListener("resize", handleResize);
});

onBeforeUnmount(() => {
  window.removeEventListener("resize", handleResize);
  chartInstance?.dispose();
  chartInstance = null;
});
</script>

<template>
  <div class="page-stack" v-loading="loading">
    <el-card shadow="never" class="filter-card">
      <div class="toolbar-row">
        <div>
          <div class="card-title">利润统计</div>
          <div class="muted-text">仅统计已处理、已完成且操作类型为清账的订单</div>
        </div>
        <div class="toolbar-actions">
          <span class="filter-label">选中日期范围</span>
          <el-date-picker
            v-model="dateRange"
            type="daterange"
            value-format="YYYY-MM-DD"
            format="YYYY-MM-DD"
            range-separator="至"
            start-placeholder="开始日期"
            end-placeholder="结束日期"
            :clearable="false"
          />
          <el-button type="primary" @click="loadReport">查询利润</el-button>
        </div>
      </div>
    </el-card>

    <div class="metric-grid">
      <el-card shadow="never" class="metric-card">
        <div class="metric-heading"><span class="metric-dot blue"></span>本月利润</div>
        <div class="metric-value">{{ formatMoney(report.monthProfit) }}</div>
        <div class="metric-foot">本月 1 日至今日</div>
      </el-card>
      <el-card shadow="never" class="metric-card">
        <div class="metric-heading"><span class="metric-dot green"></span>本周利润</div>
        <div class="metric-value">{{ formatMoney(report.weekProfit) }}</div>
        <div class="metric-foot">本周一至今日</div>
      </el-card>
      <el-card shadow="never" class="metric-card">
        <div class="metric-heading"><span class="metric-dot orange"></span>选中日期利润</div>
        <div class="metric-value">{{ formatMoney(report.selectedProfit) }}</div>
        <div class="metric-foot">{{ report.selectedRange?.startDate }} 至 {{ report.selectedRange?.endDate }}</div>
      </el-card>
    </div>

    <el-card shadow="never" class="chart-card">
      <template #header>
        <div class="card-header-row">
          <span class="card-title">近 30 天利润趋势</span>
          <span class="muted-text">按订单日期汇总</span>
        </div>
      </template>
      <div ref="chartElement" class="chart-area"></div>
    </el-card>

    <el-alert
      title="利润计算口径"
      description="利润 = 符合条件订单的售价总和 − 成本价总和。订单必须同时满足：是否处理为真、是否完成为真、操作类型为清账。"
      type="info"
      :closable="false"
      show-icon
    />
  </div>
</template>
