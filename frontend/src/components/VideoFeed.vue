<template>
  <div :class="['video-wrapper', { 'video-wrapper--expanded': isExpanded }]">
    <div class="video-wrapper__header">
      <div class="video-wrapper__title">
        {{ sourceType === 'rtsp' ? 'Live CCTV Stream' : 'Video Analysis' }}
      </div>
      <button class="video-expand-btn" @click="toggleExpand" :title="isExpanded ? 'Minimize' : 'Expand'">
        {{ isExpanded ? '✕' : '⛶' }}
      </button>
    </div>

    <div class="video-feed">
      <img v-if="frame" :src="frame" alt="Video Feed" />
      <div v-else class="video-placeholder">
        <h3>Feed Disconnected</h3>
        <p>{{ sourceType === 'rtsp' ? 'Attempting to establish RTSP link...' : 'Waiting for video file input' }}</p>
      </div>

      <!-- FPS / Latency Overlay -->
      <div v-if="isLive && frame" class="perf-overlay">
        <span class="perf-badge">{{ clientFps }} FPS</span>
        <span class="perf-badge">Engine {{ serverFps }} FPS</span>
        <span class="perf-badge">{{ latencyMs }}ms</span>
        <span class="perf-badge">YOLO {{ inferMs }}ms</span>
      </div>

      <!-- Close button overlay for expanded mode -->
      <button v-if="isExpanded" class="video-close-overlay" @click="toggleExpand">
        Back to dashboard
      </button>
    </div>

    <!-- Status bar -->
    <div v-if="statusMsg && !isExpanded" :class="['video-status', `video-status--${statusClass}`]">
      <span v-if="isLive" class="live-dot"></span>
      {{ statusMsg }}
    </div>

    <!-- Progress bar -->
    <div v-if="progress > 0 && progress < 1" class="progress-bar-container">
      <div class="progress-bar__fill" :style="{ width: (progress * 100) + '%' }"></div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({
  frame: { type: String, default: null },
  sourceType: { type: String, default: null },
  statusMsg: { type: String, default: '' },
  statusClass: { type: String, default: 'info' },
  isLive: { type: Boolean, default: false },
  progress: { type: Number, default: 0 },
  clientFps: { type: Number, default: 0 },
  serverFps: { type: Number, default: 0 },
  latencyMs: { type: Number, default: 0 },
  inferMs: { type: Number, default: 0 },
})

const isExpanded = ref(false)

function toggleExpand() {
  isExpanded.value = !isExpanded.value
  document.body.style.overflow = isExpanded.value ? 'hidden' : ''
}
</script>

<style scoped>
.perf-overlay {
  position: absolute;
  top: 8px;
  right: 8px;
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
  justify-content: flex-end;
  z-index: 10;
  pointer-events: none;
}

.perf-badge {
  padding: 3px 8px;
  border-radius: 4px;
  font-size: 11px;
  font-weight: 600;
  font-family: 'JetBrains Mono', monospace;
  line-height: 1.2;
  background: rgba(4, 28, 61, 0.78);
  color: #fff;
  border: 1px solid rgba(255, 255, 255, 0.12);
}
</style>
