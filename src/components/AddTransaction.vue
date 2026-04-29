<template>
  <form id="form" @submit.prevent="onSubmit" class="add-transaction-form">
    <div class="form-row">
      <div class="form-group">
        <label for="transactionType">交易类型</label>
        <div class="type-switcher">
          <button
            type="button"
            :class="['type-btn', transactionType === 'income' ? 'active' : '']"
            @click="transactionType = 'income'"
          >
            收入
          </button>
          <button
            type="button"
            :class="['type-btn', transactionType === 'expense' ? 'active' : '']"
            @click="transactionType = 'expense'"
          >
            支出
          </button>
        </div>
      </div>
      
      <div class="form-group">
        <label for="amount">金额 (元)</label>
        <input
          type="number"
          id="amount"
          placeholder="请输入金额"
          v-model.number="amount"
          step="0.01"
          min="0.01"
          class="form-input"
        />
      </div>
    </div>
    
    <div class="form-row">
      <div class="form-group">
        <label for="text">描述</label>
        <input
          type="text"
          id="text"
          placeholder="请输入交易描述"
          v-model="text"
          class="form-input"
        />
      </div>
      
      <div class="form-group">
        <label for="category">分类</label>
        <select id="category" v-model="category" class="form-select">
          <option value="" disabled>请选择分类</option>
          <optgroup v-if="transactionType === 'income'" label="收入分类">
            <option v-for="cat in incomeCategories" :key="cat" :value="cat">{{ cat }}</option>
          </optgroup>
          <optgroup v-else label="支出分类">
            <option v-for="cat in expenseCategories" :key="cat" :value="cat">{{ cat }}</option>
          </optgroup>
        </select>
      </div>
    </div>
    
    <div class="form-row">
      <div class="form-group">
        <label for="date">日期</label>
        <input
          type="date"
          id="date"
          v-model="date"
          class="form-input"
        />
      </div>
      
      <div class="form-group">
        <label for="paymentMethod">支付方式</label>
        <select id="paymentMethod" v-model="paymentMethod" class="form-select">
          <option value="" disabled>请选择支付方式</option>
          <option v-for="method in paymentMethods" :key="method" :value="method">{{ method }}</option>
        </select>
      </div>
    </div>
    
    <div class="form-group full-width">
      <label for="note">备注</label>
      <textarea
        id="note"
        placeholder="添加备注（可选）"
        v-model="note"
        rows="2"
        class="form-textarea"
      ></textarea>
    </div>
    
    <button type="submit" class="btn btn-primary">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
        <path stroke-linecap="round" stroke-linejoin="round" d="M12 4.5v15m7.5-7.5h-15" />
      </svg>
      添加交易
    </button>
  </form>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue';
import { useToast } from 'vue-toastification';

const toast = useToast();
const emit = defineEmits(['transactionSubmitted']);

// 分类定义
const incomeCategories = ['工资', '奖金', '投资收益', '兼职', '红包', '其他收入'];
const expenseCategories = ['餐饮', '交通', '购物', '娱乐', '医疗', '教育', '住房', '水电', '其他支出'];

// 支付方式
const paymentMethods = ['现金', '微信', '支付宝', '银行卡', '信用卡', '其他'];

// 表单数据
const transactionType = ref('expense');
const text = ref('');
const amount = ref('');
const category = ref('');
const date = ref('');
const paymentMethod = ref('');
const note = ref('');

// 初始化默认值
onMounted(() => {
  const today = new Date().toISOString().split('T')[0];
  date.value = today;
  
  // 默认分类
  category.value = transactionType.value === 'income' ? '其他收入' : '其他支出';
  paymentMethod.value = '微信';
});

// 监听交易类型变化，更新默认分类
watch(transactionType, (newType) => {
  category.value = newType === 'income' ? '其他收入' : '其他支出';
});

const onSubmit = () => {
  // 验证必填字段
  if (!text.value.trim()) {
    toast.error('请输入交易描述');
    return;
  }
  
  if (!amount.value || amount.value <= 0) {
    toast.error('请输入有效的金额');
    return;
  }
  
  if (!category.value) {
    toast.error('请选择分类');
    return;
  }
  
  if (!date.value) {
    toast.error('请选择日期');
    return;
  }
  
  if (!paymentMethod.value) {
    toast.error('请选择支付方式');
    return;
  }

  const transactionData = {
    text: text.value.trim(),
    amount: transactionType.value === 'income' ? Math.abs(amount.value) : -Math.abs(amount.value),
    date: date.value,
    category: category.value,
    paymentMethod: paymentMethod.value,
    note: note.value.trim()
  };

  emit('transactionSubmitted', transactionData);

  // 重置表单（保留日期和支付方式）
  text.value = '';
  amount.value = '';
  note.value = '';
};
</script>

<style scoped>
.add-transaction-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.form-row {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 16px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.form-group.full-width {
  grid-column: 1 / -1;
}

.form-group label {
  font-size: 13px;
  font-weight: 500;
  color: #374151;
}

.form-input,
.form-select,
.form-textarea {
  padding: 10px 14px;
  border: 1.5px solid #e5e7eb;
  border-radius: 8px;
  font-size: 14px;
  transition: all 0.2s ease;
  background-color: #fff;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  outline: none;
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

.form-input::placeholder,
.form-textarea::placeholder {
  color: #9ca3af;
}

.form-textarea {
  resize: vertical;
  min-height: 44px;
}

.type-switcher {
  display: flex;
  gap: 8px;
}

.type-btn {
  flex: 1;
  padding: 10px 16px;
  border: 1.5px solid #e5e7eb;
  border-radius: 8px;
  background-color: #fff;
  font-size: 14px;
  font-weight: 500;
  color: #6b7280;
  cursor: pointer;
  transition: all 0.2s ease;
}

.type-btn:hover {
  border-color: #d1d5db;
  background-color: #f9fafb;
}

.type-btn.active {
  border-color: #3b82f6;
  background-color: #eff6ff;
  color: #1d4ed8;
}

.type-btn:first-of-type.active {
  border-color: #10b981;
  background-color: #ecfdf5;
  color: #047857;
}

.type-btn:last-of-type.active {
  border-color: #ef4444;
  background-color: #fef2f2;
  color: #b91c1c;
}

.btn-primary {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 12px 24px;
  background: linear-gradient(135deg, #3b82f6 0%, #1d4ed8 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  box-shadow: 0 2px 4px rgba(59, 130, 246, 0.2);
}

.btn-primary:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(59, 130, 246, 0.3);
}

.btn-primary:active {
  transform: translateY(0);
}

.btn-primary svg {
  width: 18px;
  height: 18px;
}

@media (max-width: 640px) {
  .form-row {
    grid-template-columns: 1fr;
  }
  
  .type-switcher {
    flex-direction: column;
  }
}
</style>
