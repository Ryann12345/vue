<template>
  <div class="pie-chart-container">
    <div v-if="hasData" class="chart-wrapper">
      <Pie :data="chartData" :options="chartOptions" />
    </div>
    <div v-else class="no-data">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor">
        <path stroke-linecap="round" stroke-linejoin="round" d="M12 6v12m-3-2.818l.879.659c1.171.879 3.07.879 4.242 0 1.172-.879 1.172-2.303 0-3.182C13.536 12.219 12.768 12 12 12c-.725 0-1.45-.22-2.003-.659-1.106-.879-1.106-2.303 0-3.182s2.9-.879 4.006 0l.415.33M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
      </svg>
      <p>暂无支出数据</p>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue';
import { Pie } from 'vue-chartjs';
import {
  Chart as ChartJS,
  ArcElement,
  Tooltip,
  Legend,
  Title
} from 'chart.js';

ChartJS.register(ArcElement, Tooltip, Legend, Title);

const props = defineProps({
  expenseData: {
    type: Object,
    required: true
  }
});

const hasData = computed(() => {
  return props.expenseData.labels && props.expenseData.labels.length > 0;
});

const chartColors = [
  '#3B82F6',
  '#10B981',
  '#F59E0B',
  '#EF4444',
  '#8B5CF6',
  '#EC4899',
  '#06B6D4',
  '#84CC16',
  '#6366F1'
];

const chartData = computed(() => {
  return {
    labels: props.expenseData.labels || [],
    datasets: [
      {
        data: props.expenseData.data || [],
        backgroundColor: chartColors.slice(0, (props.expenseData.labels || []).length),
        borderColor: '#ffffff',
        borderWidth: 2,
        hoverOffset: 4
      }
    ]
  };
});

const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  layout: {
    padding: {
      right: 10
    }
  },
  plugins: {
    legend: {
      position: 'right',
      align: 'center',
      labels: {
        padding: 12,
        usePointStyle: true,
        pointStyle: 'circle',
        pointRadius: 6,
        pointHoverRadius: 8,
        font: {
          size: 12,
          family: "'Inter', 'PingFang SC', 'Microsoft YaHei', sans-serif",
          weight: 500
        },
        color: '#4b5563',
        boxWidth: 12,
        boxHeight: 12
      }
    },
    tooltip: {
      backgroundColor: 'rgba(17, 24, 39, 0.9)',
      padding: 12,
      titleFont: {
        size: 13,
        weight: 600
      },
      bodyFont: {
        size: 12
      },
      cornerRadius: 8,
      displayColors: true,
      callbacks: {
        label: function(context) {
          const label = context.label || '';
          const value = context.raw || 0;
          const total = context.dataset.data.reduce((a, b) => a + b, 0);
          const percentage = total > 0 ? ((value / total) * 100).toFixed(1) : 0;
          return ` ${label}: ¥${value.toFixed(2)} (${percentage}%)`;
        }
      }
    }
  },
  cutout: '65%'
};
</script>

<style scoped>
.pie-chart-container {
  width: 100%;
  height: 300px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.chart-wrapper {
  width: 100%;
  height: 100%;
}

.no-data {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #9ca3af;
  text-align: center;
}

.no-data svg {
  width: 48px;
  height: 48px;
  margin-bottom: 12px;
  opacity: 0.5;
}

.no-data p {
  margin: 0;
  font-size: 14px;
}
</style>
