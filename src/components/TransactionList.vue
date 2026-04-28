<template>
  <div class="transaction-list">
    <div v-if="transactions.length === 0" class="empty-state">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor">
        <path stroke-linecap="round" stroke-linejoin="round" d="M9 12h3.75M9 15h3.75M9 18h3.75m3 .75H18a2.25 2.25 0 002.25-2.25V6.108c0-1.135-.845-2.098-1.976-2.192a48.424 48.424 0 00-1.123-.08m-5.801 0c-.065.21-.1.433-.1.664 0 .414.336.75.75.75h4.5a.75.75 0 00.75-.75 2.25 2.25 0 00-.1-.664m-5.8 0A2.251 2.251 0 0113.5 2.25H15c1.012 0 1.867.668 2.15 1.586m-5.8 0c-.376.023-.75.05-1.124.08C9.095 4.01 8.25 4.973 8.25 6.108V8.25m0 0H4.875c-.621 0-1.125.504-1.125 1.125v11.25c0 .621.504 1.125 1.125 1.125h9.75c.621 0 1.125-.504 1.125-1.125V9.375c0-.621-.504-1.125-1.125-1.125H8.25zM6.75 12h.008v.008H6.75V12zm0 3h.008v.008H6.75V15zm0 3h.008v.008H6.75V18z" />
      </svg>
      <h4>暂无交易记录</h4>
      <p>添加您的第一笔收支记录开始记账吧</p>
    </div>
    
    <div v-else class="transaction-items">
      <div
        v-for="transaction in transactions"
        :key="transaction.id"
        :class="['transaction-item', transaction.amount < 0 ? 'expense' : 'income']"
      >
        <div class="transaction-icon">
          <svg v-if="transaction.amount > 0" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 18L9 11.25l4.306 4.307a11.95 11.95 0 015.814-5.519l2.74-1.22m0 0l-5.94-2.28m5.94 2.28l-2.28 5.941" />
          </svg>
          <svg v-else xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 6L9 12.75l4.286-4.286a11.948 11.948 0 014.306 6.43l.742 2.787m0 0l2.28-5.94m-2.28 5.94L12 6" />
          </svg>
        </div>
        
        <div class="transaction-info">
          <div class="transaction-header">
            <span class="transaction-text">{{ transaction.text }}</span>
            <span :class="['transaction-amount', transaction.amount < 0 ? 'expense' : 'income']">
              {{ transaction.amount > 0 ? '+' : '' }}¥{{ Math.abs(transaction.amount).toFixed(2) }}
            </span>
          </div>
          
          <div class="transaction-details">
            <div class="detail-item">
              <span class="detail-label">分类</span>
              <span class="detail-value category-tag">{{ transaction.category }}</span>
            </div>
            <div class="detail-item">
              <span class="detail-label">日期</span>
              <span class="detail-value">{{ formatDate(transaction.date) }}</span>
            </div>
            <div class="detail-item">
              <span class="detail-label">支付方式</span>
              <span class="detail-value">{{ transaction.paymentMethod }}</span>
            </div>
          </div>
          
          <div v-if="transaction.note" class="transaction-note">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" d="M7.5 8.25h9m-9 3H12m-9.75 1.51c0 1.6 1.123 2.994 2.707 3.227 1.129.166 2.27.293 3.423.379.35.026.67.21.865.501L12 21l2.755-4.133a1.14 1.14 0 01.865-.501 48.172 48.172 0 003.423-.379c1.584-.233 2.707-1.626 2.707-3.228V6.741c0-1.602-1.123-2.995-2.707-3.228A48.394 48.394 0 0012 3c-2.392 0-4.744.175-7.043.513C3.373 3.746 2.25 5.14 2.25 6.741v6.018z" />
            </svg>
            <span>{{ transaction.note }}</span>
          </div>
        </div>
        
        <button class="delete-btn" @click="confirmDelete(transaction.id)">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" d="M14.74 9l-.346 9m-4.788 0L9.26 9m9.968-3.21c.342.052.682.107 1.022.166m-1.022-.165L18.16 19.673a2.25 2.25 0 01-2.244 2.077H8.084a2.25 2.25 0 01-2.244-2.077L4.772 5.79m14.456 0a48.108 48.108 0 00-3.478-.397m-12 .562c.34-.059.68-.114 1.022-.165m0 0a48.11 48.11 0 013.478-.397m7.5 0v-.916c0-1.18-.91-2.164-2.09-2.201a51.964 51.964 0 00-3.32 0c-1.18.037-2.09 1.022-2.09 2.201v.916m7.5 0a48.667 48.667 0 00-7.5 0" />
          </svg>
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { useToast } from 'vue-toastification';

const props = defineProps({
  transactions: {
    type: Array,
    required: true,
  },
});

const emit = defineEmits(['transactionDeleted']);
const toast = useToast();

// 格式化日期
const formatDate = (dateString) => {
  if (!dateString) return '';
  const date = new Date(dateString);
  const year = date.getFullYear();
  const month = (date.getMonth() + 1).toString().padStart(2, '0');
  const day = date.getDate().toString().padStart(2, '0');
  return `${year}-${month}-${day}`;
};

// 确认删除
const confirmDelete = (id) => {
  if (window.confirm('确定要删除这条交易记录吗？')) {
    emit('transactionDeleted', id);
    toast.success('交易记录已删除');
  }
};
</script>

<style scoped>
.transaction-list {
  width: 100%;
}

.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  text-align: center;
  color: #9ca3af;
}

.empty-state svg {
  width: 48px;
  height: 48px;
  margin-bottom: 16px;
  opacity: 0.5;
}

.empty-state h4 {
  margin: 0 0 8px 0;
  font-size: 16px;
  font-weight: 500;
  color: #6b7280;
}

.empty-state p {
  margin: 0;
  font-size: 14px;
}

.transaction-items {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.transaction-item {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  padding: 16px;
  background-color: #fff;
  border-radius: 12px;
  border-left: 4px solid #e5e7eb;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
  transition: all 0.2s ease;
  position: relative;
}

.transaction-item:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  transform: translateY(-1px);
}

.transaction-item.income {
  border-left-color: #10b981;
}

.transaction-item.expense {
  border-left-color: #ef4444;
}

.transaction-icon {
  width: 40px;
  height: 40px;
  min-width: 40px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #f3f4f6;
}

.transaction-item.income .transaction-icon {
  background-color: #ecfdf5;
  color: #10b981;
}

.transaction-item.expense .transaction-icon {
  background-color: #fef2f2;
  color: #ef4444;
}

.transaction-icon svg {
  width: 20px;
  height: 20px;
}

.transaction-info {
  flex: 1;
  min-width: 0;
}

.transaction-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  margin-bottom: 8px;
}

.transaction-text {
  font-size: 15px;
  font-weight: 500;
  color: #1f2937;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.transaction-amount {
  font-size: 16px;
  font-weight: 600;
  white-space: nowrap;
}

.transaction-amount.income {
  color: #10b981;
}

.transaction-amount.expense {
  color: #ef4444;
}

.transaction-details {
  display: flex;
  flex-wrap: wrap;
  gap: 8px 16px;
  margin-bottom: 8px;
}

.detail-item {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
}

.detail-label {
  color: #9ca3af;
}

.detail-value {
  color: #6b7280;
}

.category-tag {
  padding: 2px 8px;
  background-color: #f3f4f6;
  border-radius: 4px;
  font-size: 11px;
  color: #374151;
}

.transaction-note {
  display: flex;
  align-items: flex-start;
  gap: 6px;
  padding: 8px 10px;
  background-color: #f9fafb;
  border-radius: 6px;
  font-size: 12px;
  color: #6b7280;
}

.transaction-note svg {
  width: 14px;
  height: 14px;
  min-width: 14px;
  flex-shrink: 0;
  opacity: 0.5;
}

.delete-btn {
  width: 32px;
  height: 32px;
  min-width: 32px;
  border: none;
  border-radius: 8px;
  background-color: transparent;
  color: #9ca3af;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s ease;
  opacity: 0;
}

.transaction-item:hover .delete-btn {
  opacity: 1;
}

.delete-btn:hover {
  background-color: #fef2f2;
  color: #ef4444;
}

.delete-btn svg {
  width: 18px;
  height: 18px;
}

@media (max-width: 640px) {
  .transaction-item {
    padding: 12px;
    gap: 10px;
  }
  
  .transaction-header {
    flex-direction: row;
    align-items: flex-start;
  }
  
  .transaction-details {
    gap: 6px 12px;
  }
  
  .delete-btn {
    opacity: 1;
  }
}
</style>
