<template>
  <Header />
  <div class="dashboard-container">
    <!-- 统计卡片区域 -->
    <div class="stats-grid">
      <div class="stat-card income-card">
        <div class="stat-icon">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 4.5v15m7.5-7.5h-15" />
          </svg>
        </div>
        <div class="stat-content">
          <span class="stat-label">本月收入</span>
          <span class="stat-value income">+¥{{ monthlyIncome.toFixed(2) }}</span>
        </div>
      </div>
      
      <div class="stat-card expense-card">
        <div class="stat-icon">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" d="M5 12h14" />
          </svg>
        </div>
        <div class="stat-content">
          <span class="stat-label">本月支出</span>
          <span class="stat-value expense">-¥{{ Math.abs(monthlyExpenses).toFixed(2) }}</span>
        </div>
      </div>
      
      <div class="stat-card balance-card">
        <div class="stat-icon">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 6v12m-3-2.818l.879.659c1.171.879 3.07.879 4.242 0 1.172-.879 1.172-2.303 0-3.182C13.536 12.219 12.768 12 12 12c-.725 0-1.45-.22-2.003-.659-1.106-.879-1.106-2.303 0-3.182s2.9-.879 4.006 0l.415.33M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
        </div>
        <div class="stat-content">
          <span class="stat-label">本月结余</span>
          <span :class="['stat-value', monthlyBalance >= 0 ? 'positive' : 'negative']">
            {{ monthlyBalance >= 0 ? '+' : '' }}¥{{ monthlyBalance.toFixed(2) }}
          </span>
        </div>
      </div>
      
      <div class="stat-card category-card">
        <div class="stat-icon">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3.75 6A2.25 2.25 0 016 3.75h2.25A2.25 2.25 0 0110.5 6v2.25a2.25 2.25 0 01-2.25 2.25H6a2.25 2.25 0 01-2.25-2.25V6zM3.75 15.75A2.25 2.25 0 016 13.5h2.25a2.25 2.25 0 012.25 2.25V18a2.25 2.25 0 01-2.25 2.25H6A2.25 2.25 0 013.75 18v-2.25zM13.5 6a2.25 2.25 0 012.25-2.25H18A2.25 2.25 0 0120.25 6v2.25A2.25 2.25 0 0118 10.5h-2.25a2.25 2.25 0 01-2.25-2.25V6zM13.5 15.75a2.25 2.25 0 012.25-2.25H18a2.25 2.25 0 012.25 2.25V18A2.25 2.25 0 0118 20.25h-2.25A2.25 2.25 0 0113.5 18v-2.25z" />
          </svg>
        </div>
        <div class="stat-content">
          <span class="stat-label">最大支出分类</span>
          <span class="stat-value category">
            {{ largestExpenseCategory.name || '暂无数据' }}
            <span class="category-amount">¥{{ Math.abs(largestExpenseCategory.amount).toFixed(2) }}</span>
          </span>
        </div>
      </div>
    </div>
    
    <!-- 筛选区域 -->
    <div class="filter-section">
      <h3 class="section-title">筛选条件</h3>
      <div class="filter-grid">
        <div class="filter-item">
          <label>交易类型</label>
          <select v-model="filters.type" class="form-select">
            <option value="all">全部</option>
            <option value="income">收入</option>
            <option value="expense">支出</option>
          </select>
        </div>
        
        <div class="filter-item">
          <label>分类</label>
          <select v-model="filters.category" class="form-select">
            <option value="all">全部</option>
            <optgroup label="收入分类">
              <option v-for="cat in incomeCategories" :key="cat" :value="cat">{{ cat }}</option>
            </optgroup>
            <optgroup label="支出分类">
              <option v-for="cat in expenseCategories" :key="cat" :value="cat">{{ cat }}</option>
            </optgroup>
          </select>
        </div>
        
        <div class="filter-item">
          <label>开始日期</label>
          <input type="date" v-model="filters.startDate" class="form-input" />
        </div>
        
        <div class="filter-item">
          <label>结束日期</label>
          <input type="date" v-model="filters.endDate" class="form-input" />
        </div>
        
        <div class="filter-item filter-actions">
          <button class="btn btn-secondary" @click="resetFilters">重置</button>
        </div>
      </div>
    </div>
    
    <!-- 图表区域 -->
    <div class="charts-section">
      <div class="chart-container">
        <h3 class="section-title">分类支出占比</h3>
        <CategoryPieChart :expense-data="expenseCategoryData" />
      </div>
      
      <div class="chart-container">
        <h3 class="section-title">近7天收支趋势</h3>
        <TrendLineChart :trend-data="weeklyTrendData" />
      </div>
    </div>
    
    <!-- 交易列表 -->
    <div class="transactions-section">
      <h3 class="section-title">交易记录 ({{ filteredTransactions.length }} 条)</h3>
      <TransactionList
        :transactions="filteredTransactions"
        @transactionDeleted="handleTransactionDeleted"
      />
    </div>
    
    <!-- 添加交易 -->
    <div class="add-transaction-section">
      <h3 class="section-title">添加交易</h3>
      <AddTransaction @transactionSubmitted="handleTransactionSubmitted" />
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue';
import { useToast } from 'vue-toastification';

import Header from './components/Header.vue';
import TransactionList from './components/TransactionList.vue';
import AddTransaction from './components/AddTransaction.vue';
import CategoryPieChart from './components/CategoryPieChart.vue';
import TrendLineChart from './components/TrendLineChart.vue';

const toast = useToast();

// 分类定义
const incomeCategories = ['工资', '奖金', '投资收益', '兼职', '红包', '其他收入'];
const expenseCategories = ['餐饮', '交通', '购物', '娱乐', '医疗', '教育', '住房', '水电', '其他支出'];

// 英文分类到中文的映射表（用于数据迁移）
const categoryMapping = {
  // 收入类
  'salary': '工资',
  'wage': '工资',
  'income': '工资',
  'bonus': '奖金',
  'award': '奖金',
  'investment': '投资收益',
  'invest': '投资收益',
  'dividend': '投资收益',
  'part-time': '兼职',
  'parttime': '兼职',
  'freelance': '兼职',
  'red-packet': '红包',
  'redpacket': '红包',
  'red envelope': '红包',
  'gift': '红包',
  'other-income': '其他收入',
  'other_income': '其他收入',
  'other': '其他收入',
  
  // 支出类
  'food': '餐饮',
  'dining': '餐饮',
  'restaurant': '餐饮',
  'eat': '餐饮',
  'catering': '餐饮',
  'transport': '交通',
  'transportation': '交通',
  'travel': '交通',
  'commute': '交通',
  'taxi': '交通',
  'shopping': '购物',
  'shop': '购物',
  'buy': '购物',
  'store': '购物',
  'mall': '购物',
  'entertainment': '娱乐',
  'fun': '娱乐',
  'movie': '娱乐',
  'game': '娱乐',
  'leisure': '娱乐',
  'medical': '医疗',
  'healthcare': '医疗',
  'health': '医疗',
  'hospital': '医疗',
  'doctor': '医疗',
  'education': '教育',
  'study': '教育',
  'school': '教育',
  'tuition': '教育',
  'book': '教育',
  'housing': '住房',
  'rent': '住房',
  'house': '住房',
  'home': '住房',
  'mortgage': '住房',
  'utilities': '水电',
  'utility': '水电',
  'water': '水电',
  'electricity': '水电',
  'gas': '水电',
  'other-expense': '其他支出',
  'other_expense': '其他支出'
};

// 支付方式
const paymentMethods = ['现金', '微信', '支付宝', '银行卡', '信用卡', '其他'];

// 交易数据
const transactions = ref([]);

// 筛选条件
const filters = ref({
  type: 'all',
  category: 'all',
  startDate: '',
  endDate: ''
});

// 分类映射函数：将英文分类映射为中文
const mapCategoryToChinese = (category, amount) => {
  if (!category) {
    return amount > 0 ? '其他收入' : '其他支出';
  }
  
  // 如果已经是中文分类（包含中文字符），直接返回
  if (/[\u4e00-\u9fa5]/.test(category)) {
    // 验证是否在有效分类列表中
    const allCategories = [...incomeCategories, ...expenseCategories];
    if (allCategories.includes(category)) {
      return category;
    }
    // 不在列表中的中文分类，根据金额类型返回默认值
    return amount > 0 ? '其他收入' : '其他支出';
  }
  
  // 转换为小写进行匹配
  const lowerCategory = category.toLowerCase().trim();
  
  // 检查映射表
  if (categoryMapping[lowerCategory]) {
    const mapped = categoryMapping[lowerCategory];
    // 根据金额类型验证映射结果
    if (amount > 0 && incomeCategories.includes(mapped)) {
      return mapped;
    }
    if (amount < 0 && expenseCategories.includes(mapped)) {
      return mapped;
    }
  }
  
  // 尝试部分匹配
  for (const [key, value] of Object.entries(categoryMapping)) {
    if (lowerCategory.includes(key) || key.includes(lowerCategory)) {
      if (amount > 0 && incomeCategories.includes(value)) {
        return value;
      }
      if (amount < 0 && expenseCategories.includes(value)) {
        return value;
      }
    }
  }
  
  // 如果都无法匹配，根据金额返回默认分类
  return amount > 0 ? '其他收入' : '其他支出';
};

// 加载本地存储数据
onMounted(() => {
  const savedTransactions = JSON.parse(localStorage.getItem('transactions'));
  if (savedTransactions) {
    // 兼容旧数据格式并进行分类映射
    transactions.value = savedTransactions.map(t => {
      const mappedCategory = mapCategoryToChinese(t.category, t.amount);
      return {
        id: t.id,
        text: t.text,
        amount: t.amount,
        date: t.date || new Date().toISOString().split('T')[0],
        category: mappedCategory,
        note: t.note || '',
        paymentMethod: t.paymentMethod || '其他'
      };
    });
    
    // 检查是否有数据被迁移，如果有则保存回 localStorage
    const hasMigration = savedTransactions.some(t => {
      const mappedCategory = mapCategoryToChinese(t.category, t.amount);
      return t.category !== mappedCategory;
    });
    
    if (hasMigration) {
      saveTransactionsToLocalStorage();
      toast.info('数据已自动升级，旧的英文分类已转换为中文');
    }
  }
  
  // 设置默认日期范围为本月
  const now = new Date();
  const firstDay = new Date(now.getFullYear(), now.getMonth(), 1);
  filters.value.startDate = firstDay.toISOString().split('T')[0];
  filters.value.endDate = now.toISOString().split('T')[0];
});

// 保存数据到本地存储
watch(transactions, () => {
  saveTransactionsToLocalStorage();
}, { deep: true });

// 计算属性 - 本月数据
const currentMonthTransactions = computed(() => {
  const now = new Date();
  const currentYear = now.getFullYear();
  const currentMonth = now.getMonth();
  
  return transactions.value.filter(t => {
    const date = new Date(t.date);
    return date.getFullYear() === currentYear && date.getMonth() === currentMonth;
  });
});

const monthlyIncome = computed(() => {
  return currentMonthTransactions.value
    .filter(t => t.amount > 0)
    .reduce((acc, t) => acc + t.amount, 0);
});

const monthlyExpenses = computed(() => {
  return currentMonthTransactions.value
    .filter(t => t.amount < 0)
    .reduce((acc, t) => acc + t.amount, 0);
});

const monthlyBalance = computed(() => {
  return monthlyIncome.value + monthlyExpenses.value;
});

// 计算最大支出分类
const largestExpenseCategory = computed(() => {
  const expenseTransactions = currentMonthTransactions.value.filter(t => t.amount < 0);
  if (expenseTransactions.length === 0) return { name: '', amount: 0 };
  
  const categoryTotals = {};
  expenseTransactions.forEach(t => {
    categoryTotals[t.category] = (categoryTotals[t.category] || 0) + t.amount;
  });
  
  let largest = { name: '', amount: 0 };
  Object.entries(categoryTotals).forEach(([name, amount]) => {
    if (amount < largest.amount) {
      largest = { name, amount };
    }
  });
  
  return largest;
});

// 筛选后的交易
const filteredTransactions = computed(() => {
  return transactions.value.filter(t => {
    // 类型筛选
    if (filters.value.type === 'income' && t.amount <= 0) return false;
    if (filters.value.type === 'expense' && t.amount >= 0) return false;
    
    // 分类筛选
    if (filters.value.category !== 'all' && t.category !== filters.value.category) return false;
    
    // 日期筛选
    const transactionDate = new Date(t.date);
    if (filters.value.startDate) {
      const startDate = new Date(filters.value.startDate);
      if (transactionDate < startDate) return false;
    }
    if (filters.value.endDate) {
      const endDate = new Date(filters.value.endDate);
      endDate.setHours(23, 59, 59, 999);
      if (transactionDate > endDate) return false;
    }
    
    return true;
  }).sort((a, b) => new Date(b.date) - new Date(a.date));
});

// 分类支出数据（用于饼图）
const expenseCategoryData = computed(() => {
  const categoryTotals = {};
  
  // 使用筛选后的数据或所有本月支出数据
  const targetTransactions = filteredTransactions.value.length > 0 
    ? filteredTransactions.value 
    : currentMonthTransactions.value;
    
  targetTransactions
    .filter(t => t.amount < 0)
    .forEach(t => {
      categoryTotals[t.category] = (categoryTotals[t.category] || 0) + Math.abs(t.amount);
    });
  
  const labels = Object.keys(categoryTotals);
  const data = Object.values(categoryTotals);
  
  return { labels, data };
});

// 近7天趋势数据（用于折线图）
const weeklyTrendData = computed(() => {
  const labels = [];
  const incomeData = [];
  const expenseData = [];
  
  const now = new Date();
  
  for (let i = 6; i >= 0; i--) {
    const date = new Date(now);
    date.setDate(date.getDate() - i);
    const dateStr = date.toISOString().split('T')[0];
    const dayLabel = date.toLocaleDateString('zh-CN', { month: 'short', day: 'numeric' });
    
    labels.push(dayLabel);
    
    const dayTransactions = transactions.value.filter(t => t.date === dateStr);
    const dayIncome = dayTransactions.filter(t => t.amount > 0).reduce((acc, t) => acc + t.amount, 0);
    const dayExpense = Math.abs(dayTransactions.filter(t => t.amount < 0).reduce((acc, t) => acc + t.amount, 0));
    
    incomeData.push(dayIncome);
    expenseData.push(dayExpense);
  }
  
  return { labels, incomeData, expenseData };
});

// 重置筛选
const resetFilters = () => {
  const now = new Date();
  const firstDay = new Date(now.getFullYear(), now.getMonth(), 1);
  filters.value = {
    type: 'all',
    category: 'all',
    startDate: firstDay.toISOString().split('T')[0],
    endDate: now.toISOString().split('T')[0]
  };
};

// 提交交易
const handleTransactionSubmitted = (transactionData) => {
  transactions.value.push({
    id: generateUniqueId(),
    ...transactionData
  });
  
  toast.success('交易添加成功');
};

// 生成唯一ID
const generateUniqueId = () => {
  return Math.floor(Math.random() * 1000000);
};

// 删除交易
const handleTransactionDeleted = (id) => {
  transactions.value = transactions.value.filter(t => t.id !== id);
  toast.success('交易删除成功');
};

// 保存到本地存储
const saveTransactionsToLocalStorage = () => {
  localStorage.setItem('transactions', JSON.stringify(transactions.value));
};
</script>
