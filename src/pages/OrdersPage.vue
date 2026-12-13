<script setup>
import { onMounted, reactive, ref } from "vue";
import { ElMessage, ElMessageBox } from "element-plus";
import { api, todayString, formatMoney } from "../api";

const loading = ref(false);
const saving = ref(false);
const dialogVisible = ref(false);
const editing = ref(false);
const formRef = ref();
const items = ref([]);
const total = ref(0);
const page = ref(1);
const pageSize = ref(10);

const filters = reactive({
  dateRange: [],
  trackingNo: "",
  phone: "",
  processed: "",
  completed: "",
  settlementType: ""
});

function emptyOrder() {
  return {
    id: null,
    orderDate: todayString(),
    orderInfo: "",
    phone: "",
    trackingNo: "",
    notes: "",
    costPrice: 0,
    salePrice: 0,
    productModel: "",
    settlementType: 0,
    isProcessed: false,
    isCompleted: false
  };
}

const form = reactive(emptyOrder());
const rules = {
  orderDate: [{ required: true, message: "请选择订单日期", trigger: "change" }],
  costPrice: [{ required: true, message: "请输入成本价", trigger: "blur" }],
  salePrice: [{ required: true, message: "请输入售价", trigger: "blur" }]
};

async function loadOrders() {
  loading.value = true;
  try {
    const params = new URLSearchParams({ page: String(page.value), pageSize: String(pageSize.value) });
    if (filters.dateRange?.length === 2) {
      params.set("startDate", filters.dateRange[0]);
      params.set("endDate", filters.dateRange[1]);
    }
    if (filters.trackingNo.trim()) params.set("trackingNo", filters.trackingNo.trim());
    if (filters.phone.trim()) params.set("phone", filters.phone.trim());
    if (filters.processed !== "") params.set("processed", filters.processed);
    if (filters.completed !== "") params.set("completed", filters.completed);
    if (filters.settlementType !== "") params.set("settlementType", filters.settlementType);

    const result = await api(`/orders?${params.toString()}`);
    items.value = result.items;
    total.value = result.total;
  } catch (error) {
    ElMessage.error(error.message);
  } finally {
    loading.value = false;
  }
}

function search() {
  page.value = 1;
  loadOrders();
}

function resetFilters() {
  filters.dateRange = [];
  filters.trackingNo = "";
  filters.phone = "";
  filters.processed = "";
  filters.completed = "";
  filters.settlementType = "";
  search();
}

function openCreate() {
  Object.assign(form, emptyOrder());
  editing.value = false;
  dialogVisible.value = true;
}

function openEdit(row) {
  Object.assign(form, { ...row });
  editing.value = true;
  dialogVisible.value = true;
}

async function saveOrder() {
  try {
    await formRef.value.validate();
  } catch {
    return;
  }
  saving.value = true;
  try {
    const { id, ...payload } = form;
    await api(editing.value ? `/orders/${id}` : "/orders", {
      method: editing.value ? "PUT" : "POST",
      body: JSON.stringify(payload)
    });
    ElMessage.success(editing.value ? "订单已更新" : "订单已创建");
    dialogVisible.value = false;
    await loadOrders();
  } catch (error) {
    ElMessage.error(error.message);
  } finally {
    saving.value = false;
  }
}

async function deleteOrder(row) {
  try {
    await ElMessageBox.confirm(
      `确定删除运单号为“${row.trackingNo || "未填写"}”的订单吗？删除后无法恢复。`,
      "删除订单",
      { type: "warning", confirmButtonText: "删除", cancelButtonText: "取消" }
    );
    await api(`/orders/${row.id}`, { method: "DELETE" });
    ElMessage.success("订单已删除");
    if (items.value.length === 1 && page.value > 1) page.value -= 1;
    await loadOrders();
  } catch (error) {
    if (error !== "cancel" && error !== "close") ElMessage.error(error.message || "操作已取消");
  }
}

function changePage(value) {
  page.value = value;
  loadOrders();
}

function changePageSize(value) {
  pageSize.value = value;
  page.value = 1;
  loadOrders();
}

onMounted(loadOrders);
</script>

<template>
  <div class="page-stack">
    <el-card shadow="never" class="filter-card">
      <el-form inline class="filter-form" @submit.prevent="search">
        <el-form-item label="日期">
          <el-date-picker
            v-model="filters.dateRange"
            type="daterange"
            value-format="YYYY-MM-DD"
            format="YYYY-MM-DD"
            range-separator="至"
            start-placeholder="开始日期"
            end-placeholder="结束日期"
            clearable
          />
        </el-form-item>
        <el-form-item label="运单号">
          <el-input v-model="filters.trackingNo" placeholder="搜索运单号" clearable />
        </el-form-item>
        <el-form-item label="手机号">
          <el-input v-model="filters.phone" placeholder="搜索手机号" clearable />
        </el-form-item>
        <el-form-item label="处理状态">
          <el-select v-model="filters.processed" placeholder="全部" clearable>
            <el-option label="已处理" value="1" />
            <el-option label="未处理" value="0" />
          </el-select>
        </el-form-item>
        <el-form-item label="完成状态">
          <el-select v-model="filters.completed" placeholder="全部" clearable>
            <el-option label="已完成" value="1" />
            <el-option label="未完成" value="0" />
          </el-select>
        </el-form-item>
        <el-form-item label="订单类型">
          <el-select v-model="filters.settlementType" placeholder="全部" clearable>
            <el-option label="清账" value="0" />
            <el-option label="退款" value="1" />
          </el-select>
        </el-form-item>
        <el-form-item>
          <el-button type="primary" @click="search">
            <el-icon><Search /></el-icon>查询
          </el-button>
          <el-button @click="resetFilters">重置</el-button>
        </el-form-item>
      </el-form>
    </el-card>

    <el-card shadow="never" class="table-card">
      <template #header>
        <div class="card-header-row">
          <div>
            <span class="card-title">订单列表</span>
            <span class="muted-text">共 {{ total }} 条记录</span>
          </div>
          <el-button type="primary" @click="openCreate">
            <el-icon><Plus /></el-icon>新增订单
          </el-button>
        </div>
      </template>

      <el-table :data="items" v-loading="loading" stripe border row-key="id" empty-text="暂无订单数据">
        <el-table-column prop="orderDate" label="日期" width="112" />
        <el-table-column prop="orderInfo" label="订单信息" min-width="150" show-overflow-tooltip />
        <el-table-column prop="phone" label="手机号" width="125" />
        <el-table-column prop="trackingNo" label="运单号" min-width="145" show-overflow-tooltip />
        <el-table-column prop="notes" label="备注" min-width="140" show-overflow-tooltip />
        <el-table-column label="成本价" width="110" align="right">
          <template #default="{ row }">{{ formatMoney(row.costPrice) }}</template>
        </el-table-column>
        <el-table-column label="售价" width="110" align="right">
          <template #default="{ row }">{{ formatMoney(row.salePrice) }}</template>
        </el-table-column>
        <el-table-column prop="productModel" label="商品型号" width="120" show-overflow-tooltip />
        <el-table-column label="操作类型" width="100" align="center">
          <template #default="{ row }">
            <el-tag :type="row.settlementType === 0 ? 'success' : 'danger'" effect="light">
              {{ row.settlementType === 0 ? "清账" : "退款" }}
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column label="是否处理" width="95" align="center">
          <template #default="{ row }">
            <el-tag :type="row.isProcessed ? 'success' : 'info'">{{ row.isProcessed ? "已处理" : "未处理" }}</el-tag>
          </template>
        </el-table-column>
        <el-table-column label="是否完成" width="95" align="center">
          <template #default="{ row }">
            <el-tag :type="row.isCompleted ? 'success' : 'warning'">{{ row.isCompleted ? "已完成" : "未完成" }}</el-tag>
          </template>
        </el-table-column>
        <el-table-column label="操作" fixed="right" width="125" align="center">
          <template #default="{ row }">
            <el-button link type="primary" @click="openEdit(row)">编辑</el-button>
            <el-button link type="danger" @click="deleteOrder(row)">删除</el-button>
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

    <el-dialog
      v-model="dialogVisible"
      :title="editing ? '编辑订单' : '新增订单'"
      width="760px"
      destroy-on-close
      :close-on-click-modal="false"
    >
      <el-form ref="formRef" :model="form" :rules="rules" label-width="100px" class="order-form">
        <el-row :gutter="18">
          <el-col :span="12">
            <el-form-item label="日期" prop="orderDate">
              <el-date-picker v-model="form.orderDate" type="date" value-format="YYYY-MM-DD" format="YYYY-MM-DD" placeholder="选择日期" style="width: 100%" />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="订单信息">
              <el-input v-model="form.orderInfo" placeholder="输入订单信息" />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="手机号">
              <el-input v-model="form.phone" placeholder="输入手机号" />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="运单号">
              <el-input v-model="form.trackingNo" placeholder="输入运单号" />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="成本价" prop="costPrice">
              <el-input-number v-model="form.costPrice" :min="0" :precision="2" :step="1" controls-position="right" style="width: 100%" />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="售价" prop="salePrice">
              <el-input-number v-model="form.salePrice" :min="0" :precision="2" :step="1" controls-position="right" style="width: 100%" />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="商品型号">
              <el-input v-model="form.productModel" placeholder="输入商品型号" />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="操作类型">
              <el-radio-group v-model="form.settlementType">
                <el-radio :value="0">清账</el-radio>
                <el-radio :value="1">退款</el-radio>
              </el-radio-group>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="是否处理">
              <el-switch v-model="form.isProcessed" active-text="已处理" inactive-text="未处理" />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="是否完成">
              <el-switch v-model="form.isCompleted" active-text="已完成" inactive-text="未完成" />
            </el-form-item>
          </el-col>
          <el-col :span="24">
            <el-form-item label="备注">
              <el-input v-model="form.notes" type="textarea" :rows="3" placeholder="输入备注信息" />
            </el-form-item>
          </el-col>
        </el-row>
      </el-form>
      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" :loading="saving" @click="saveOrder">保存</el-button>
      </template>
    </el-dialog>
  </div>
</template>
