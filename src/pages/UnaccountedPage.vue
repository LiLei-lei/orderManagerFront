<script setup>
import { nextTick, onBeforeUnmount, onMounted, ref, watch } from "vue";
import * as echarts from "echarts";
import { ElMessage } from "element-plus";
import { api, formatMoney } from "../api";

const settlementType = ref(0);
const items = ref([]);
const total = ref(0);
const page = ref(1);
const pageSize = ref(10);
const loading = ref(false);
const summary = ref({ clearTotal: 0, refundTotal: 0 });
const chartElement = ref(null);
let chartInstance;

const headingText = () => settlementType.value === 0
  ? `所有未进账收入为 ${formatMoney(summary.value.clearTotal)}`
  : `所有未进账退款为 ${formatMoney(summary.value.refundTotal)}`;

async function loadReport() {
  loading.value = true;
  try {
    const params = new URLSearchParams({
      settlementType: String(settlementType.value),
      page: String(page.value),
      pageSize: String(pageSize.value)
    });
    const result = await api(`/reports/unaccounted?${params.toString()}`);
    items.value = result.items;
    total.value = result.total;
    summary.value = result.summary;
    await nextTick();
    renderChart();
  } catch (error) {
    ElMessage.error(error.message);
  } finally {
    loading.value = false;
  }
}

function changeType(value) {
  settlementType.value = Number(value);
  page.value = 1;
  loadReport();
}

function changePage(value) {
  page.value = value;
  loadReport();
}

function changePageSize(value) {
  pageSize.value = value;
  page.value = 1;
  loadReport();
}

function renderChart() {
  if (!chartElement.value) return;
  if (!chartInstance) chartInstance = echarts.init(chartElement.value);
  chartInstance.setOption({
    tooltip: {
      trigger: "axis",
      axisPointer: { type: "shadow" },
      valueFormatter: (value) => formatMoney(value)
    },
    grid: { left: 72, right: 28, top: 24, bottom: 36 },
    xAxis: {
      type: "category",
      data: ["未进账收入（清账）", "未进账退款"]
    },
    yAxis: {
      type: "value",
      axisLabel: { formatter: (value) => `¥${value}` }
    },
    series: [{
      name: "金额",
      type: "bar",
      barWidth: 58,
      data: [summary.value.clearTotal, summary.value.refundTotal],
      label: {
        show: true,
        position: "top",
        formatter: (params) => formatMoney(params.value)
      }
    }]
  }, true);
}

function handleResize() {
  chartInstance?.resize();
}

watch([() => summary.value.clearTotal, () => summary.value.refundTotal], async () => {
  await nextTick();
  renderChart();
});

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
          <div class="card-title">未进账收入支出</div>
          <div class="muted-text">筛选已处理但尚未完成的清账或退款订单</div>
        </div>
        <el-radio-group v-model="settlementType" @change="changeType">
          <el-radio-button :label="0">清账 · 未进账收入</el-radio-button>
          <el-radio-button :label="1">退款 · 未进账退款</el-radio-button>
        </el-radio-group>
      </div>
    </el-card>

    <el-card shadow="never" class="summary-card">
      <div class="summary-label">{{ headingText() }}</div>
      <div class="summary-note">
        统计条件：是否处理 = 是、是否完成 = 否，且操作类型与当前筛选一致。
      </div>
    </el-card>

    <el-card shadow="never" class="chart-card">
      <template #header>
        <div class="card-header-row">
          <span class="card-title">未进账金额对比</span>
          <span class="muted-text">清账与退款汇总</span>
        </div>
      </template>
      <div ref="chartElement" class="chart-area chart-area-short"></div>
    </el-card>

    <el-card shadow="never" class="table-card">
      <template #header>
        <div class="card-header-row">
          <span class="card-title">{{ settlementType === 0 ? "未进账收入订单" : "未进账退款订单" }}</span>
          <span class="muted-text">共 {{ total }} 条记录</span>
        </div>
      </template>
      <el-table :data="items" stripe border row-key="id" empty-text="暂无符合条件的订单">
        <el-table-column prop="orderDate" label="日期" width="112" />
        <el-table-column prop="orderInfo" label="订单信息" min-width="150" show-overflow-tooltip />
        <el-table-column prop="phone" label="手机号" width="125" />
        <el-table-column prop="trackingNo" label="运单号" min-width="145" show-overflow-tooltip />
        <el-table-column prop="notes" label="备注" min-width="150" show-overflow-tooltip />
        <el-table-column label="成本价" width="115" align="right">
          <template #default="{ row }">{{ formatMoney(row.costPrice) }}</template>
        </el-table-column>
        <el-table-column label="售价" width="115" align="right">
          <template #default="{ row }">{{ formatMoney(row.salePrice) }}</template>
        </el-table-column>
        <el-table-column prop="productModel" label="商品型号" width="120" />
        <el-table-column label="操作类型" width="100" align="center">
          <template #default="{ row }">
            <el-tag :type="row.settlementType === 0 ? 'success' : 'danger'">
              {{ row.settlementType === 0 ? "清账" : "退款" }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column label="是否处理" width="95" align="center">
          <template #default="{ row }">
            <el-tag type="success">{{ row.isProcessed ? "已处理" : "未处理" }}</el-tag>
          </template>
        </el-table-column>
        <el-table-column label="是否完成" width="95" align="center">
          <template #default="{ row }">
            <el-tag type="warning">{{ row.isCompleted ? "已完成" : "未完成" }}</el-tag>
          </template>
        </el-table-column>
      </el-table>

      <div class="pagination-wrap">
        <el-pagination
          :current-page="page"
          :page-size="pageSize"
          :page-sizes="[10, 20, 50, 100]"
          :total="total"
          background
          layout="total, sizes, prev, pager, next, jumper"
          @current-change="changePage"
          @size-change="changePageSize"
        />
      </div>
    </el-card>
  </div>
</template>
