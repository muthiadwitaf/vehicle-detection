<template>
  <div class="chart-wrapper">
    <div class="chart-wrapper__title">Vehicle Composition</div>
    <div class="chart-container">
      <Doughnut :data="chartData" :options="chartOptions" :key="themeKey" />
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { Doughnut } from 'vue-chartjs'
import { Chart as ChartJS, ArcElement, Tooltip, Legend } from 'chart.js'
import { useTheme } from '../composables/useTheme.js'

ChartJS.register(ArcElement, Tooltip, Legend)

const { isDark } = useTheme()

const props = defineProps({
  counts: { type: Object, required: true }
})

// Force re-render on theme change
const themeKey = computed(() => isDark.value ? 'dark' : 'light')

// Same 4 hues as the stat-card chips, validated for CVD-safety + contrast
// (see dataviz skill) — light/dark each tuned for their own surface.
const chartData = computed(() => ({
  labels: ['Mobil', 'Motor', 'Bus', 'Truk'],
  datasets: [{
    data: [
      props.counts.car || 0,
      props.counts.motorcycle || 0,
      props.counts.bus || 0,
      props.counts.truck || 0
    ],
    backgroundColor: isDark.value
      ? ['#2f8fce', '#bd8034', '#229c8b', '#7d74d6']
      : ['#0868a8', '#dda15e', '#1f9e8b', '#7c6fe0'],
    borderColor: isDark.value ? '#0a2e57' : '#ffffff',
    borderWidth: 4,
    hoverOffset: 12,
    borderRadius: 6
  }]
}))

const chartOptions = computed(() => ({
  responsive: true,
  maintainAspectRatio: true,
  cutout: '65%',
  plugins: {
    legend: {
      position: 'bottom',
      labels: {
        color: isDark.value ? '#b8d4e8' : '#0b3d68',
        font: { family: 'Inter', size: 13, weight: '600' },
        padding: 20,
        usePointStyle: true,
        pointStyle: 'circle'
      }
    },
    tooltip: {
      backgroundColor: isDark.value ? '#0a2e57' : '#ffffff',
      titleColor: isDark.value ? '#fff' : '#041c3d',
      bodyColor: isDark.value ? '#b8d4e8' : '#0b3d68',
      borderColor: isDark.value ? 'rgba(255,255,255,0.12)' : 'rgba(4,28,61,0.12)',
      borderWidth: 1,
      cornerRadius: 8,
      padding: 14,
      displayColors: true,
      callbacks: {
        label: (context) => ` ${context.label}: ${context.raw} unit`
      }
    }
  }
}))
</script>

<style scoped>
.chart-container {
  padding: 10px;
  position: relative;
}
</style>
