<template>
  <div class="dashboard-header">
    <div class="eyebrow">Vehicle Detection System</div>
    <h1>Smart Traffic Monitoring</h1>
    <p class="header-subtitle">Real-time detection &amp; tracking &middot; YOLOv10</p>
    <div class="header-badges">
      <span class="badge badge--active">
        <span class="badge-dot"></span>
        System Active
      </span>
      <span v-if="showCctv" class="badge badge--cctv">
        <span class="badge-dot"></span>
        CCTV Live
      </span>

      <!-- Theme Toggle -->
      <button class="theme-toggle" @click="toggleTheme" :title="isDark ? 'Switch to light mode' : 'Switch to dark mode'">
        {{ isDark ? 'Light mode' : 'Dark mode' }}
      </button>
    </div>
  </div>
</template>

<script setup>
import { useTheme } from '../composables/useTheme.js'

defineProps({
  showCctv: { type: Boolean, default: false }
})

const { isDark, toggleTheme } = useTheme()
</script>
