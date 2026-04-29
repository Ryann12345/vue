<template>
  <div class="line-chart-container">
    <div class="chart-wrapper">
      <Line :data="chartData" :options="chartOptions" />
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue';
import { Line } from 'vue-chartjs';
import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  Title,
  Tooltip,
  Legend,
  Filler
} from 'chart.js';

ChartJS.register(
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  Title,
  Tooltip,
  Legend,
  Filler
);

const props = defineProps({
  trendData: {
    type: Object,
    required: true
  }
});

const chartData = computed(() => {
  return {
    labels: props.trendData.labels || [],
    datasets: [
      {
        label: '收入',
        data: props.trendData.incomeData || [],
        borderColor: '#10B981',
        backgroundColor: 'rgba(16, 185, 129, 0.1)',
        borderWidth: 2,
        tension: 0.4,
        fill: true,
        pointBackgroundColor: '#10B981',
        pointBorderColor: '#ffffff',
        pointBorderWidth: 2,
        pointRadius: 4,
        pointHoverRadius: 6
      },
      {
        label: '支出',
        data: props.trendData.expenseData || [],
        borderColor: '#EF4444',
        backgroundColor: 'rgba(239, 68, 68, 0.1)',
        borderWidth: 2,
        tension: 0.4,
        fill: true,
        pointBackgroundColor: '#EF4444',
        pointBorderColor: '#ffffff',
        pointBorderWidth: 2,
        pointRadius: 4,
        pointHoverRadius: 6
      }
    ]
  };
});

const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  interaction: {
    mode: 'index',
    intersect: false
  },
  layout: {
    padding: {
      top: 10
    }
  },
  plugins: {
    legend: {
      position: 'top',
      align: 'center',
      labels: {
        usePointStyle: true,
        pointStyle: 'circle',
        pointRadius: 6,
        pointHoverRadius: 8,
        padding: 25,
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
          const label = context.dataset.label || '';
          const value = context.raw || 0;
          return ` ${label}: ¥${value.toFixed(2)}`;
        }
      }
    }
  },
  scales: {
    x: {
      grid: {
        display: false
      },
      ticks: {
        font: {
          size: 11,
          family: "'Inter', 'PingFang SC', 'Microsoft YaHei', sans-serif"
        },
        color: '#6b7280'
      }
    },
    y: {
      beginAtZero: true,
      grid: {
        color: 'rgba(0, 0, 0, 0.05)'
      },
      ticks: {
        font: {
          size: 11,
          family: "'Inter', 'PingFang SC', 'Microsoft YaHei', sans-serif"
        },
        color: '#6b7280',
        callback: function(value) {
          return '¥' + value;
        }
      }
    }
  }
};
</script>

<style scoped>
.line-chart-container {
  width: 100%;
  height: 300px;
}

.chart-wrapper {
  width: 100%;
  height: 100%;
}
</style>
