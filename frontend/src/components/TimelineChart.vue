<template>
  <div class="timeline-wrapper">
    <div class="chart-wrapper__title">Traffic Intensity</div>
    <div class="timeline-container">
      <Line :data="chartData" :options="chartOptions" :key="themeKey" />
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { Line } from 'vue-chartjs'
import {
  Chart as ChartJS,
  CategoryScale, LinearScale,
  PointElement, LineElement,
  Filler, Tooltip
} from 'chart.js'
import { useTheme } from '../composables/useTheme.js'

ChartJS.register(CategoryScale, LinearScale, PointElement, LineElement, Filler, Tooltip)

const { isDark } = useTheme()

const props = defineProps({
  timeline: { type: Array, default: () => [] }
})

const themeKey = computed(() => isDark.value ? 'dark' : 'light')

const chartData = computed(() => {
  const data = props.timeline || []
  const lineColor = isDark.value ? '#6699b8' : '#0868a8'
  return {
    labels: data.map((_, i) => i + 1),
    datasets: [{
      label: 'Traffic Volume',
      data: data,
      borderColor: lineColor,
      backgroundColor: isDark.value ? 'rgba(102, 153, 184, 0.14)' : 'rgba(8, 104, 168, 0.1)',
      borderWidth: 2,
      fill: true,
      tension: 0.35,
      pointRadius: data.length > 60 ? 0 : 3,
      pointHoverRadius: 5,
      pointBackgroundColor: lineColor,
      pointBorderColor: isDark.value ? '#0a2e57' : '#fff',
      pointBorderWidth: 2,
    }]
  }
})

const chartOptions = computed(() => ({
  responsive: true,
  maintainAspectRatio: false,
  interaction: { intersect: false, mode: 'index' },
  scales: {
    x: {
      display: true,
      grid: {
        display: false
      },
      ticks: {
        color: isDark.value ? '#7c9cb8' : '#5c7f9b',
        font: { size: 10, family: 'Inter' },
        maxTicksLimit: 12
      }
    },
    y: {
      display: true,
      beginAtZero: true,
      grid: {
        color: isDark.value ? 'rgba(255,255,255,0.06)' : 'rgba(4,28,61,0.06)',
        drawBorder: false
      },
      ticks: {
        color: isDark.value ? '#7c9cb8' : '#5c7f9b',
        font: { size: 11, family: 'Inter' },
        stepSize: 1,
        padding: 10
      }
    }
  },
  plugins: {
    legend: { display: false },
    tooltip: {
      backgroundColor: isDark.value ? '#0a2e57' : '#ffffff',
      titleColor: isDark.value ? '#fff' : '#041c3d',
      bodyColor: isDark.value ? '#b8d4e8' : '#0b3d68',
      borderColor: isDark.value ? 'rgba(255,255,255,0.12)' : 'rgba(4,28,61,0.12)',
      borderWidth: 1,
      cornerRadius: 8,
      padding: 12,
      titleFont: { family: 'Inter', weight: '700' },
      bodyFont: { family: 'Inter' },
      callbacks: {
        label: (item) => ` Kendaraan: ${item.raw} unit`
      }
    }
  }
}))
</script>

<style scoped>
.timeline-wrapper {
  height: 280px;
}

.timeline-container {
  height: 200px;
  position: relative;
}
</style>
